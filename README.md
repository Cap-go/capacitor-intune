# @capgo/capacitor-intune

Make your Capacitor app manageable with Microsoft Intune: enroll accounts, apply app protection policies, read app config and sign in with MSAL. Ship to enterprises that require Intune MAM.

<a href="https://capgo.app/?ref=plugin_intune"><img src="https://capgo.app/readme-banner.svg?repo=Cap-go/capacitor-intune" alt="Capgo - Build Capacitor apps with AI, ship updates instantly" /></a>

<div align="center">
  <p><b>Capgo</b>: push fixes to your Capacitor users in minutes, build signed iOS and Android apps without a Mac, and roll back in one click.</p>
  <h2><a href="https://capgo.app/register/?ref=plugin_intune">➡️ Get started for free</a></h2>
  <p>14-day unlimited free trial. No credit card required</p>
</div>

> 🤖 **Building with an AI coding agent?** Install [Capgo skills](https://capgo.app/skills/?ref=plugin_intune) so Claude Code, Codex, Cursor, Copilot, or Gemini CLI know how to install and use `@capgo/capacitor-intune` in your Capacitor app: `npx skills add Cap-go/capgo-skills`. Then ask your agent: *"Add @capgo/capacitor-intune to my Capacitor app and wire it up."* [Agent setup guides](https://capgo.app/agents/?ref=plugin_intune) · [Hosted MCP](https://capgo.app/docs/ai/mcp/?ref=plugin_intune)

<p align="center">
  <img src="https://raw.githubusercontent.com/Cap-go/capacitor-intune/main/assets/github-social-preview.png" alt="@capgo/capacitor-intune for Capacitor apps" width="300" />
</p>

## Built and maintained with AI

We build, improve and fix our plugins with heavy use of AI, so issues usually get fixed in under a day and pull requests get feedback the same day. A human still reviews, tests and merges 50+ pull requests daily.

- Most plugin issues get a fix pull request the same day, often within a couple of hours, and are usually resolved in one to two days.
- Every pull request goes through our AI review system, usually within minutes.
- Our AI pre-checks tests, code review, conventions and security, then a human reviews, tests and merges.
- A human, Martin, reviews, tests and merges 50+ pull requests every day.
- In the last 90 days, 95% of plugin issues were resolved.

[Learn more about how we build with AI](https://capgo.app/docs/plugins/ai-engineering/)

## Key features

- **MSAL sign-in**: `acquireToken()` and `acquireTokenSilent()` return Microsoft access tokens.
- **Enrollment**: `registerAndEnrollAccount()`, `loginAndEnrollAccount()`, `enrolledAccount()` and `deRegisterAndUnenrollAccount()`.
- **App config and policy**: `appConfig()`, `getPolicy()` and `groupName()`, with `appConfigChange` and `policyChange` events.
- **Diagnostics**: `sdkVersion()` and `displayDiagnosticConsole()`.
- **Official SDKs**: Intune App SDK and MSAL on iOS and Android.
- **Platforms**: iOS and Android. Not available on web.

## What it covers

- Interactive and silent Microsoft sign-in with MSAL.
- Intune account registration, enrollment, logout, and selective wipe helpers.
- Native Intune app configuration and app protection policy access.
- Native change listeners for policy and app config refresh events.
- iOS and Android native Intune SDK integration from one Capacitor API.

## Platform requirements

- Capacitor 9+
- Android with the Microsoft Intune Android SDK `12.0.3`
- iOS with the Microsoft Intune iOS SDK `21.5.1`
- iOS deployment target `17.0+`

Ionic's Intune docs currently note that, starting January 19, 2026, apps built with Xcode 26 must use Intune iOS SDK `21.1.0` or later. This plugin bundles `21.5.1` for that reason.

## Compatibility

| Plugin version | Capacitor compatibility | Maintained |
| -------------- | ----------------------- | ---------- |
| v9.\*.\*       | v9.\*.\*                | ✅          |
| v8.\*.\*       | v8.\*.\*                | On demand   |

> **Note:** The major version of this plugin follows the major version of Capacitor. Use the version that matches your Capacitor installation (for example, plugin v9 for Capacitor 9).

## Migrating from v8 to v9

v9 of `@capgo/capacitor-intune` targets Capacitor 9. Update Capacitor and this plugin together, then sync the native projects:

```bash
npm install @capacitor/core@^9.0.0 @capacitor/cli@^9.0.0 @capacitor/ios@^9.0.0 @capacitor/android@^9.0.0 @capgo/capacitor-intune@^9.0.0
npx cap sync
```

Capacitor 9 needs Node.js 24+, iOS 16+ (Xcode 27) and Android minSdk 26 / compileSdk 37. Follow the official [Capacitor 9 update guide](https://capacitorjs.com/docs/updating/9-0) for the app side changes.

No plugin API was removed: the JavaScript API of v9 is the same as v8.

## Install

You can use our AI-Assisted Setup to install the plugin. Add the Capgo skills to your AI tool using the following command:

```bash
npx skills add https://github.com/cap-go/capacitor-skills --skill capacitor-plugins
```

Then use the following prompt:

```text
Use the `capacitor-plugins` skill from `cap-go/capacitor-skills` to install the `@capgo/capacitor-intune` plugin in my project.
```

If you prefer Manual Setup, install the plugin by running the following commands and follow the platform-specific instructions below:

```bash
bun add @capgo/capacitor-intune
bunx cap sync
```

## Native setup

This plugin wraps the native Intune SDKs, but your app still needs the host-project configuration Microsoft and Ionic require.

### Android

1. Add the Intune Gradle plugin to your app project's `android/build.gradle` buildscript classpath.
2. Add the Duo Maven feed Ionic calls out for current Intune Android SDK builds.
3. Apply `com.microsoft.intune.mam` in your app module.
4. Add the Intune SDK AAR and keep `android.enableResourceOptimizations=false`.
5. Add `android:name="app.capgo.intune.IntuneApplication"` to your `<application>` tag if you do not already use a custom `Application`.
6. If you do use a custom `Application`, extend `MAMApplication` and register `IntuneMamServiceAuthenticationCallback` in `onMAMCreate()`.
7. Add broker/auth queries plus the `BrowserTabActivity` intent filter for your `msauth://` redirect URI.
8. Create `android/app/src/main/res/raw/auth_config.json` with your MSAL app registration details.

Minimal `auth_config.json` example:

```json
{
  "client_id": "YOUR_CLIENT_ID",
  "authorization_user_agent": "BROWSER",
  "redirect_uri": "msauth://YOUR_PACKAGE/YOUR_SIGNATURE_HASH",
  "broker_redirect_uri_registered": true,
  "account_mode": "MULTIPLE",
  "authorities": [
    {
      "type": "AAD",
      "audience": {
        "type": "AzureADMyOrg"
      }
    }
  ]
}
```

If you target Android 16+, Ionic's docs also recommend `android:enableOnBackInvokedCallback="false"` on the `<application>` tag until the Intune SDK updates its back navigation support.

### iOS

1. Add your Intune and MSAL settings under `IntuneMAMSettings` in `Info.plist`.
2. Configure your URL scheme / redirect URI for MSAL.
3. Forward the auth callback URL to `MSALPublicClientApplication.handleMSALResponse(...)` from `AppDelegate`.
4. Run Microsoft's `IntuneMAMConfigurator` against your app's `Info.plist` and entitlements.
5. Keep the iOS deployment target at `17.0+`.

Minimal `Info.plist` configuration:

```xml
<key>IntuneMAMSettings</key>
<dict>
  <key>ADALClientId</key>
  <string>YOUR_CLIENT_ID</string>
  <key>ADALRedirectUri</key>
  <string>msauth.com.example.app://auth</string>
  <key>ADALAuthority</key>
  <string>https://login.microsoftonline.com/common</string>
</dict>
```

`AppDelegate.swift` example:

```swift
import MSAL

func application(
  _ app: UIApplication,
  open url: URL,
  options: [UIApplication.OpenURLOptionsKey: Any] = [:]
) -> Bool {
  return MSALPublicClientApplication.handleMSALResponse(
    url,
    sourceApplication: options[.sourceApplication] as? String
  )
}
```

## Usage

```ts
import { IntuneMAM } from '@capgo/capacitor-intune';

await IntuneMAM.addListener('appConfigChange', (result) => {
  console.log('Intune app config changed', result.accountId);
});

await IntuneMAM.addListener('policyChange', (result) => {
  console.log('Intune policy changed', result.accountId);
});

const auth = await IntuneMAM.acquireToken({
  scopes: ['https://graph.microsoft.com/.default'],
  loginHint: 'alex@example.com',
});

await IntuneMAM.registerAndEnrollAccount({ accountId: auth.accountId });

const user = await IntuneMAM.enrolledAccount();
const appConfig = await IntuneMAM.appConfig({ accountId: auth.accountId });
const policy = await IntuneMAM.getPolicy({ accountId: auth.accountId });
const versions = await IntuneMAM.sdkVersion();

console.log({ user, appConfig, policy, versions });
```

## Notes

- Web is not supported; the web implementation throws an unavailable error.
- The plugin does not create your Azure app registration, Intune policies, `auth_config.json`, or iOS entitlements for you.
- For iOS, follow Microsoft's latest Intune MAM configurator and entitlement guidance in addition to the plugin setup above.

## API

<docgen-index>

* [`acquireToken(...)`](#acquiretoken)
* [`acquireTokenSilent(...)`](#acquiretokensilent)
* [`registerAndEnrollAccount(...)`](#registerandenrollaccount)
* [`loginAndEnrollAccount()`](#loginandenrollaccount)
* [`enrolledAccount()`](#enrolledaccount)
* [`deRegisterAndUnenrollAccount(...)`](#deregisterandunenrollaccount)
* [`logoutOfAccount(...)`](#logoutofaccount)
* [`appConfig(...)`](#appconfig)
* [`getPolicy(...)`](#getpolicy)
* [`groupName(...)`](#groupname)
* [`sdkVersion()`](#sdkversion)
* [`displayDiagnosticConsole()`](#displaydiagnosticconsole)
* [`addListener('appConfigChange', ...)`](#addlistenerappconfigchange-)
* [`addListener('policyChange', ...)`](#addlistenerpolicychange-)
* [`removeAllListeners()`](#removealllisteners)
* [`getPluginVersion()`](#getpluginversion)
* [Interfaces](#interfaces)
* [Type Aliases](#type-aliases)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

### acquireToken(...)

```typescript
acquireToken(options: AcquireTokenOptions) => Promise<IntuneMAMAcquireToken>
```

Present the Microsoft sign-in flow and return an access token plus the account metadata.

| Param         | Type                                                                |
| ------------- | ------------------------------------------------------------------- |
| **`options`** | <code><a href="#acquiretokenoptions">AcquireTokenOptions</a></code> |

**Returns:** <code>Promise&lt;<a href="#intunemamacquiretoken">IntuneMAMAcquireToken</a>&gt;</code>

--------------------


### acquireTokenSilent(...)

```typescript
acquireTokenSilent(options: AcquireTokenSilentOptions) => Promise<IntuneMAMAcquireToken>
```

Acquire a token from the MSAL cache for a previously signed-in user.

| Param         | Type                                                                            |
| ------------- | ------------------------------------------------------------------------------- |
| **`options`** | <code><a href="#acquiretokensilentoptions">AcquireTokenSilentOptions</a></code> |

**Returns:** <code>Promise&lt;<a href="#intunemamacquiretoken">IntuneMAMAcquireToken</a>&gt;</code>

--------------------


### registerAndEnrollAccount(...)

```typescript
registerAndEnrollAccount(options: RegisterAndEnrollAccountOptions) => Promise<void>
```

Register a previously authenticated account with Intune and start enrollment.

| Param         | Type                                                                                        |
| ------------- | ------------------------------------------------------------------------------------------- |
| **`options`** | <code><a href="#registerandenrollaccountoptions">RegisterAndEnrollAccountOptions</a></code> |

--------------------


### loginAndEnrollAccount()

```typescript
loginAndEnrollAccount() => Promise<void>
```

Ask Intune to authenticate and enroll a user without first requesting an app token.

--------------------


### enrolledAccount()

```typescript
enrolledAccount() => Promise<IntuneMAMUser | undefined>
```

Return the currently enrolled Intune account, if one is available.

**Returns:** <code>Promise&lt;<a href="#intunemamuser">IntuneMAMUser</a>&gt;</code>

--------------------


### deRegisterAndUnenrollAccount(...)

```typescript
deRegisterAndUnenrollAccount(user: IntuneMAMUser) => Promise<void>
```

Deregister the account from Intune and trigger selective wipe when applicable.

| Param      | Type                                                    |
| ---------- | ------------------------------------------------------- |
| **`user`** | <code><a href="#intunemamuser">IntuneMAMUser</a></code> |

--------------------


### logoutOfAccount(...)

```typescript
logoutOfAccount(user: IntuneMAMUser) => Promise<void>
```

Sign the user out of MSAL without unenrolling the Intune account.

| Param      | Type                                                    |
| ---------- | ------------------------------------------------------- |
| **`user`** | <code><a href="#intunemamuser">IntuneMAMUser</a></code> |

--------------------


### appConfig(...)

```typescript
appConfig(user: IntuneMAMUser) => Promise<IntuneMAMAppConfig>
```

Fetch the remote Intune app configuration for a managed account.

| Param      | Type                                                    |
| ---------- | ------------------------------------------------------- |
| **`user`** | <code><a href="#intunemamuser">IntuneMAMUser</a></code> |

**Returns:** <code>Promise&lt;<a href="#intunemamappconfig">IntuneMAMAppConfig</a>&gt;</code>

--------------------


### getPolicy(...)

```typescript
getPolicy(user: IntuneMAMUser) => Promise<IntuneMAMPolicy>
```

Fetch the currently effective Intune app protection policy for a managed account.

| Param      | Type                                                    |
| ---------- | ------------------------------------------------------- |
| **`user`** | <code><a href="#intunemamuser">IntuneMAMUser</a></code> |

**Returns:** <code>Promise&lt;<a href="#intunemampolicy">IntuneMAMPolicy</a>&gt;</code>

--------------------


### groupName(...)

```typescript
groupName(user: IntuneMAMUser) => Promise<IntuneMAMGroupName>
```

Convenience helper that resolves the `GroupName` app configuration value when present.

| Param      | Type                                                    |
| ---------- | ------------------------------------------------------- |
| **`user`** | <code><a href="#intunemamuser">IntuneMAMUser</a></code> |

**Returns:** <code>Promise&lt;<a href="#intunemamgroupname">IntuneMAMGroupName</a>&gt;</code>

--------------------


### sdkVersion()

```typescript
sdkVersion() => Promise<IntuneMAMVersionInfo>
```

Return the native Intune and MSAL SDK versions bundled by this plugin.

**Returns:** <code>Promise&lt;<a href="#intunemamversioninfo">IntuneMAMVersionInfo</a>&gt;</code>

--------------------


### displayDiagnosticConsole()

```typescript
displayDiagnosticConsole() => Promise<void>
```

Show the native Intune diagnostics UI.

--------------------


### addListener('appConfigChange', ...)

```typescript
addListener(eventName: 'appConfigChange', listenerFunc: (info: IntuneMAMChangeEvent) => void) => Promise<PluginListenerHandle>
```

Listen for remote app configuration refreshes.

| Param              | Type                                                                                     |
| ------------------ | ---------------------------------------------------------------------------------------- |
| **`eventName`**    | <code>'appConfigChange'</code>                                                           |
| **`listenerFunc`** | <code>(info: <a href="#intunemamchangeevent">IntuneMAMChangeEvent</a>) =&gt; void</code> |

**Returns:** <code>Promise&lt;<a href="#pluginlistenerhandle">PluginListenerHandle</a>&gt;</code>

--------------------


### addListener('policyChange', ...)

```typescript
addListener(eventName: 'policyChange', listenerFunc: (info: IntuneMAMChangeEvent) => void) => Promise<PluginListenerHandle>
```

Listen for remote app protection policy refreshes.

| Param              | Type                                                                                     |
| ------------------ | ---------------------------------------------------------------------------------------- |
| **`eventName`**    | <code>'policyChange'</code>                                                              |
| **`listenerFunc`** | <code>(info: <a href="#intunemamchangeevent">IntuneMAMChangeEvent</a>) =&gt; void</code> |

**Returns:** <code>Promise&lt;<a href="#pluginlistenerhandle">PluginListenerHandle</a>&gt;</code>

--------------------


### removeAllListeners()

```typescript
removeAllListeners() => Promise<void>
```

Remove all registered listeners for this plugin instance.

--------------------


### getPluginVersion()

```typescript
getPluginVersion() => Promise<{ version: string; }>
```

Get the native Capacitor plugin version.

On web, resolves with `{ version: 'web' }`.

On a native binary built before this method existed (9.1.0), the call rejects with
code `UNIMPLEMENTED`: treat that as a plugin version older than 9.1.0.
A binary without this plugin also rejects with `UNIMPLEMENTED`, so check
`Capacitor.isPluginAvailable('IntuneMAM')` first: when it returns `false`, the
binary has no plugin version and every IntuneMAM method fails.

**Returns:** <code>Promise&lt;{ version: string; }&gt;</code>

**Since:** 9.1.0

--------------------


### Interfaces


#### IntuneMAMAcquireToken

| Prop                    | Type                |
| ----------------------- | ------------------- |
| **`accountId`**         | <code>string</code> |
| **`accessToken`**       | <code>string</code> |
| **`accountIdentifier`** | <code>string</code> |
| **`idToken`**           | <code>string</code> |
| **`username`**          | <code>string</code> |
| **`tenantId`**          | <code>string</code> |
| **`authority`**         | <code>string</code> |


#### AcquireTokenOptions

Interactive token acquisition options.

| Prop              | Type                  | Description                                                            | Default            |
| ----------------- | --------------------- | ---------------------------------------------------------------------- | ------------------ |
| **`scopes`**      | <code>string[]</code> | Scopes to request, for example `https://graph.microsoft.com/.default`. |                    |
| **`forcePrompt`** | <code>boolean</code>  | When true, always show the Microsoft account picker or sign-in UI.     | <code>false</code> |
| **`loginHint`**   | <code>string</code>   | Optional login hint for the interactive sign-in flow.                  |                    |


#### AcquireTokenSilentOptions

Silent token acquisition options.

| Prop               | Type                  | Description                                                                | Default            |
| ------------------ | --------------------- | -------------------------------------------------------------------------- | ------------------ |
| **`scopes`**       | <code>string[]</code> | Scopes to request, for example `https://graph.microsoft.com/.default`.     |                    |
| **`accountId`**    | <code>string</code>   | Microsoft Entra object ID returned by `acquireToken` or `enrolledAccount`. |                    |
| **`forceRefresh`** | <code>boolean</code>  | When true, bypass the cached access token and request a fresh one.         | <code>false</code> |


#### RegisterAndEnrollAccountOptions

| Prop            | Type                | Description                                           |
| --------------- | ------------------- | ----------------------------------------------------- |
| **`accountId`** | <code>string</code> | Microsoft Entra object ID returned by `acquireToken`. |


#### IntuneMAMUser

| Prop                    | Type                |
| ----------------------- | ------------------- |
| **`accountId`**         | <code>string</code> |
| **`accountIdentifier`** | <code>string</code> |
| **`username`**          | <code>string</code> |
| **`tenantId`**          | <code>string</code> |
| **`authority`**         | <code>string</code> |


#### IntuneMAMAppConfig

| Prop            | Type                                                              |
| --------------- | ----------------------------------------------------------------- |
| **`accountId`** | <code>string</code>                                               |
| **`fullData`**  | <code><a href="#record">Record</a>&lt;string, string&gt;[]</code> |
| **`values`**    | <code><a href="#record">Record</a>&lt;string, string&gt;</code>   |
| **`conflicts`** | <code>string[]</code>                                             |


#### IntuneMAMPolicy

| Prop                           | Type                 |
| ------------------------------ | -------------------- |
| **`accountId`**                | <code>string</code>  |
| **`isPinRequired`**            | <code>boolean</code> |
| **`isManagedBrowserRequired`** | <code>boolean</code> |
| **`isScreenCaptureAllowed`**   | <code>boolean</code> |
| **`isContactSyncAllowed`**     | <code>boolean</code> |
| **`isAppSharingAllowed`**      | <code>boolean</code> |
| **`isFileEncryptionRequired`** | <code>boolean</code> |
| **`notificationPolicy`**       | <code>string</code>  |


#### IntuneMAMGroupName

| Prop            | Type                |
| --------------- | ------------------- |
| **`accountId`** | <code>string</code> |
| **`groupName`** | <code>string</code> |


#### IntuneMAMVersionInfo

| Prop                   | Type                            |
| ---------------------- | ------------------------------- |
| **`platform`**         | <code>'ios' \| 'android'</code> |
| **`intuneSdkVersion`** | <code>string</code>             |
| **`msalVersion`**      | <code>string</code>             |


#### PluginListenerHandle

| Prop         | Type                                      |
| ------------ | ----------------------------------------- |
| **`remove`** | <code>() =&gt; Promise&lt;void&gt;</code> |


#### IntuneMAMChangeEvent

| Prop            | Type                |
| --------------- | ------------------- |
| **`accountId`** | <code>string</code> |


### Type Aliases


#### Record

Construct a type with a set of properties K of type T

<code>{
 [P in K]: T;
 }</code>

</docgen-api>
