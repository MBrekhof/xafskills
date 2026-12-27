---
name: xaf-security
description: >
  Configure DevExpress XAF security: roles, permissions, users, and background job authentication.
  Use when setting up role permissions in Updater.cs, implementing object-level security, exporting/importing
  roles, creating background job security contexts, or troubleshooting permission issues. Covers type-level
  vs object-level permissions, CurrentUserIdOperator, PermissionsReloadMode, and the role update caveat.
---

# XAF Security & Permissions

## How Type and Object Permissions Combine

The most specific explicit permission wins: member, then object, then type, then the role's Permission Policy ([docs 116172](https://docs.devexpress.com/eXpressAppFramework/116172)). It is **not** "both levels must allow". Within one role, for Read:

| Type permission | Object permission | Rows the user sees |
|---|---|---|
| Deny | none | none |
| **Deny** | **Allow [criteria]** | **only matching rows** |
| Allow | Allow [criteria] | **ALL rows: the object Allow does nothing** |
| Allow | Deny [criteria] | all rows except matching ones |
| not set, policy `DenyAllByDefault` | Allow [criteria] | matching rows, **plus rows granted automatically** (see below) |
| not set, policy `ReadOnlyAllByDefault` / `AllowAllByDefault` | Allow [criteria] | **ALL rows** |

If a row matches both an object Allow and an object Deny, Deny wins. Write and Delete follow the same table, except that `ReadOnlyAllByDefault` opens only Read and Navigate. **Create is type-level only**: `AddObjectPermission` throws `ArgumentOutOfRangeException` for `SecurityOperations.Create` and for combinations that contain it.

**To restrict a role to some rows, use type Deny plus object Allow** ([docs 113152](https://docs.devexpress.com/eXpressAppFramework/113152) use the same pattern):

```csharp
role.AddTypePermission<TimeEntry>(SecurityOperations.Read, SecurityPermissionState.Deny);
role.AddObjectPermissionFromLambda<TimeEntry>(
    SecurityOperations.Read,
    t => t.User!.ID == (Guid)CurrentUserIdOperator.CurrentUserId(),
    SecurityPermissionState.Allow);
```

- **Never add a type Allow for a type you filter with an object Allow**: every row becomes readable.
- **Set the type Deny explicitly**, even under `DenyAllByDefault`. Without it, XAF grants access automatically, next to the rows your criteria allow ([docs 116170](https://docs.devexpress.com/eXpressAppFramework/116170)):
  - **One-to-many association**: a role that reads `TeamMember` and has no permission on `TimeEntry` reads **every** `TimeEntry` through `TeamMember.TimeEntries`. On 26.1 this also happened in a role that has the object Allow (measured: 10000 rows visible instead of 5000). 26.2 keeps the criteria in that case.
  - **Plain reference property**, with `AutoAssociationReferencePropertyMode = AllMembers` (set by the Template Kit): a role that reads `Job` also reads every `TimeEntry` that a `Job.TimeEntry` property points at.
- **A Deny only counts inside its own role.** With the default `RolesMergingMode.GrantedInAnyRole`, the user sees the rows of all their roles together ([docs 400290](https://docs.devexpress.com/eXpressAppFramework/400290)). **A second role can open the filtered type even if it never mentions it**: through an association or a reference as above, or through a `ReadOnlyAllByDefault` or `AllowAllByDefault` policy. Set the type Deny in **every** role that the user can have next to the filtered one.
- **Object permissions are inherited.** An object Allow on a base class (`Document`, `IsPublic = true`) also opens the matching rows of a derived class (`Contract`), even when `Contract` has its own type Deny and criteria. To narrow the derived class, add an object Deny on it for the rows that must stay hidden.
- **Known cost of the type Deny**: on an existing record, that role cannot fill an *empty* association property that points to the filtered type, even when only Read is filtered (measured on 26.1 and 26.2). A plain reference without an association can be filled.

### Saving needs Read as well

XAF checks these on every save, for the object and for each changed property:

| Operation | Permissions the role needs |
|---|---|
| Save a new object | Create + Write + **Read** |
| Save a changed object | Write + **Read** |

- **New object**: the criteria are judged on the object as it is being saved. With an owner filter, set the owner before the commit (for example in `OnCreated`); otherwise the user cannot save their own new record.
- **Changed object, ordinary property**: the criteria must hold **both before the first change and at the save**. A role that may only write `Draft` orders cannot set an `Approved` order back to `Draft`.
- **Changed object, reference property: only the new state is checked.** If a role reads all orders and may write its own (`Owner.ID = CurrentUserId()`), code that sets `order.Owner` to the current user takes over someone else's order, and the save succeeds (measured on 26.2 through a secured object space). Filter Read with the same criteria as Write, or check the old owner in code before the change.
- The same checks apply to records that your code creates or changes in the user's secured object space.

### Prove a filter with counts

"The list looks right" does not prove a filter: an automatic grant shows extra rows that look normal. For each role:

1. Compare the number of rows the user sees with a `SELECT COUNT(*)` that has the same condition.
2. Request a row of someone else by key through the Web API. The answer must be 404.

## Setting Permissions in Updater.cs

The filtered examples assume a role with `PermissionPolicy = SecurityPermissionPolicy.DenyAllByDefault`. Under `AllowAllByDefault`, every operation you do not deny stays open for all rows: a Deny for `ReadWriteAccess` still lets the user delete other people's records.

### Type-level (broad access)

```csharp
role.AddTypePermissionsRecursively<Client>(SecurityOperations.ReadWriteAccess, SecurityPermissionState.Allow);
```

### Object-level with lambda (owner filtering)

```csharp
role.AddTypePermission<TimeEntry>(SecurityOperations.ReadWriteAccess, SecurityPermissionState.Deny);
role.AddObjectPermissionFromLambda<TimeEntry>(
    SecurityOperations.ReadWriteAccess,
    t => t.User!.ID == (Guid)CurrentUserIdOperator.CurrentUserId(),
    SecurityPermissionState.Allow);
```

### Object-level with string criteria

```csharp
role.AddTypePermission<Project>(SecurityOperations.Read, SecurityPermissionState.Deny);
role.AddObjectPermission<Project>(
    SecurityOperations.Read,
    "ProjectAssignments[User.ID = CurrentUserId()]",
    SecurityPermissionState.Allow);
```

### Member-level (specific properties)

The type Deny matters here too, for **Read and Write**. Without it, in `AllMembers` mode, a role that can read or write an object with a plain reference to `ApplicationUser` (such as `CreatedBy`) can also read or write that user's `StoredPassword`.

```csharp
role.AddTypePermission<ApplicationUser>(SecurityOperations.ReadWriteAccess, SecurityPermissionState.Deny);
role.AddObjectPermissionFromLambda<ApplicationUser>(   // saving needs Read on the own record
    SecurityOperations.Read,
    u => u.ID == (Guid)CurrentUserIdOperator.CurrentUserId(),
    SecurityPermissionState.Allow);
role.AddMemberPermissionFromLambda<ApplicationUser>(
    SecurityOperations.Write, "StoredPassword",
    u => u.ID == (Guid)CurrentUserIdOperator.CurrentUserId(),
    SecurityPermissionState.Allow);
```

## Role Permissions Do NOT Auto-Update

XAF creates roles on first run with `if (role == null)` checks. If the role already exists, code changes to permissions are **ignored**. After modifying permissions in Updater.cs:
- Drop and recreate the database, OR
- Update permissions manually via XAF Blazor admin UI

## PermissionsReloadMode

```csharp
((SecurityStrategy)securityStrategy).PermissionsReloadMode = PermissionsReloadMode.NoCache;
```

- `NoCache` (default): Permissions are loaded once per DbContext, so a new object space sees changed roles. Required for live role switching. Higher DB load.
- `CacheOnFirstAccess`: Cached until the user logs out. Fewer queries, but changes require re-login. No effect in the stateless XAF Web API Service ([docs 115638](https://docs.devexpress.com/eXpressAppFramework/115638)).

## Seed Data Pattern

```csharp
#if !RELEASE
    var adminRole = ObjectSpace.FirstOrDefault<PermissionPolicyRole>(r => r.Name == "Administrators");
    if (adminRole == null)
    {
        adminRole = ObjectSpace.CreateObject<PermissionPolicyRole>();
        adminRole.Name = "Administrators";
        adminRole.IsAdministrative = true;  // Bypasses ALL permission checks
    }
    // Create test users with known passwords for dev
    var admin = ObjectSpace.FirstOrDefault<ApplicationUser>(u => u.UserName == "Admin");
    if (admin == null) { /* create user, assign role */ }
    ObjectSpace.CommitChanges();
#endif
```

## Role Export/Import

### Type resolution (three-tier fallback)

When importing roles from JSON, resolve type names with:

```csharp
var type = XafTypesInfo.Instance.FindTypeInfo(typeName)?.Type  // XAF type system
        ?? Type.GetType(typeName)                               // Standard .NET
        ?? ScanAssemblies(typeName);                            // Assembly scan (last resort)
```

Store `Type.FullName` (not `AssemblyQualifiedName`) — AQN breaks on every recompilation.

### Nested permission clearing order

When updating existing roles, delete children before parents:

```csharp
while (role.TypePermissions.Count > 0) {
    var tp = role.TypePermissions[0];
    while (tp.ObjectPermissions.Count > 0) objectSpace.Delete(tp.ObjectPermissions[0]);
    while (tp.MemberPermissions.Count > 0) objectSpace.Delete(tp.MemberPermissions[0]);
    objectSpace.Delete(tp);
}
```

## Non-Persistent Objects and AllowEdit

The security system sets `Info.AllowEdit = false` on ListViews for `[DomainComponent]` types because no type permissions exist for them. Setting `listView.AllowEdit.SetItemValue("key", true)` alone is NOT enough — the BoolList ANDs all items, and `Info.AllowEdit = false` overrides everything.

```csharp
// Must override BOTH the model default AND the security system
listView.Model.AllowEdit = true;                              // Model default is false
listView.AllowEdit.SetItemValue("Info.AllowEdit", true);      // Security system blocks this
listView.AllowEdit.SetItemValue("MyController", true);        // Your own flag
```

### BoolList Debugging

When `AllowEdit.ResultValue` is unexpectedly `false`, enumerate all items to find the blocker:

```csharp
var items = string.Join(", ", listView.AllowEdit.GetKeys()
    .Select(k => $"{k}={listView.AllowEdit[k]}"));
logger.LogInformation("AllowEdit items: [{Items}]", items);
// Output: AllowEdit items: [DataAccessModeSupportsEdit=True, Info.AllowEdit=False, MyKey=True]
```

Works the same for `AllowNew`, `AllowDelete`, and any XAF `BoolList`.

## Delete Permission Gotcha

If users need to unpin/remove items, the role must include Delete:

```csharp
const string ReadWriteDelete = SecurityOperations.ReadWriteAccess + ";" + SecurityOperations.Delete;
role.AddTypePermission<UserPreference>(ReadWriteDelete, SecurityPermissionState.Deny);
role.AddObjectPermissionFromLambda<UserPreference>(
    ReadWriteDelete,
    p => p.User!.ID == (Guid)CurrentUserIdOperator.CurrentUserId(),   // own rows only
    SecurityPermissionState.Allow);
role.AddTypePermission<UserPreference>(SecurityOperations.Create, SecurityPermissionState.Allow);
```

Missing Delete causes "prohibited by security rules" on remove operations.

## Background Job Security Context

Hangfire/background jobs run with no authenticated user. XAF throws `UserFriendlySecurityException: The user name must not be empty`.

**Solution**: Create a service user and authenticate in the job scope:

```csharp
public class XafJobScopeInitializer : IJobScopeInitializer
{
    public void Initialize(IServiceProvider scopeProvider)
    {
        var userManager = scopeProvider.GetRequiredService<UserManager>();
        var signInManager = scopeProvider.GetRequiredService<SignInManager>();
        var user = userManager.FindUserByName("HangfireJob");
        signInManager.SignIn(user);
    }
}
```

- Must run **inside** the service scope (UserManager/SignInManager are scoped)
- Service user needs a minimal role with read-only access to required types
- For operations that bypass security entirely, use `INonSecuredObjectSpaceFactory`

## Non-Secured ObjectSpace

For background operations that should bypass security (audit recording, AI tools):

```csharp
var scope = serviceProvider.CreateScope();
var factory = scope.ServiceProvider.GetRequiredService<INonSecuredObjectSpaceFactory>();
var os = factory.CreateNonSecuredObjectSpace(entityType);
```

Always dispose both the ObjectSpace and the scope.

## Hangfire + XAF DbContext Incompatibility

XAF's `ChangingAndChangedNotificationsWithOriginalValues` change tracking strategy is incompatible with Hangfire background threads. Use raw `SqlConnection` for data access in Hangfire jobs, not the XAF DbContext.

## ApplicationUser Pattern

```csharp
[DefaultProperty(nameof(UserName))]
public class ApplicationUser : PermissionPolicyUser,
    ISecurityUserWithLoginInfo, ISecurityUserLockout
{
    public virtual int AccessFailedCount { get; set; }
    public virtual DateTime LockoutEnd { get; set; }

    [Browsable(false)]
    [Aggregated]
    public virtual IList<ApplicationUserLoginInfo> UserLogins { get; set; }
        = new ObservableCollection<ApplicationUserLoginInfo>();
}
```

- Inherit `PermissionPolicyUser` (not custom base)
- `ISecurityUserWithLoginInfo` enables OAuth
- `ISecurityUserLockout` enables password lockout
- `ApplicationUserLoginInfo` type must be registered in Security config
