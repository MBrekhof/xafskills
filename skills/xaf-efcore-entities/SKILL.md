---
name: xaf-efcore-entities
description: >
  Author EF Core entities for DevExpress XAF applications. Use when creating, modifying, or reviewing
  XAF business objects with EF Core. Covers the critical gotchas that silently break XAF: virtual properties,
  no OwnsOne, BaseObjectInt pattern, collection initialization, decimal precision, aggregated relationships,
  DbContext registration, enum and Type storage, and schema updates that silently rename columns.
  Triggers: XAF entity, BaseObjectInt, ObservableCollection, OwnsOne, [Aggregated], [NotMapped],
  AdditionalExportedTypes, GCRecord unique index, EFCoreProvider=PostgreSql,
  "Cannot write DateTime with Kind=Unspecified", column renamed or data in the wrong column after a schema update.
  Do NOT use for ViewControllers, Blazor startup wiring, report parameters, navigation, or role permissions.
---

# XAF EF Core Entity Authoring

## Entity Rules (violations fail silently)

### All properties MUST be virtual

EF Core change-tracking proxies and XAF's INotifyPropertyChanged require it. Non-virtual properties save without error but changes are silently lost.

```csharp
// CORRECT
public virtual string Name { get; set; } = string.Empty;
public virtual DateTime Date { get; set; }
public virtual ApplicationUser? User { get; set; }

// WRONG - silently fails to track changes
public string Name { get; set; } = string.Empty;
```

### No OwnsOne / owned entity types

XAF EF Core does not support `OwnsOne()`. Use separate entities with navigation properties instead.

```csharp
// CORRECT - separate entity
public virtual Address? BillingAddress { get; set; }

// WRONG - XAF will break
// modelBuilder.Entity<Client>().OwnsOne(c => c.BillingAddress);
```

### Collections: ObservableCollection with [Aggregated]

Use `ObservableCollection<T>` (not `List<T>`) for change tracking. `List<T>` silently loses collection change events.

```csharp
[Aggregated]
public virtual IList<ContactPerson> ContactPersons { get; set; } = new ObservableCollection<ContactPerson>();
```

- `[Aggregated]` = cascade delete + children cannot exist without parent
- Do NOT use `[Aggregated]` on many-to-many or optional references
- Non-aggregated nav properties use `DeleteBehavior.SetNull` by default, but only when the foreign key is nullable. With a required key (`Guid ProjectId`), deleting the parent deletes the children
- When removing items in a loop, use `while (col.Count > 0) { col.Remove(col[0]); }` — never `Clear()`

### Explicit foreign key properties

Declare FK properties explicitly with `[ForeignKey]` for reliable behavior during nested detail view edits and proxy change detection.

```csharp
public virtual Guid? CustomClassId { get; set; }

[ForeignKey(nameof(CustomClassId))]
public virtual CustomClass? CustomClass { get; set; }
```

### Decimal precision in OnModelCreating

Always set precision for decimal properties or values get silently truncated.

```csharp
modelBuilder.Entity<TimeEntry>()
    .Property(p => p.Hours)
    .HasPrecision(18, 2);
```

### [NotMapped] computed properties for UI

Use `[NotMapped]` properties with `[ImmediatePostData]` for UI-friendly access (type pickers, enum dropdowns) backed by persistent string fields. The getter and setter **must** read and write the persistent property. With two auto-properties, the value picked in the UI is lost on save, without an error.

```csharp
[NotMapped]
[TypeConverter(typeof(LocalizedClassInfoTypeConverter))]
[ImmediatePostData]
public virtual Type? DataType  // UI-friendly
{
    get => DataTypeName is null ? null : XafTypesInfo.Instance.FindTypeInfo(DataTypeName)?.Type;
    set => DataTypeName = value?.FullName;
}

[Browsable(false)]
public virtual string? DataTypeName { get; set; }  // Persisted
```

See [Type Storage](#type-storage) for why this stores `FullName`.

## BaseObjectInt Pattern

For int auto-increment keys (instead of XAF's default Guid `BaseObject`).

```csharp
public abstract class BaseObjectInt : IXafEntityObject, IObjectSpaceLink
{
    protected IObjectSpace ObjectSpace;

    [Key]
    [VisibleInListView(false)]
    [VisibleInDetailView(false)]
    [VisibleInLookupListView(false)]
    public virtual int ID { get; set; }

    IObjectSpace IObjectSpaceLink.ObjectSpace
    {
        get => ObjectSpace;
        set => ObjectSpace = value;
    }

    public virtual void OnCreated() { }  // new object: set defaults, ObjectSpace is available
    public virtual void OnSaving() { }   // before the save: fill derived values
    public virtual void OnLoaded() { }   // after loading: properties are filled, ObjectSpace is available
}
```

- **Never use `ObjectSpace` in a constructor.** XAF sets it after construction, so it is still `null` there. Use `OnCreated`.
- **No soft delete and no optimistic locking.** Those need `IDeferredDeletion` and `IOptimisticLock`, which XAF's own `BaseObject` implements and this class does not. Deleting removes the row, and the table has no `GCRecord` or `OptimisticLockField` column. Implement the interfaces if you need them.

## Essential Attributes

| Attribute | Purpose |
|---|---|
| `[DefaultClassOptions]` | Makes entity visible in XAF navigation |
| `[DefaultProperty(nameof(Name))]` | Display text in lookups and references |
| `[Aggregated]` | Cascade delete for child collections |
| `[Required]` | Standard validation |
| `[VisibleInListView(false)]` | Hide from list views (e.g., ID column) |
| `[DomainComponent]` | Marks non-persistent objects for XAF discovery |
| `[RuleFromBoolProperty]` | Validation via computed bool properties |
| `[ImmediatePostData]` | Passes the edited value to the object at once, so dependent values refresh |
| `[Column("old_name")]` | Maps a property to an existing column with another name |

## EF Core ValueConverter for unsupported types

`System.Drawing.Color` is not natively storable. Use a ValueConverter:

```csharp
public class NullableColorToInt32Converter : ValueConverter<Color?, int?>
{
    public NullableColorToInt32Converter()
        : base(c => c.HasValue ? c.Value.ToArgb() : null,
               v => v.HasValue ? Color.FromArgb(v.Value) : null) { }
}
// In OnModelCreating:
entity.Property(e => e.BackColor).HasConversion<NullableColorToInt32Converter>();
```

## Unique Indexes with GCRecord filter

For soft-delete compatibility, filter unique constraints to exclude soft-deleted rows. This only works for types with a `GCRecord` column (XAF's `BaseObject`, not `BaseObjectInt` above):

```csharp
b.HasIndex(nameof(ClassName)).IsUnique().HasFilter("\"GCRecord\" = 0");
```

## Enum Storage

XAF adds no conversion of its own, so EF Core's default applies: an enum is an `int` column (`TimeEntryStatus.Draft` is stored as `0`). Two consequences:

- **Give the members explicit values** (`Draft = 0, Approved = 1`). Inserting a member in the middle otherwise changes the meaning of stored rows.
- To store the name instead, configure it per property:

```csharp
modelBuilder.Entity<TimeEntry>().Property(e => e.Status).HasConversion<string>().HasMaxLength(50);
```

## EF Core Interceptors with XAF

XAF manages DbContext creation — standard DI-based interceptor registration (`AddDbContext<T>(o => o.AddInterceptors(...))`) doesn't work. Use a static interceptor list on the DbContext:

```csharp
// In DbContext class:
public static readonly List<IInterceptor> ExternalInterceptors = new();

protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
    base.OnConfiguring(optionsBuilder);
    if (ExternalInterceptors.Count > 0)
        optionsBuilder.AddInterceptors(ExternalInterceptors);
}
```

Register in `Startup.cs` **before** `services.AddXaf(...)`:

```csharp
MyDbContext.ExternalInterceptors.Add(new MyMetricsInterceptor());
```

Common use cases: query duration metrics (`DbCommandInterceptor`), audit logging, soft-delete filtering.

## DbContext Checklist

Every new entity needs:

1. `DbSet<T>` property in the DbContext
2. Decimal precision in `OnModelCreating` (if applicable)
3. Web API registration in `Startup.cs` if exposed via OData — missing = 404
4. `AdditionalExportedTypes.Add(typeof(T))` in Module if not auto-discovered

## Schema Updates: Removing and Adding a Column Can Become a Rename

XAF's database update compares the database with the model through EF Core's model differ. If **one** update removes a column and adds another with the same definition (type, length, nullability) to the same table, the differ treats that as a rename. The old values then appear in the new column, without an error:

```csharp
// before: public virtual string? Notes { get; set; }
// after:  public virtual string? Comment { get; set; }   -> Comment now holds the old Notes
```

If the removed column was a key-like `Guid` and the new one is a reference, the update can fail on the foreign key instead.

**Fix:** remove and add in two separate updates. Release the version without `Notes`, let the database update run, then add `Comment`. The first update drops the `Notes` column **with its data**: `DropUnusedObjects = false` (the default) only protects tables, schemas and sequences.

**If you do want a rename**, do not rely on this. It only happens when nothing but the name differs: with `[MaxLength(200)]` added to the new property, the update drops the old column with its data. With two new columns that fit, the values can land in the wrong one. Keep the column instead: `[Column("Notes")] public virtual string? Comment { get; set; }`.

To see what an update will do before it runs:

```csharp
using var updater = new EFCoreDatabaseSchemaUpdater(dbContext);
foreach (var op in updater.GetMigrationOperations())
    Console.WriteLine(op switch   // using Microsoft.EntityFrameworkCore.Migrations.Operations;
    {
        RenameColumnOperation r => $"RENAME {r.Table}: {r.Name} -> {r.NewName}",
        DropColumnOperation d => $"DROP {d.Table}.{d.Name} (data is lost)",
        _ => op.GetType().Name
    });
```

## OnModelCreating Boilerplate

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    base.OnModelCreating(modelBuilder);
    // Soft delete: GCRecord column plus a query filter, for IDeferredDeletion types
    modelBuilder.UseDeferredDeletion(this);
    // Concurrency check: OptimisticLockField column, for IOptimisticLock types
    modelBuilder.UseOptimisticLock();
    // Deleting the parent: SetNull for plain collections, Cascade for [Aggregated] ones.
    // Only for nullable foreign keys: a required key keeps EF's Cascade.
    // With soft delete, only children that are loaded are changed; the others keep pointing at the deleted parent.
    modelBuilder.SetOneToManyAssociationDeleteBehavior(DeleteBehavior.SetNull, DeleteBehavior.Cascade);
    // Entities report their own changes; this is why every property must be virtual
    modelBuilder.HasChangeTrackingStrategy(
        ChangeTrackingStrategy.ChangingAndChangedNotificationsWithOriginalValues);
    // Loading fills the backing fields, so property setters do not run
    modelBuilder.UsePropertyAccessMode(PropertyAccessMode.PreferFieldDuringConstruction);
    // ... entity-specific configuration
}
```

## PostgreSQL-specific

### DateTime / Npgsql UTC trap (CRITICAL)

Npgsql 6+ enforces strict `DateTimeKind` semantics. XAF generates `DateTime` values with `DateTimeKind.Unspecified` throughout its internals (audit trails, model diffs, security timestamps, and your own entities). Npgsql rejects these for `timestamp with time zone` columns with:

```
Cannot write DateTime with Kind=Unspecified to PostgreSQL type 'timestamp with time zone'
```

This affects ALL DateTime properties — your entities, XAF system tables, and internal infrastructure. The app may crash on startup before your code even runs.

**Fix:** Set the legacy switch in `Program.cs` BEFORE creating the host builder:

```csharp
AppContext.SetSwitch("Npgsql.EnableLegacyTimestampBehavior", true);
// Then: var builder = WebApplication.CreateBuilder(args);
```

This forces Npgsql to treat all timestamps as timezone-naive, matching XAF's `DateTime` semantics. Without it, even basic operations like loading security roles or writing model diffs will throw.

### Other PostgreSQL notes

- Use `ExcludeFromMigrations()` for externally-managed tables (e.g., partitioned tables)
- XAF connection strings use `EFCoreProvider=PostgreSql;` prefix — strip it when passing to non-XAF consumers (e.g., Hangfire):
  ```csharp
  var cleaned = Regex.Replace(connStr, @"EFCoreProvider\s*=\s*[^;]+;\s*", "", RegexOptions.IgnoreCase);
  ```
- XAF Model Editor always tries to load `Microsoft.EntityFrameworkCore.SqlServer` at design time, even with PostgreSQL. Add it as a design-time-only reference to avoid Model Editor errors.

## Type Storage

Store `Type.FullName` (not `AssemblyQualifiedName`) — AQN breaks on every recompilation due to assembly version changes. Resolve via `XafTypesInfo.Instance.FindTypeInfo(name)?.Type` with fallback to `Type.GetType(name)`.
