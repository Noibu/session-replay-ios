# Noibu iOS SDK Guide

## Table of Contents

- [1. Requirements](#1-requirements)
- [2. Installation](#2-installation)
- [3. Configuration](#3-configuration)
- [4. Initialization](#4-initialization)
- [5. Pages (trackNavigation)](#5-pages-tracknavigation)
- [6. Error Reporting](#6-error-reporting)
- [7. Network Monitoring](#7-network-monitoring)
- [8. WebView Support](#8-webview-support)
- [9. View Tagging](#9-view-tagging)
- [10. Custom Attributes](#10-custom-attributes)
- [10b. Tracking Events](#10b-tracking-events)
- [11. Privacy & Security](#11-privacy--security)
- [12. Lifecycle Management](#12-lifecycle-management)
- [13. Background Sync](#13-background-sync)

---

## 1. Requirements

- **Minimum iOS**: 14.0
- **Swift**: 5.9+
- **Xcode**: 26.0+
- **Dependency manager**: Swift Package Manager

---

## 2. Installation

The current release is **2.2.0**. The SDK is distributed as prebuilt binary XCFrameworks (`NoibuSessionReplay` and its `coreKit` runtime). It declares one dependency, [Kronos](https://github.com/lyft/Kronos) (NTP clock sync), which Swift Package Manager resolves for you — nothing to add by hand.

### Swift Package Manager (Xcode UI)

1. In Xcode, go to **File → Add Package Dependencies…**
2. Enter the package URL: `https://github.com/Noibu/session-replay-ios.git`
3. Choose **Up to Next Major Version** from `2.2.0` (or **Exact Version** `2.2.0` to pin).
4. Add the package to your app target.

### Swift Package Manager (`Package.swift`)

```swift
dependencies: [
    .package(
        url: "https://github.com/Noibu/session-replay-ios.git",
        from: "2.2.0"
    )
]
```

Then reference the product in your target:

```swift
.target(
    name: "MyApp",
    dependencies: [
        .product(name: "NoibuSessionReplay", package: "session-replay-ios")
    ]
)
```

### CocoaPods

The SDK is no longer published to CocoaPods: CocoaPods trunk is read-only and accepts no new
versions. Versions up to `2.0.1` remain installable from CocoaPods, but `2.1.0` and later are
available through Swift Package Manager only. To move an existing app over, remove
`pod 'NoibuSessionReplay'` from your `Podfile`, run `pod install`, then add the package with either
of the Swift Package Manager options above.

---

## 3. Configuration

### NoibuConfig

The SDK is configured via `NoibuConfig`. Parameters:

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `domain` | `String` | **Yes** | - | Your Noibu domain endpoint (provided by Noibu) |
| `privacyMode` | `NoibuPrivacyMode` | No | `.maskSensitive` | How much displayed text reaches the replay. See [Privacy](#privacy). |
| `logLevel` | `NoibuLogLevel?` | No | `nil` | Diagnostic log verbosity. Leave unset for the default (silent in release builds). See [Diagnostic Logging](#diagnostic-logging). |
| `trackTouches` | `Bool` | No | `true` | Capture taps and scrolls (with DXA selectors) |
| `trackKeyboard` | `Bool` | No | `true` | Capture keyboard-focus events (which field was typed in — never the text) |
| `trackNetwork` | `Bool` | No | `true` | Capture HTTP requests/responses |
| `trackWebViews` | `Bool` | No | `true` | Allow webview hybrid capture — off makes `NoibuWebViewTracking.enable` a no-op |
| `trackErrors` | `Bool` | No | `true` | Report uncaught `NSException`s as errors (chains to the existing handler). See [Error Reporting](#6-error-reporting). |
| `readsRecordedSwiftUIText` | `Bool` | No | `true` | Read SwiftUI text the system records instead of laying out (text on a material, text used as a mask) through a private SwiftUI rendering call, on the main thread, only for drawings under the effects that record text; under `maskAll` or a `.mask` mark also for any other drawing (a `Canvas`, a chart, a multicolour symbol), drawn only once read as holding no text. `false` skips the call: that text is captured as pixels, which only `maskAll` or a `.mask` mark masks (they leave them out). A capture reads while the next read is expected to fit in 8 ms of the main thread (one expected to cost more runs alone, at most once every max(1 s, 20× its cost)) and parses them off it; text not read yet (past that budget, or on an iOS version the read wasn't tested on: only 17–27 are) is left out of the replay until read, and captured as pixels only under `allowAll`. |

The field list mirrors Android's `SessionReplayConfig`, so the React Native and Flutter shims map one
config surface onto both platforms. `readsRecordedSwiftUIText` is the exception: it is iOS-only and not
exposed by the shims, which keep the default.

### Privacy

The mode controls how much **displayed** text (labels, button titles, field placeholders) reaches the
replay. What the user **types** is never captured in any mode — a field surfaces its placeholder, or `***`.

| Mode | Description |
|------|-------------|
| `.allowAll` | Displayed text is captured verbatim — nothing is redacted |
| `.maskSensitive` | Default. Displayed text is captured, with card / SSN / email / phone spans redacted in place — including PII rendered as a plain label, which input masking never sees |
| `.maskAll` | Every displayed text (labels, button titles, field placeholders, accessibility labels) becomes `xxxx`, keeping only its word/length shape |

The mode applies to the UIKit walker (which also covers React Native's text views) and to SwiftUI text
read structurally from the render tree. It is shared with the Android and Flutter SDKs
(`com.noibu.mobile.core.privacy.TextMasking` in the KMP core owns the policy).

A UIKit or React Native view's `accessibilityLabel` counts as displayed text: a view with no text of its
own reports it as the tap's label and selector (`.nb-txt-…`), so it is masked like text by the mode and
by an enclosing `.mask`. Under `.maskAll` such selectors keep only the label's shape
(`.nb-txt-xxx_xx_xxxx`). `accessibilityIdentifier` is a developer identifier and is never masked.

The mode covers displayed text and webview content (see [What each privacy mode masks in a
webview](#what-each-privacy-mode-masks-in-a-webview)). It does not cover developer identifiers
(`accessibilityIdentifier`), images, the page names and attributes you report, HTTP request URLs, or
error messages and stack traces.

> **SwiftUI caveat:** text SwiftUI records instead of laying out (on a material, or used as a mask) is
> read as text while `readsRecordedSwiftUIText` is on and the iOS version is one the read was tested on
> (17–27). Until it is read (the capture's 8 ms read budget is spent) it is left out of the replay, and
> captured as pixels only under `.allowAll`. On any other iOS version it is not read, and is withheld
> under the masking modes like any unread text (not verified on iOS 14–16). With the option
> off it is captured as pixels, which no mode redacts: `.maskAll` (or a `.mask` mark) leaves those pixels
> out instead. A flattened SwiftUI drawing (`.drawingGroup()`, a symbol under a `symbolEffect`) that may
> hold text is left out: under `.maskAll` any drawing in it may, under `.maskSensitive` only text and
> recorded text may (so a `Canvas`, chart or `textRenderer` in one can still be captured as pixels there).
> Under `.maskAll` and `.maskSensitive` every rotated, skewed or 3D-transformed drawing is left out,
> symbols included (its text is replayed unrotated). Any other drawing (a
> `Canvas`, a Swift Charts chart, a `textRenderer`, a multicolour symbol) is read under `.maskAll` (or a
> `.mask` mark) and drawn only once read as holding no text: a canvas or chart that draws text, axis
> labels included, is left out whole, as an empty box, and so is an animated `Canvas` (in a
> `TimelineView`). `.maskSensitive` does not read such drawings and captures them as pixels, text
> included; with the option off, or on an iOS version the read wasn't tested on, `.maskAll` leaves them
> all out, symbols included. Prefer `.maskAll` together with a screen-level review for SwiftUI apps
> handling regulated data.

The mode you initialized with can be read back from `Noibu.shared.privacyMode`.

### Per-view privacy (UIKit)

The global mode sets the floor for the whole app. To tighten one region without masking everything,
set `noibuPrivacy` on a `UIView`; the level applies to that view and its whole subtree, and a nested
mark wins over an outer one. A mark can only make a region stricter than the global mode, never looser.

| Level | Effect on the subtree |
|-------|-----------------------|
| `.mask` | Every readable text is masked, keeping its shape — layout replays, words do not |
| `.maskInputs` | Typed values are masked; surrounding labels stay readable |
| `.hidden` | Dropped from the replay entirely — no node, no tap target, nothing |

```swift
cardNumberField.noibuPrivacy = .mask       // this field's content never leaves the device
paymentForm.noibuPrivacy = .maskInputs     // the form's labels stay readable, the values do not
secretBanner.noibuPrivacy = .hidden        // not captured at all
```

SwiftUI has no modifier for it, but a mark on a `UIHostingController`'s view, or on a UIKit view around
it, applies to the SwiftUI content inside: `.mask` masks its text and the names its taps take, as
`.maskAll` does, and `.hidden` drops it (`.maskInputs` leaves it under the global mode). Otherwise a
SwiftUI screen follows the global `privacyMode` (see the caveat above); a `UIViewRepresentable`'s backing
`UIView` can be marked like any other view.

### Diagnostic Logging

The SDK can print diagnostic logs (via `NSLog`, prefixed `NB>`, visible in the Xcode console and Console.app) to help debug an integration. Control verbosity with `logLevel`:

| Level | What it logs |
|-------|--------------|
| `.none` | Nothing |
| `.error` | Failures (send / connect / persist) |
| `.warning` | Recoverable issues (discarded data, missing assets) plus errors |
| `.info` | **Recommended for debugging** — lifecycle milestones (init, page recording, data sends, background sync) plus warnings and errors |
| `.debug` / `.verbose` | Internal Noibu diagnostics; high volume, intended for Noibu support |

```swift
let config = NoibuConfig(
    domain: "your-domain.noibu.com",
    logLevel: .info
)
```

Logging is **off by default** — leave `logLevel` unset and the SDK logs nothing. Set a level to opt in.

---

## 4. Initialization

### SwiftUI

Initialize inside the `init()` of your `@main App`:

```swift
import SwiftUI
import NoibuSessionReplay

@main
struct MyApp: App {

    init() {
        let config = NoibuConfig(
            domain: "[your domain]",
            privacyMode: .maskSensitive
        )
        Noibu.shared.initialize(configuration: config)
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

### UIKit

Initialize in `AppDelegate`'s `application(_:didFinishLaunchingWithOptions:)`, before the window and root view controller are set up:

```swift
import UIKit
import NoibuSessionReplay

@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {
        let config = NoibuConfig(
            domain: "[your domain]",
            privacyMode: .maskSensitive
        )
        Noibu.shared.initialize(configuration: config)
        return true
    }
}
```

> **UIKit note**: Do not initialize in `SceneDelegate.scene(_:willConnectTo:)` — that method is called after `didFinishLaunchingWithOptions` and may miss early network requests.

### Checking Initialization Status

```swift
if Noibu.shared.isInitialized {
    print("Noibu SDK is running")
}
```

---

<a id="5-page-navigation"></a>

## 5. Pages (trackNavigation)

> **How pages work in 2.0**
> - Pages are reported explicitly. The SDK no longer detects screens: no view controller or SwiftUI
>   view opens a page on its own.
> - Call `trackNavigation(screenName:attributes:title:)` for every page, including tabs, relevant
>   modals and WebView steps (see [Web steps as pages](#web-steps-as-pages)).
> - Track page groups, not individual views: `screenName` is the page group (`Product Detail`,
>   `Checkout`), and attributes carry the variations (`productId`, `step`).
> - Report every page entry, including Back.
> - Repeating the same name and attributes continues the current visit; changing the attributes starts
>   a new one.

### Page groups

**A screen name is a page group, not a view.** A *page* is everything the user experiences as one
place in your app — not a single view or view controller. Page analysis, heatmaps and Journeys
aggregate by screen name, so every view of that place reports the same one:

- every product detail, its gallery, size picker and reviews sheet → `Product Detail`
- every category or listing → `Product List`
- the address, payment and review steps of checkout → `Checkout`

| Think of it as… | Not as… |
|---|---|
| `Product Detail` (all product details) | `ProductDetailViewController`, `ProductDetailView` |
| `Product List` (any listing) | `WomenTopsCategoryView` |
| `Checkout` (all steps) | `CheckoutAddressView`, `CheckoutPaymentView` |

### Reporting a page

Call `Noibu.shared.trackNavigation(screenName:attributes:title:)` when the user enters a page — in
SwiftUI from the destination's `.onAppear`, in UIKit from `viewDidAppear`:

```swift
Noibu.shared.trackNavigation(screenName: "Product Detail", attributes: [
    "pageType": NoibuPageType.product, "category": "Clothing", "productId": "123",
], title: "Sport Backpack")
```

- **`screenName`** — the page group the user is in (`Product Detail`, `Cart`, `Checkout`), shared by
  every view of that place. Trimmed, and the page group is cut at 100 characters; a blank name reports
  nothing.
- **`attributes`** — what varies inside the page (`category`, `productId`, `step`…). The first 20 keys
  of 1–50 characters; values are strings (cut at 200 characters), booleans, finite numbers or `NSNull()`.
  Anything else is dropped, never thrown.
- **`title`** (optional) — the page's human-readable title, what Noibu shows for it (the product's
  name on a product page, say). Without one, the screen name is the title. Trimmed and cut at 1024
  characters. The title does not identify the visit: a later call with the same name and attributes
  continues the visit and keeps its first title, so pass the title on the call that opens the page.
- **`pageType`** (optional attribute) — places the page in a standard ecommerce category:
  `NoibuPageType.home`, `.collection`, `.search`, `.product`, `.cart`, `.checkout`, `.login` (matched
  ignoring case). Journeys groups and colours the page under that category; without it, the page is
  grouped by its screen name. Only the exact key `pageType` is read: `pagetype` or `page_type` is an
  ordinary attribute.

**Repeated calls are safe.** Lifecycle callbacks such as `viewDidAppear` or `.onAppear` can fire again
while the user stays on the same page (a dismissed sheet or alert). Reporting the page that is already
current, with unchanged attributes, continues the existing visit; only a different name or different
attributes starts a new one.

**When to call `trackNavigation(screenName:attributes:title:)`:**
- The user enters a different page (not when moving between views of the same page), including when
  Back returns to one
- Tab switches that represent distinct pages
- Modal or sheet presentations that are a page of their own
- Web steps inside a WebView (see [Web steps as pages](#web-steps-as-pages))
- Deep link handling

When a call starts a new visit, it appears in the session timeline and the events that follow (taps,
errors, network requests, tracked events) are associated with it.

### SwiftUI integration

Report each screen from the `.onAppear` of the destination's root view (subviews of the same page don't
need their own). Tab switches have no `onAppear` of their own to rely on; report them on the selection
change:

```swift
.onChange(of: selectedTab) { _, newTab in
    Noibu.shared.trackNavigation(screenName: newTab.screenName)   // "Home", "Product List", "Cart"…
}
```

### UIKit integration

Call `trackNavigation` in `viewDidAppear` of each view controller of the page:

```swift
override func viewDidAppear(_ animated: Bool) {
    super.viewDidAppear(animated)
    Noibu.shared.trackNavigation(screenName: "Cart", attributes: ["pageType": NoibuPageType.cart])
}
```

For a custom tab bar, call it in the tab bar delegate whenever the active tab changes:

```swift
func tabBar(_ tabBar: CustomTabBarView, didSelect tab: AppTab) {
    Noibu.shared.trackNavigation(screenName: tab.screenName)
    showTab(tab)
}
```

### Naming your pages

| Screen | `screenName` | `pageType` | Example attributes |
|---|---|---|---|
| Home | `Home` | `Home` | — |
| Category listing | `Product List` | `Collection` | `category`, `subcategory` |
| Search results | `Search` | `Search` | `query` |
| Product detail | `Product Detail` | `Product` | `category`, `productType`, `productId` |
| Cart | `Cart` | `Cart` | — |
| Checkout | `Checkout` | `Checkout` | `step` |
| Order confirmation | `Order Confirmed` | — | `orderId` |
| Sign in | `Login` | `Login` | — |

- **Template, not content:** every product detail is `Product Detail`; ids and user data never go in
  the name.
- **Hierarchy and ids go in attributes** (`Product Detail` + `category`, not
  `Product Detail - Clothing - Tops`).
- **Attributes identify the visit:** the same name with different attributes starts a new visit.
  `NSNull()` is a value: `"size": NSNull()` and no `size` key are different visits.
  Every view of a page reports the same attributes; transient state (selected size, scroll position)
  stays out.
- **Small and stable:** well under 100 names, unchanged between releases. Reserved names (`None`,
  `Page Check`, `External traffic`, `Exit`, `Other pages`, `No Page Group`, `All`) are sent without a group.

### What happens without a call

The SDK opens a page on its own when there is no call to take it:

- **On a fresh start** (no previous screen), events, errors and replay land on an unnamed `view/<uuid>`
  page with no group until the first call. If the app reports its first screen within 2 seconds, or
  before any replay frame is captured, that screen takes the page over; otherwise the placeholder is
  sent as a visit of its own.
- **On a return from background, a relaunch or a new session**, the next page copies the previous
  screen's name, group, attributes and title.
- **An app that never calls `trackNavigation`** still records sessions, made of `view/<uuid>` pages.

### Migrating from 1.x

| 1.x | 2.0 |
|---|---|
| `Noibu.shared.didNavigate(pageName:)` / `didNavigate()` | `trackNavigation(screenName:attributes:)` |
| SwiftUI `.trackView(name:)` | `.onAppear { Noibu.shared.trackNavigation(screenName:attributes:) }` |
| `autoTrackNavigation: true` (a page per view controller) | Removed — call `trackNavigation` from each `viewDidAppear` |
| SwiftUI `.trackTapAction(name:)`; UIKit `trackTapAction(name:)` / `noibuTrackTapAction(name:)` | Removed — delete the calls; taps are captured natively |

Apps that relied on automatic tracking must now call `trackNavigation` on every page.

---

### Bottom tab bars in page analysis

Page analysis pins the screen's bottom bar to the bottom of the snapshot while the rest of the page
expands. A `UITabBar` (a SwiftUI `TabView` hosts one) needs nothing. A hand-rolled bar declares itself
with the platform's own trait: in UIKit `accessibilityTraits.insert(.tabBar)` on the bar view; in
SwiftUI `.accessibilityElement(children: .contain).accessibilityAddTraits(.isTabBar)` on its container
(`.contain`, so each tab keeps its own label). SwiftUI only exposes that trait while an accessibility
client is running, so the SDK also recognises a SwiftUI bar by its shape: a row of three or more tabs
along the bottom of the screen.

## 6. Error Reporting

Report errors to correlate them with the current session and page visit.

### Custom Error Message

```swift
Noibu.shared.addError(message: "Payment processing failed")

Noibu.shared.addError(
    message: "Network timeout",
    stack: Thread.callStackSymbols.joined(separator: "\n")
)
```

When `stack` is omitted, the current call stack is captured. An empty `message` is ignored.

### Swift `Error`

```swift
do {
    try riskyOperation()
} catch {
    Noibu.shared.addError(error)
}
```

### `NSError`

```swift
let error = NSError(
    domain: "com.myapp.payment",
    code: 1001,
    userInfo: [NSLocalizedDescriptionKey: "Payment gateway timeout"]
)
Noibu.shared.addError(error)
```

### API Reference

| Method | Description |
|--------|-------------|
| `addError(message:stack:attributes:)` | Report a custom error message with optional stack trace |
| `addError(_:attributes:)` (Swift `Error`) | Report a caught Swift error (`localizedDescription` + current call stack) |
| `addError(_:attributes:)` (`NSError`) | Report an `NSError` (`localizedDescription` + current call stack) |

The `attributes` parameter is accepted for source compatibility but is reserved: its contents are not
sent. To attach context to a session, use [Custom Attributes](#10-custom-attributes).

> **Note**: Up to 500 errors are reported per page visit; the count resets on the next page visit. If errors arrive faster than they can be written, those waiting share an 8 MB budget across pages: stacks are cut to their first 2 KB, then the oldest waiting error of the page with the most is dropped.

### Uncaught Exceptions

With `trackErrors` on (the default), the SDK installs an uncaught-exception handler at `initialize`.
It reports `NSException`-based crashes (reason and call stack) and always chains to the handler that
was installed before it, so another crash reporter keeps working. Low-level signals (`SIGSEGV`,
`SIGABRT`, Swift runtime traps) are not captured.

---

## 7. Network Monitoring

The SDK captures HTTP requests and responses automatically — calling `Noibu.shared.initialize(configuration:)` registers the necessary `URLProtocol` (the same thing `NoibuHTTPInterceptor.shared.install()` does), which covers `URLSession.shared`. Sessions you build yourself need one extra line (below).

### What Is Captured

| Data | Details |
|------|---------|
| Request | HTTP method, URL, headers (sensitive ones redacted — see [Privacy & Security](#11-privacy--security)), body |
| Response | Status code, duration, headers (redacted likewise), body |
| Bodies | Captured for JSON, `text/*`, form-urlencoded and XML content types, up to 64 KB (a larger body is recorded as `[Body too large]`). Values under sensitive JSON keys (`password`, `cardNumber`, …) and card / email / SSN / phone patterns are scrubbed before the body leaves the device. |
| Errors | Transport failures, HTTP error statuses, and GraphQL errors — a `200 OK` whose JSON body carries an `errors` array is reported as an error too |

### Custom `URLSession` Instances

Requests made through `URLSession.shared` are observed automatically. A `URLSession` created from its own configuration consults only that configuration's `protocolClasses`, so instrument it explicitly:

```swift
import NoibuSessionReplay

let config = URLSessionConfiguration.default
NoibuHTTPInterceptor.shared.installNetworkInstrumentation(on: config)
let session = URLSession(configuration: config)
```

Order doesn't matter — a session built before `Noibu.shared.initialize(configuration:)` is still
captured once init lands, and nothing is captured when `trackNetwork` is off.

### `URLSessionTaskMetrics` of captured requests

The SDK re-sends a captured request on its own connection and hands the result back to your task, so
the response, status code and body are unchanged. The `URLSessionTaskMetrics` your app (or an APM SDK)
receives for that task keep only the overall `taskInterval`, `redirectCount` and one transaction per
hop with its `request` and `fetchStartDate`. Everything else in each transaction is empty:
`networkProtocolName`, `response`, remote and local address and port, the DNS, connect, request and
response dates, the byte counts, and `resourceFetchType` (`.unknown`). Apple offers no way for a
`URLProtocol` to pass them on. To keep full metrics for a session, don't call `installNetworkInstrumentation(on:)` on
it; `trackNetwork: false` turns network capture off entirely.

---

## 8. WebView Support

The SDK captures session replay data from `WKWebView` instances, rendering web content as part of the same mobile session recording. No setup is required on the web page itself.

The webview opens no page: what it captures lands on the current page, including after a navigation
inside the webview (see [Web steps as pages](#web-steps-as-pages)).

### Setup

Call `NoibuWebViewTracking.enable(_:)` **after** creating the `WKWebView` and **before** loading any URL.
A page already shown when `enable` runs is recorded from that moment or, if it is still loading,
once it finishes loading; a page with nothing painted yet, when its first content appears. Whatever
happened on it before is missing from the replay. A webview whose configuration the host emptied of
scripts (React Native's `enableApplePay`) is left alone and records nothing.

### SwiftUI

Wrap the `WKWebView` in a `UIViewRepresentable`. Call `enable` inside `makeUIView`, before returning the view — never in `updateUIView`, which is called on every re-render:

```swift
import SwiftUI
import WebKit
import NoibuSessionReplay

struct NoibuWebView: UIViewRepresentable {
    let url: URL

    func makeUIView(context: Context) -> WKWebView {
        let webView = WKWebView()
        NoibuWebViewTracking.enable(webView)
        return webView
    }

    func updateUIView(_ webView: WKWebView, context: Context) {
        webView.load(URLRequest(url: url))
    }
}
```

### UIKit

Create the `WKWebView`, call `enable`, then load the URL. Enabling after the load still records the page, but only from that moment (or, if it is still loading, once it finishes loading):

```swift
import WebKit
import NoibuSessionReplay

class WebViewController: UIViewController, WKNavigationDelegate {

    private var webView: WKWebView!

    override func viewDidLoad() {
        super.viewDidLoad()

        webView = WKWebView()
        webView.navigationDelegate = self
        webView.translatesAutoresizingMaskIntoConstraints = false

        // Enable tracking BEFORE loading any URL
        NoibuWebViewTracking.enable(webView)

        view.addSubview(webView)
        NSLayoutConstraint.activate([
            webView.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor),
            webView.bottomAnchor.constraint(equalTo: view.bottomAnchor),
            webView.leadingAnchor.constraint(equalTo: view.leadingAnchor),
            webView.trailingAnchor.constraint(equalTo: view.trailingAnchor),
        ])

        // Load AFTER enable
        if let url = URL(string: "https://example.com") {
            webView.load(URLRequest(url: url))
        }
    }
}
```

### Disabling

```swift
NoibuWebViewTracking.disable(webView)
```

Removing the SDK's user scripts from the webview's content controller does not stop recording: the SDK
puts them back. To stop recording a page, call `disable`.

### WebViews that are not tracked

A `WKWebView` that was never passed to `enable`, or any webview while `trackWebViews` is `false`,
replays as a grey box labelled "Web content not captured", the size and position of the webview.
Nothing from its page is recorded.

### Web steps as pages

To see each step of a web flow as its own page, report every step with `trackNavigation` under the
hosting screen's name, with the step's path as an attribute: the hosting screen reports the document
the WebView loads first, and `onRouteChange` reports each later one.

```swift
// path?query of the document the WebView loads first
private var webPath = "/checkout"

override func viewDidAppear(_ animated: Bool) {
    super.viewDidAppear(animated)
    Noibu.shared.trackNavigation(screenName: "Checkout", attributes: ["path": webPath])
}

// in viewDidLoad, after creating the WKWebView and before loading the URL
NoibuWebViewTracking.enable(webView, onRouteChange: { [weak self] path in
    self?.webPath = path
    Noibu.shared.trackNavigation(screenName: "Checkout", attributes: ["path": path])
})
```

The hosting screen's first `path` is the key `onRouteChange` would use for that URL: its path and
query, with the fragment dropped and an empty path as `/` (`https://shop.example.com/checkout?step=1#top`
→ `/checkout?step=1`). For an inline document (`loadHTMLString(_:baseURL:)`),
use its base URL (`https://example.com/` → `/`).

The SDK calls `onRouteChange` on the main thread with the new route's `path?query` (the fragment is
ignored) each time the page moves to a different one, through the browser history or a new document. It
skips the document the WebView loads first, which the hosting screen reports, and opens no page itself.
The closure is kept while the webview is tracked (until `disable(_:)`), so capture `self` weakly
(`[weak self]`).

`onRouteChange` gets the route as the page has it, query values included, so the app can use it.
What Noibu sends is scrubbed instead: unless the mode is `.allowAll`, `trackNavigation` masks query values
that carry credentials or personal data (`token`, `session`, `code`, `email`, `phone`, `name`, `address`,
`zip`, `dob`, `card`, `cvv`, `otp`…), and emails and JWTs, in the screen name, the title and attribute values
that are a path or a URL; under `.maskAll` so do query values that read as words (`?q=red+shoes`).

Returning to the first document later comes through `onRouteChange` with that same `path`.

When the hosting screen reports itself again (`viewDidAppear`, `.onAppear`), it reports the step it is
on — the last `path`, starting from the first document's — so the current visit continues.

### Important Notes

- Call `enable(_:)` **before** loading any URL. A late `enable` records the current page only from that moment on or, if it is still loading, once it finishes loading.
- Initialize the SDK at launch (see [Initialization](#4-initialization)) so it is running by the time a webview is created; with `trackWebViews: false`, `enable` is a no-op.
- **UIKit**: call `enable` in `viewDidLoad` right after creating the `WKWebView`. In `viewWillAppear` or `viewDidAppear` the page may already be loading, and its start is lost.
- Each `WKWebView` instance is tracked independently.
- The page follows the configured `privacyMode` (below). A click on a field reports its label, never its contents.

### What each privacy mode masks in a webview

| Inside the webview | `.allowAll` | `.maskSensitive` (default) | `.maskAll` |
|---|---|---|---|
| Values in fields (typed or set by the page) | masked, except hidden and file fields | masked, hidden and file fields too | masked, hidden and file fields too |
| Page text | verbatim | card / SSN / email / phone spans, and a card security code or expiry after its label (`CVV 123`), masked | every character masked, spacing kept |
| Copy in attributes (`title`, `alt`, `placeholder`, `aria-label`, `value`, `label`, `content`…) | verbatim | PII spans masked | masked |
| Other attributes (`data-*`, custom) | verbatim | PII spans masked (an email glued to `_` or digits, as in `#jane@doe.com_modal`, may not be) | masked, except short single-word values with no dots or spaces (`open`, `primary`) that pages style by, so a bare word such as a username can still show |
| Link targets (`a href`, form `action`) | verbatim | emails, JWTs, and query values named for credentials or personal data (`token`, `key`, `sig`, `session`, `email`, `phone`, `name`, `address`, `zip`, `card`…) replaced; `tel:`/`sms:` keep only the scheme | origin only |
| Resource URLs (`src`, `srcset`, `poster`, stylesheet `href`, `url()` in a `style` attribute) | verbatim | emails, JWTs and those same query values replaced | same as `.maskSensitive`, plus query values that read as words (`?label=Jane+Doe`) except in stylesheet links; other parameters stay, so images still load |
| Click labels | verbatim | PII spans masked | masked |
| Element `id`s and click selectors (`#id`) | verbatim (a selector-invalid id is escaped, or the element's position is used) | ids that contain an email address are masked in the replay (and in attributes that reference them) and never used in click selectors (the element's position is used instead); other ids are kept so page styles still apply | same as `.maskSensitive` |

Kept in every mode, because replay and the page's CSS selectors need their exact values: `class`, `id` (except the personal data above), `style`
(except the URLs above), `name`, `type`, `role`, `pattern`, sizes and state attributes (`width`, `checked`, `disabled`…),
ARIA states (`aria-expanded`…), SVG geometry, paint, font and animation attributes (`d`, `fill`, `font-family`,
`values`…) and the viewport `<meta>`. The page's code writes these, not its users: a page that puts personal data
in one (`id="user-jane@example.com"`) sends it as written. Not masked by any mode: images, and CSS text in
stylesheets and `<style>` elements (including `content:` strings).

---

## 9. View Tagging

View tagging names the screens that appear in the replay timeline.

### SwiftUI

Call `trackNavigation(screenName:attributes:title:)` from `.onAppear` of each screen's root view:

```swift
var body: some View {
    VStack { ... }
        .onAppear {
            Noibu.shared.trackNavigation(screenName: "Product Detail", attributes: ["pageType": NoibuPageType.product, "productId": product.id])
        }
}
```

### UIKit

Call `trackNavigation(screenName:attributes:title:)` in `viewDidAppear` (see [Pages](#5-pages-tracknavigation)):

```swift
override func viewDidAppear(_ animated: Bool) {
    super.viewDidAppear(animated)
    Noibu.shared.trackNavigation(screenName: "Product Detail", attributes: ["pageType": NoibuPageType.product, "productId": product.id])
}
```

### Taps

Taps and scrolls are captured natively for every element when `trackTouches` is on — nothing to tag.

### Naming Best Practices

- Use clear, descriptive names focused on user intent (`"ProductDetails"`, not `"VC2"`).
- Stay consistent across platforms — use the same names in UIKit as you would in SwiftUI.
- Avoid including personal or sensitive data in page names.

---

## 10. Custom Attributes

Add metadata to sessions for filtering and analysis in the Noibu dashboard. Attributes are session-scoped and describe context that changes infrequently (feature flags, A/B variants, environment, build metadata, etc.).

### Adding Attributes

```swift
Noibu.shared.addCustomAttribute(name: "customerId", value: "12345")
Noibu.shared.addCustomAttribute(name: "orderId", value: "ORD-98765")
Noibu.shared.addCustomAttribute(name: "appVersion", value: "2.1.0")
```

### Validation Rules

| Rule | Limit |
|------|-------|
| Maximum attributes per session | 10 |
| Attribute name length | 1–50 characters |
| Attribute value length | 1–50 characters |
| Duplicate names | Not allowed |

The limits are enforced silently: an attribute that breaks a rule is dropped without feedback, so
keep names and values within the table above.

### Return Value

`addCustomAttribute` returns `false` only when the SDK is not initialized yet; a `true` means the
attribute was accepted for validation, not that it passed.

```swift
if !Noibu.shared.addCustomAttribute(name: "customerId", value: customerId) {
    print("Noibu is not initialized — call initialize(configuration:) first")
}
```

---

## 10b. Tracking Events

`track(name:data:)` reports ecommerce and custom events — the counterpart of NoibuJS's
`track(name, payload)`. Events appear on the session's timeline and in Explorations.

```swift
// A standard ecommerce event: the payload follows the shared ecommerce schema.
Noibu.shared.track(name: "product_added_to_cart", data: [
    "cartLine": [
        "quantity": 1,
        "merchandise": ["id": "sku-42", "title": "Running Shoes",
                        "price": ["amount": 89.99, "currencyCode": "USD"]],
    ],
])

// A custom event: any name, any JSON object.
let result = Noibu.shared.track(name: "promo_banner_dismissed", data: ["campaign": "summer"])
if !result.success { print(result.errors) }

// Already-serialized JSON goes through track(name:dataJson:).
Noibu.shared.track(name: "cart_viewed", dataJson: cartJsonString)
```

| Rule | Limit |
|------|-------|
| Event name length | ≤ 500 characters |
| Payload | a JSON object (`JSONSerialization.isValidJSONObject`) or `nil`, ≤ 10,000 characters serialized, ≤ 64 levels of nesting |
| Standard payloads | checked against the ecommerce schema; unknown properties dropped, wrong types rejected |
| Events per page visit | 500 |

Nothing is thrown. `NoibuTrackResult.success` is `false` when the event was rejected and `errors`
lists why, in the same words as the web SDK. Two messages have constants: a payload
`JSONSerialization` cannot encode answers `NoibuTrackResult.notSerializable`, and a `track` before
`initialize` answers `NoibuTrackResult.notInitialized`.

`track` can be called from any thread. An event tracked as a screen appears — for example right
after `trackNavigation` — is ordered behind that boundary and lands on the new screen's page visit.

### Standard ecommerce events

A standard event's payload is validated against the shared ecommerce schema: every field is
optional, unknown properties are dropped, and a type mismatch is reported in `errors` and the event
is not sent. Any other event name is a custom event and only has to be a JSON object.

Shared shapes: `Money` is `["amount": 89.99, "currencyCode": "USD"]`. A `productVariant` is
`[id, sku, title, price: Money, product: [id, title, type, url, vendor]]`. A `cartLine` is
`[quantity, merchandise: productVariant, cost: [totalAmount: Money]]`.

| Event name | Payload key | Payload |
|---|---|---|
| `product_viewed` | `productVariant` | a product variant |
| `product_added_to_cart`, `product_removed_from_cart` | `cartLine` | a cart line |
| `cart_viewed` | `cart` | `[id, totalQuantity, lines: [cartLine], cost: [totalAmount: Money]]` |
| `collection_viewed` | `collection` | `[id, title, productVariants: [productVariant]]` |
| `search_submitted` | `searchResult` | `[query, productVariants: [productVariant]]` |
| `checkout_started`, `checkout_address_info_submitted`, `checkout_contact_info_submitted`, `checkout_shipping_info_submitted`, `payment_info_submitted`, `checkout_completed` | `checkout` | `[token, currencyCode, subtotalPrice, totalTax, totalPrice, lineItems: [[id, title, quantity, variant: productVariant, finalLinePrice]], shippingLine: [price], discountApplications, order: [id, customer: [id, isFirstOrder]], transactions]` |

---

## 11. Privacy & Security

### Privacy Mode Selection

```swift
privacyMode: .maskSensitive  // card / SSN / email / phone spans redacted in displayed text — default
privacyMode: .maskAll        // every displayed text keeps only its word/length shape
privacyMode: .allowAll       // displayed text verbatim
```

Independent of the mode: secure text fields record `***`, captured HTTP bodies are PII-scrubbed (see
[Network Monitoring](#7-network-monitoring)), and these request/response headers are recorded as
`[REDACTED]` (matched case-insensitively):

`authorization`, `proxy-authorization`, `cookie`, `set-cookie`, `x-auth-token`, `x-api-key`,
`x-forwarded-for`, `forwarded`, `x-real-ip`, `from`, `content-md5`, `x-device-id`, `x-request-id`,
`x-user-id`, `x-uidh`.

### Data Storage

- Session data is streamed to Noibu's servers.
- Local data is buffered temporarily in the app's caches directory.
- Data is cleared automatically after successful upload.

---

## 12. Lifecycle Management

The SDK is intended to run for the lifetime of the app process. Call `Noibu.shared.initialize(configuration:)` exactly once during app launch — subsequent calls are no-ops. The SDK persists across foreground/background transitions.

### Sessions

A session starts when the SDK initializes. If the app stays in the background for 15 minutes or
more, a new session starts when it returns to the foreground; a shorter background stay continues
the same session.

### Shutdown

To completely stop the SDK (e.g. the user revokes consent):

```swift
Noibu.shared.shutdown()
```

This will:
- Stop all capture (replay, taps, keyboard, network, webviews)
- Flush pending data
- Stop the lifecycle, session and clock monitors

The tap hook and the uncaught-exception handler stay installed (they cannot be removed safely once
in place) but go inert: everything they observe is dropped while the SDK is not
initialized.

`initialize(configuration:)` is accepted again afterwards, so consent can be granted later in the same app run.

---

## 13. Background Sync

The SDK sends captured data continuously while the app is in the foreground and flushes any pending data when the app moves to the background. To let the system deliver the **last events captured at the moment of backgrounding** after the app is suspended or terminated, enable a background processing task.

This is optional. Without it, data still flushes during the short window iOS grants on backgrounding, and any remainder is sent on the next launch. Enabling it lets the remainder be delivered sooner, while the app is suspended.

### Required `Info.plist` keys

```xml
<key>UIBackgroundModes</key>
<array>
    <string>processing</string>
</array>
<key>BGTaskSchedulerPermittedIdentifiers</key>
<array>
    <string>com.noibu.sessionreplay.process</string>
</array>
```

The identifier must be exactly `com.noibu.sessionreplay.process` — the SDK registers and schedules the task for you. No extra code is needed beyond calling `Noibu.shared.initialize(configuration:)` at launch (see [Initialization](#4-initialization)); the SDK registers the task during initialization, which must complete before launch finishes.

> **Note**: iOS runs background processing tasks opportunistically — typically when the device is idle and on power — so delivery after suspension can be delayed by the system. Foreground sending and the on-background flush are unaffected.

### Verifying

Background tasks don't fire on demand. To force a run while debugging on a **physical device**, background the app, pause in Xcode, and run in the LLDB console:

```
e -l objc -- (void)[[BGTaskScheduler sharedScheduler] _simulateLaunchForTaskWithIdentifier:@"com.noibu.sessionreplay.process"]
```

Resume the app — the SDK drains and sends any pending data. (The Simulator does not reliably run background tasks; test on a device.)

---

## SwiftUI vs UIKit — Quick Reference

| Feature | SwiftUI | UIKit |
|---------|---------|-------|
| Initialization | `App.init()` | `AppDelegate.application(_:didFinishLaunchingWithOptions:)` |
| Screen tracking | `Noibu.shared.trackNavigation(screenName:attributes:title:)` in `.onAppear` | `Noibu.shared.trackNavigation(screenName:attributes:title:)` in `viewDidAppear` |
| Tap tracking | Automatic (`trackTouches`) | Automatic (`trackTouches`) |
| Tab switches | `.onChange(of: selectedTab)` → `trackNavigation` | Tab bar delegate → `trackNavigation` |
| WebView tracking | `NoibuWebViewTracking.enable` in `makeUIView` | `NoibuWebViewTracking.enable` in `viewDidLoad`, before `load` |
| Per-view privacy | Global `privacyMode`; `.mask` / `.hidden` on the hosting controller's view or a UIKit view around it | `view.noibuPrivacy = .mask / .maskInputs / .hidden` |

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| No recordings appearing | Verify `domain` is correct and reachable from the device |
| Need detail when debugging an integration | Set `logLevel: .info` in `NoibuConfig`, then filter the Xcode console / Console.app for `NB>` (see [Diagnostic Logging](#diagnostic-logging)) |
| WebView content not in replay | Ensure `NoibuWebViewTracking.enable(_:)` is called **before** loading any URL. In UIKit, call it in `viewDidLoad` right after creating the `WKWebView`. |
| Taps not tracked | Check `trackTouches` is not `false`; taps are captured natively. |
| Screen names missing | Call `trackNavigation(screenName:attributes:title:)` from every screen (`.onAppear` / `viewDidAppear`). |
| Network requests not captured | Call `NoibuHTTPInterceptor.shared.installNetworkInstrumentation(on:)` on custom `URLSession` configurations |
| Errors not appearing | Verify `addError(...)` is called after `initialize(configuration:)` |
| Last events before backgrounding delayed/missing | Add the [Background Sync](#13-background-sync) `Info.plist` keys, and ensure `initialize` runs at launch so the task can register in time |
| SPM does not offer the version | Rules like **Up to Next Major** skip pre-release tags; use **Exact Version** for a `-rc` build. Stable releases such as `2.1.0` resolve with any rule. |
| Link error mentioning `Kronos` | Let Swift Package Manager resolve the SDK's `Kronos` dependency (File → Packages → Resolve Package Versions) |

---

## Support

Need help? Contact your Noibu solutions engineer with:
- SDK version
- iOS version and device type
- SwiftUI or UIKit
- Xcode version
- Initialization code snippet
- Console log output