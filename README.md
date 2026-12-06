# GitBird

A native macOS menu bar app for keeping GitHub and GitLab notifications close at hand. GitBird runs quietly in the menu bar, refreshes in the background, and lets you open, read, or complete notification items without leaving your workflow.

<p align="center">
  <img src="./assets/screenshot.png" alt="GitBird notification popover">
</p>

## Features

- GitHub Notifications API support.
- GitLab Todo API support for GitLab.com and self-managed GitLab hosts.
- Provider-aware HTTPS authentication with personal access tokens.
- Browser shortcuts for provider notification pages and token settings.
- Background polling with manual refresh and pagination.
- Hide read notifications by default, using server-side provider state.
- Mark individual items or the entire list as read/done on the provider.
- Native macOS menu bar experience with Liquid Glass styling on supported systems.
- Local search by title, repository, or notification reason (⌘F), plus mention, review-request, and repository filters.
- Refresh (⌘R), Settings (⌘,), and explicit bulk-action scope confirmation.
- Optional launch at login under General settings.
- Optional App Store support tip and development/feedback links.
- Swift 6 and complete strict-concurrency checking.

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) for the release history. The current release is [GitBird 2.1.10](https://github.com/h3pdesign/GitBird/releases/tag/v2.1.10).

## Requirements

- macOS 14.6 or later.
- A GitHub or GitLab account with an access token.
- Network access to the selected provider.

## Install

Download [GitBird 2.1.10](https://github.com/h3pdesign/GitBird/releases/download/v2.1.10/GitBird-2.1.10.zip), unzip it, move GitBird to `/Applications`, and launch it. GitBird is a menu bar app, so its main window appears from the menu bar icon. The universal download supports Apple Silicon and Intel, is Developer ID signed, notarized, and stapled, and requires macOS 14.6+. Check the archive against [SHA256SUMS.txt](https://github.com/h3pdesign/GitBird/releases/download/v2.1.10/SHA256SUMS.txt).

## Configure GitHub

1. Open GitBird Settings.
2. Select **Account** and choose **GitHub**.
3. Create a GitHub personal access token from the linked token settings page.
4. Paste the token into GitBird and choose **Verify and save token**.
5. Adjust the refresh interval, page size, and read-notification visibility under **General**.

GitHub actions are sent back to GitHub over HTTPS, including marking a thread read, completing a thread, and marking all notifications read.

## Configure GitLab

1. Open Settings → **Account** and choose **GitLab**.
2. Enter the GitLab HTTPS origin, for example `https://gitlab.com` or your self-managed host, and choose **Use host**. Tokens are stored separately per host; verify the selected host’s token before it is used.
3. Create a GitLab personal access token from the linked token settings page.
4. Paste the token into GitBird and choose **Verify and save token**.

GitLab notifications are represented by the GitLab Todo API. Pending Todos are shown when read items are hidden; disabling that setting also requests completed Todos. On GitLab, marking an item read completes the Todo because GitLab does not expose a separate read state for Todos.

## Read and done behavior

The provider is the source of truth. GitBird does not maintain a separate local read database. When **Hide read notifications** is enabled, GitBird requests only items the provider still considers unread or pending. When it is disabled, read/completed items that still exist on the provider are eligible to appear.

Use **Mark as read** to mark an item read. Use Delete or the done action to complete it. The refresh button reloads the current provider state. Bulk actions require confirmation: GitHub read applies to account notifications up to the last refresh time, GitHub done completes the loaded items (including search-hidden items), and GitLab completion covers every pending Todo, including unloaded items.

GitBird 2.1.7 keeps bulk confirmation inside the notification popup. Choose **Confirm** (GitHub) or **Complete all Todos** (GitLab), or press Return, to run the action. Choose **Cancel** or press Escape to return without changes. Failed requests retain the items and show provider guidance; successful requests update the list and clear earlier action errors.

GitBird 2.1.8 keeps previously loaded items visible below an error notice and exposes read/completion actions without hovering. GitLab has one Todo completion control; notifications without a browser detail URL can still be read or completed. The first fetch shows a checking state, and refresh waits for active notification actions to finish.

GitHub offers All loaded, Mentions, and Review requested filters. Both providers support a repository filter. These combine with text search, stay local, and show the matching count within the loaded scope. Filters reset when changing accounts; bulk actions retain their explicitly confirmed scope, including search/filter-hidden items.

Each active row shows progress and disables its mutation controls while keeping browser opening available. Freshness stays visible separately from success feedback, which clears after five seconds. About → **Check for updates** opens the latest GitHub release in your browser; downloads remain manual.

Search filters only loaded notifications; **Load more** remains available. The menu bar count is the loaded unread count, with `+` when more pages exist. It is not a provider-wide total. Successful polling respects the selected interval; failures back off and provider retry/polling headers set a minimum wait.

GitBird 2.1.10 enlarges the bird and branch artwork by 15% and uses full-canvas rendered app icons at every macOS resolution so the artwork is larger in Finder, the Dock, and store imagery. The editable Icon Composer source remains in `GitBird/AppIcon.icon`; it is excluded from target resources to prevent Xcode from regenerating inset compatibility icons. App Store Connect thumbnail appearance still requires verification after uploading an App Store build.

## Build from source

You need Xcode with the macOS SDK installed. From the repository root:

```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer \
xcodebuild -project GitBird.xcodeproj \
  -scheme GitBird \
  -configuration Debug \
  -derivedDataPath /tmp/GitBird-derived \
  CODE_SIGNING_ALLOWED=NO build
```

The project uses Swift 6 and enables complete strict-concurrency checking in Debug and Release configurations.

## Support GitBird

Open Settings → **Support** for Patreon, repository, and feedback links. Optional App Store tip support is implemented, but requires App Store distribution and a configured, approved consumable before it becomes available. The GitHub release does not include a live App Store purchase product. All app features remain available without a purchase. The App Store tip is consumable and repeatable; it has no subscription, automatic renewal, or restorable feature entitlement. Pricing comes from StoreKit for the current storefront.

### App Store distribution

The App Store build is free and does not include purchases or external support-payment links. Its update link opens the Mac App Store. Build it with `SWIFT_ACTIVE_COMPILATION_CONDITIONS='$(inherited) APP_STORE_BUILD'` and `MACOSX_DEPLOYMENT_TARGET=14.6`, then export the archive with Xcode's `app-store-connect` method. Keep the compilation condition on the archive command; the standard GitHub build retains its existing support and manual-update controls.

Version 2.1.11/build 195 adds a local sample-notification window accessible from the initial notification popup or Settings → About → **Try sample notifications**. It supports search, read, completion, and reset without accessing credentials or sending provider actions. The [privacy policy](./PRIVACY.md) describes direct provider requests, local preferences, Keychain credentials, and diagnostics.

The following optional-tip setup applies to distributions with support purchases enabled; it is not required for the App Store build above.

### App Store setup

The implementation uses product ID `com.h3p.GitBird.support.tip`. This is a proposed new GitBird product ID, not a verified App Store Connect listing. Before enabling tips in an App Store release:

1. Create a **Consumable** named **Optional Support Tip** for the `com.h3p.GitBird` app in App Store Connect, using exactly that product ID (or update the manager and local configuration to match an existing product).
2. Set the intended price and storefront availability. The local configuration uses 4.99 for testing; it does not set the production price.
3. Add localized display names/descriptions and an App Review screenshot of Settings → Support. Complete the required commercial agreements and tax/banking setup if needed.
4. Test pricing and purchases in a signed sandbox/TestFlight build. Submit the first consumable with a new app version, as described in [Apple’s submission guide](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-in-app-purchase).

The shared GitBird scheme uses `GitBird/SupportOptional.storekit` only for local Xcode launch and test actions. Disable **Run → Options → StoreKit Configuration** when checking App Store sandbox pricing. The file is not included in the shipping app’s resources and does not create a product in App Store Connect.

Run the focused tests with your installed Xcode selected and a signed macOS host. Tests use the scheme’s local StoreKit configuration:

```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer \
xcodebuild -project GitBird.xcodeproj -scheme GitBird \
  -destination 'platform=macOS' -derivedDataPath /tmp/GitBird-tests \
  PRODUCT_BUNDLE_IDENTIFIER=com.h3p.GitBird.Validation \
  CODE_SIGN_IDENTITY=- CODE_SIGN_STYLE=Manual DEVELOPMENT_TEAM= \
  ENABLE_HARDENED_RUNTIME=NO ENABLE_APP_SANDBOX=NO test
```

The command above isolates test credentials and uses test-only signing/runtime overrides for local StoreKit. Shipping settings retain App Sandbox and hardened runtime. [CI](https://github.com/h3pdesign/GitBird/actions/workflows/ci.yml) builds Release and runs the full test suite on pull requests and main-branch pushes. The [2.1.9 CI run](https://github.com/h3pdesign/GitBird/actions/runs/38759085852) passed the optimized Release build and all 45 tests, including provider/reliability regressions, native production control components, popup confirmation, and local StoreKit purchases. The [2.1.9 release workflow](https://github.com/h3pdesign/GitBird/actions/runs/38760183869) signed, notarized, stapled, and published version 2.1.9/build 193. The public universal ZIP passed checksum, strict signature, stapling, and Gatekeeper verification after download. Actual MenuBarExtra rendering and full scroll-list keyboard/VoiceOver traversal remain runtime acceptance checks; signed App Store purchase validation is also required before enabling live tips.

See [REVIEW.md](./REVIEW.md) for findings, fixes, evidence, and remaining release checks.

## Privacy and credentials

GitBird sends access-token-authenticated HTTPS requests only to the provider selected in Settings. GitHub tokens are used for approved GitHub API URLs; GitLab tokens are used only with the configured HTTPS GitLab host. Tokens are loaded asynchronously from the macOS Keychain. Token edits are drafts until **Verify and save token** succeeds. Legacy UserDefaults tokens are removed only after secure storage succeeds, and their original account is pinned across retries and restarts. Authenticated redirects must retain the same HTTPS origin, including port. Keychain failures are shown with a retry action; **Remove saved token** is an explicit confirmed action. Use a dedicated token with the minimum permissions required by your provider.

## Lineage

GitBird is a standalone continuation of [GitStatus](https://github.com/0x2E/GitStatus). It has its own repository, bundle identity, release process, and feature set while preserving the original project menu bar notification concept.

## Credits

- App icon artwork: [IconPark](https://github.com/bytedance/IconPark)
- Menu bar icon inspiration: [Lucide](https://lucide.dev/icons/git-branch)

## License

See [LICENSE](./LICENSE).
