---
name: xaf-playwright-testing
description: >
  E2E test DevExpress XAF Blazor Server applications with Playwright. Use when setting up a
  Playwright test project for an XAF app, writing page objects for XAF Blazor pages, handling
  the XAF login flow, or troubleshooting flaky XAF E2E tests. Covers Microsoft.Playwright.NUnit
  + PageTest base class, robust selectors for DevExpress Blazor components, screenshot-on-failure,
  per-test authentication, and the localization-resilient locator pattern. Triggers: XAF Playwright,
  XAF E2E testing, XAF Blazor automation, DevExtreme Blazor selector, PageTest XAF, AuthenticatedTestBase.
---

# XAF Blazor E2E Testing with Playwright

## Project Layout

```
YourApp.Playwright/
├── Configuration/TestSettings.cs       # appsettings.test.json binding
├── Fixtures/AuthenticatedTestBase.cs   # login + screenshot fixture
├── Pages/                              # Page Objects (LoginPage, MainPage, ...)
├── Tests/                              # NUnit test classes
├── appsettings.test.json
└── .runsettings
```

## Required Packages

```xml
<PackageReference Include="Microsoft.Playwright.NUnit" Version="1.58.0" />
<PackageReference Include="NUnit" Version="3.14.0" />
<PackageReference Include="NUnit3TestAdapter" Version="4.5.0" />
<PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.8.0" />
<PackageReference Include="Microsoft.Extensions.Configuration.Json" Version="10.0.4" />
<PackageReference Include="Microsoft.Extensions.Configuration.Binder" Version="10.0.4" />
```

Copy `appsettings.test.json` and `.runsettings` to output:

```xml
<ItemGroup>
  <None Update="appsettings.test.json"><CopyToOutputDirectory>Always</CopyToOutputDirectory></None>
  <None Update=".runsettings"><CopyToOutputDirectory>Always</CopyToOutputDirectory></None>
</ItemGroup>
<ItemGroup>
  <Using Include="NUnit.Framework" />
</ItemGroup>
```

After first build, install browsers:

```powershell
powershell -File YourApp.Playwright/bin/Debug/net10.0/playwright.ps1 install chromium
```

## Authenticated Test Base

Inherit `PageTest` from `Microsoft.Playwright.NUnit` — it gives you `Page`, `Context`, and `Browser` per test automatically. Do **not** spin up your own playwright instance.

```csharp
public class AuthenticatedTestBase : PageTest
{
    protected TestSettings Settings => TestSettings.Instance;
    protected LoginPage LoginPage => new(Page);

    public override BrowserNewContextOptions ContextOptions() => new()
    {
        ViewportSize = new ViewportSize { Width = 1920, Height = 1080 },
        IgnoreHTTPSErrors = true,  // XAF dev cert
    };

    [SetUp]
    public async Task SetUpAuthentication()
    {
        Page.SetDefaultTimeout(Settings.DefaultTimeout);
        Page.SetDefaultNavigationTimeout(Settings.DefaultTimeout);

        await Page.GotoAsync(Settings.BaseUrl, new() { WaitUntil = WaitUntilState.DOMContentLoaded });
        await WaitForXafAsync();

        if (await LoginPage.IsVisibleAsync())
            await LoginPage.LoginAsync(Settings.AdminUser, Settings.AdminPassword);
    }

    // XAF removes this panel when the content is rendered and the toolbars have loaded. Call it after every GotoAsync.
    protected Task WaitForXafAsync() =>
        Expect(Page.Locator("#applicationLoadingPanel")).ToBeHiddenAsync(new() { Timeout = 60_000 });

    [TearDown]
    public async Task TearDownScreenshot()
    {
        if (TestContext.CurrentContext.Result.Outcome.Status == TestStatus.Failed
            && Settings.Screenshots.OnFailure)
        {
            await TakeScreenshotAsync();
        }
    }
}
```

`IgnoreHTTPSErrors = true` is mandatory if you hit XAF on the local dev cert.

## XAF Login Page Selectors

XAF Blazor renders login form elements with inconsistent IDs/classes depending on theme, locale, and DevExpress version. Use **multi-fallback locators** with `.First` so one broken selector doesn't fail the whole suite.

```csharp
public ILocator UserNameInput => _page.Locator(
    "input[name='UserName'], #UserName, input[placeholder*='user' i], " +
    "input[aria-label*='user' i], .dxbl-text-edit input[type='text']").First;

public ILocator PasswordInput => _page.Locator("input[type='password']").First;

public ILocator LoginButton => _page.GetByRole(AriaRole.Button,
    new() { NameRegex = new Regex("^\\s*(Log In|Aanmelden)\\s*$") }).First;   // not "Log In with Microsoft"
```

The `[placeholder*='user' i]` (case-insensitive contains) and multi-language button text (`Log In`, `Aanmelden`) make tests survive UI rebrands and localization changes.

**Use the Log In button, not the user name box, to tell whether the login page is showing.** After login, the last fallback of `UserNameInput` also matches a list's search box.

## Page Object Pattern

One class per logical page. Hold the `IPage`, expose `ILocator` properties for elements, and add task-oriented `async` methods.

```csharp
public class LoginPage(IPage page)
{
    private readonly IPage _page = page;

    public ILocator UserNameInput => _page.Locator(...).First;
    public ILocator PasswordInput => _page.Locator(...).First;
    public ILocator LoginButton => _page.Locator(...).First;

    public async Task LoginAsync(string user, string pwd)
    {
        // The form is prerendered: a click before the circuit is wired up is lost, so retry.
        for (var attempt = 1; ; attempt++)
        {
            await UserNameInput.FillAsync(user);
            await PasswordInput.FillAsync(pwd);
            await LoginButton.ClickAsync();
            try
            {
                await Assertions.Expect(LoginButton).ToBeHiddenAsync(new() { Timeout = 20_000 });
                return;   // logged in
            }
            catch (PlaywrightException) when (attempt < 3)
            {
                if (!await LoginButton.IsVisibleAsync()) return;   // login finished just after the wait
            }
        }
    }

    public async Task<bool> IsVisibleAsync(float timeout = 5000)
    {
        try
        {
            await LoginButton.WaitForAsync(new() { State = WaitForSelectorState.Visible, Timeout = timeout });
            return true;
        }
        catch { return false; }
    }
}
```

`IsVisibleAsync` swallowing the timeout exception lets the fixture branch ("if login page visible, log in") without try/catch noise in callers.

## TestSettings Singleton

```csharp
public sealed class TestSettings
{
    private static readonly Lazy<TestSettings> _instance = new(() =>
    {
        var cfg = new ConfigurationBuilder()
            .SetBasePath(AppContext.BaseDirectory)
            .AddJsonFile("appsettings.test.json", optional: false, reloadOnChange: false)
            .Build();
        var s = new TestSettings();
        cfg.Bind(s);
        return s;
    });

    public static TestSettings Instance => _instance.Value;

    public string BaseUrl { get; set; } = "https://localhost:5003";
    public string AdminUser { get; set; } = "Admin";
    public string AdminPassword { get; set; } = "";
    public float DefaultTimeout { get; set; } = 30000;
    public ScreenshotSettings Screenshots { get; set; } = new();
}
```

`appsettings.test.json` lives alongside the test DLL and is **gitignored if it contains passwords**.

## Screenshot on Failure

```csharp
protected async Task TakeScreenshotAsync(string? suffix = null)
{
    var dir = Path.Combine(AppContext.BaseDirectory, Settings.Screenshots.Directory);
    Directory.CreateDirectory(dir);

    var name = TestContext.CurrentContext.Test.Name;
    var ts = DateTime.Now.ToString("yyyy-MM-dd_HH-mm-ss");
    var path = Path.Combine(dir, $"{name}_{ts}{(suffix is null ? "" : "_" + suffix)}.png");

    await Page.ScreenshotAsync(new() { Path = path, FullPage = true });
    TestContext.AddTestAttachment(path);
}
```

`TestContext.AddTestAttachment` makes the screenshot show up in the NUnit test result, which is critical in CI.

## Waiting for XAF Blazor

XAF Blazor renders over a SignalR circuit, and no `WaitUntil` value tells you that the circuit is ready. Navigate with `DOMContentLoaded`, then wait until `#applicationLoadingPanel` is hidden (`WaitForXafAsync` above). On a page without a toolbar, such as login, the circuit may still not be ready after that: repeat the first action until you see its effect, as `LoginAsync` does. Do not wait for `NetworkIdle`: it says nothing about the circuit, and it never fires when something on the page keeps polling.

For post-click waits, use Playwright's web-first assertions, not `Task.Delay`:

```csharp
await Expect(NavigationHubPage.HubContainer).ToBeVisibleAsync();
await Expect(Page.Locator(".dxbl-grid tbody tr[data-visible-index]").First).ToBeVisibleAsync();
```

`Expect` auto-retries until the timeout expires, which handles the circuit reconnect/rerender race. The one place that needs a fixed pause is the date editor, below.

## Filling XAF Forms

`[data-action-name='Save']` finds an action button by its caption. An editor is found through its label, whose class carries the layout item's ID in lower case. That ID is normally the property name:

```csharp
ILocator Item(string property) =>
    Page.Locator($".dxbl-fl-item:has(label.xaf-item-{property.ToLowerInvariant().Replace(".", "_")})").Last;
ILocator Editor(string property) =>
    Item(property).Locator(".dxbl-fl-ctrl input, .dxbl-fl-ctrl textarea").First;  // long text is a textarea
```

**Text and numbers**: `FillAsync`, then Tab. The value is committed when the editor loses focus.

**Dates**: type the keys. `FillAsync` is not reliable here: it worked for date-only editors in two 26.2.3 apps, and was ignored in another app.

```csharp
async Task FillDateAsync(string property, string text)   // text in the browser's culture, e.g. "12/27/2026"
{
    var editor = Editor(property);
    await editor.ClickAsync();
    await Page.WaitForTimeoutAsync(300);        // DX 26.2: without it most attempts lose the typed date
    await editor.PressAsync("Control+A");
    await editor.PressSequentiallyAsync(text, new() { Delay = 60 });   // needed when the editor also has a time
    await Expect(editor).ToHaveValueAsync(text);
    await editor.PressAsync("Tab");
}
```

**Enums and lookups**: open the list with the mouse and click the option by its exact text. A lookup in view mode has no dropdown button; its Edit button opens the list.

```csharp
async Task SelectAsync(string property, string text)
{
    await Item(property).Locator(".dxbl-edit-btn-dropdown, .xaf-lookup-viewmode-editor button").First.ClickAsync();
    await Page.Locator("[role=option]:visible")
        .Filter(new() { HasTextRegex = new Regex($"^\\s*{Regex.Escape(text)}\\s*$") }).ClickAsync();
}
```

Two limits of this helper:

- **Long lists**: a lookup only renders the options that are in view. Type part of the text into the editor first, so that the list filters.
- **Lookups with several columns**: an option's text is all its columns together, so match on a part of it.

It does not work for a lookup in Search mode. Since 26.1 that is a text box with a Find button, which opens a separate search dialog ([T1324212](https://supportcenter.devexpress.com/ticket/details/T1324212)).

**Reading a value back**: use a retrying `Expect(editor).ToHaveValueAsync(...)`, never a single `InputValueAsync()`. Editors write their text a moment after they lose focus.

### Did the save work?

```csharp
var save = Page.Locator("[data-action-name='Save']").First;
await Expect(save).Not.ToHaveClassAsync(new Regex("dxbl-disabled"));   // the edit has reached the server
await save.ClickAsync();
await Expect(save).ToHaveClassAsync(new Regex("dxbl-disabled"));       // saved
```

Without the first check the test can pass without saving: on an existing record, Save is disabled until the first change arrives.

- **Saved**: the Save button gets the `dxbl-disabled` class.
- **Refused**: the message is the `title` of the `.validation-invalid` editor, and also appears in `.xaf-alert-message:visible`. Always add `:visible`: hidden copies of the message elements are always in the page, so `GetByText` finds the wrong one.

## .runsettings — Headed Mode for Local Debugging

```xml
<RunSettings>
  <Playwright>
    <BrowserName>chromium</BrowserName>
    <LaunchOptions>
      <Headless>false</Headless>
      <SlowMo>250</SlowMo>
    </LaunchOptions>
  </Playwright>
</RunSettings>
```

Headless is default in CI. Locally, run with `dotnet test --settings .runsettings` to watch the browser.

## Running

```bash
# Headed local
dotnet test YourApp.Playwright --settings YourApp.Playwright/.runsettings

# Headless CI
dotnet test YourApp.Playwright
```

The XAF app **must already be running** at `BaseUrl` before the tests start. These tests do not host the app.

## Gotchas

- **`#if DEBUG` auth modes**: if your XAF app forces SSO in Release builds, your Playwright tests need either Test environment (see `xaf-environment-auth`) or a publish profile that disables SSO. Otherwise login fails silently.
- **PageTest vs Playwright**: do NOT use `[OneTimeSetUp]` to instantiate `IPlaywright` yourself — `PageTest` already manages it. You'll get "browser closed" errors if you mix.
- **Locator `.First`**: required when a selector matches multiple candidates (XAF wraps inputs in nested editors). Without `.First`, Playwright throws strict-mode violation.
- **Browsers**: `playwright install chromium` must be re-run after every Playwright NuGet upgrade. In CI, run it as a build step.
