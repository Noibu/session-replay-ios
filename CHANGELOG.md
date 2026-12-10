# Changelog

All notable changes to the **Noibu Session Replay iOS SDK** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.2.0] - 2026-12-10

### Added
- **`NoibuConfig.readsRecordedSwiftUIText` (default `true`).** SwiftUI records some text instead of
  laying it out: text on a material and text used as a mask. The SDK reads that text by replaying the
  recording through a private SwiftUI rendering call on the main thread, only for drawings under the
  effects that record text; under `maskAll` or a `.mask` mark also for any other drawing (a `Canvas`, a
  Swift Charts chart, a `textRenderer`, a multicolour symbol), once per content. Set it to `false` to skip
  that call; such text is then captured as pixels, which only `maskAll` or a `.mask` mark masks (they
  leave them out). A capture reads while the next read is expected to fit in 8 ms of the main thread, as
  measured per drawing (a read expected to cost more runs alone, at most once every max(1 s, 20× its
  cost); the process's first read waits for a setup done off the main thread; a symbol read in one row is
  not read again in another), and parses them off it. Text past that is read over the following
  captures, oldest first (a drawing left unread for three captures in a row has its cost held for it on
  the next one, so rows that change every capture can't starve it). A screen that doesn't change is
  walked again for it at most 30 times per change, the walks that ship parses landed off the main thread
  included; until read it is left out of the replay (as pixels only under `allowAll`). The call runs only
  on the iOS versions it was tested on (17–27): on any other, text under those effects is not read and is
  withheld under the masking modes like any unread text (not verified on iOS 14–16), while other drawings
  are treated as with the read off: drawn under `maskSensitive`, left out under `maskAll`. A gradient
  text's link or coloured run, and a scaled text (in a `List` row too), follow the same rule. A
  `.drawingGroup()` (or a symbol under a `symbolEffect`) that may hold text is left out: under `maskAll`
  any drawing in it may, under `maskSensitive` only text and recorded text may (so a `Canvas`, chart or
  `textRenderer` in one can still be captured as pixels there). Under `maskAll` and `maskSensitive` every
  rotated, skewed or 3D-transformed drawing is left out, symbols included (its text is replayed
  unrotated). Under `maskAll` a drawing with no effect that records text is drawn only once read
  as holding no text: a canvas or chart that draws text, axis labels included, is left out whole, as an
  empty box (on iOS 26 and 27 their text had shipped as pixels), and so is an animated `Canvas`. Under
  `maskSensitive` such a drawing is not read and is captured as pixels, as before. Recorded text no
  longer reads upside down on iOS 17 when the first recording read is a symbol.

### Changed
- **SwiftUI hosted in a UIKit app replays as SwiftUI.** A `UIHostingController`'s view, a small hosted
  card or a hosted `List` is captured as text, images, shapes and fills, masked by the privacy mode,
  instead of one image of the whole view.
- **Under `maskAll`, and for text `maskSensitive` redacts, a SwiftUI element is named by its masked
  text,** as on Android. It used to be named by a hash of the original text, which was the same on
  every device and app. Two elements with masked names of the same length now share a name on the
  heatmap; their boxes still tell them apart.
- **A SwiftUI element named by its accessibility label is a `txt`, as on Android.** With an assistive
  client running (VoiceOver, Voice Control, UI automation), such an element's heatmap selector moves from
  `nb-aid-<label>` to `nb-txt-<label>`, the one it already had without a client. An identifier the app
  set stays an `aid`; one SwiftUI derives from an SF Symbol on a control showing only that symbol
  (`chevron.left`) gives way to the label.
- **`trackNavigation` scrubs the screen name, title and URL-like attributes it sends.** Unless the mode
  is `.allowAll`, query values that carry credentials or personal data, and emails and JWTs, are masked in
  the screen name, the title and attribute values that are a path or a URL, as in webview URLs
  (under `.maskAll`, also query values that read as words). A webview's `onRouteChange` still
  gets the route as the page has it, so the documented `onRouteChange` → `trackNavigation` pattern no
  longer ships a `?session_id=` or an OAuth `?code=`.

### Fixed
- **One screen the SDK cannot replay no longer stops all recording.** It was retried on every flush,
  so nothing recorded after it, on later launches too, was sent until the app's data was cleared.
  That screen update is now skipped and recording carries on.
- **A crash while preparing a screen's replay no longer repeats on every launch.** The next launch
  skips the screen's pending replay batch it crashed on, and recording carries on.
- **Webviews that are not captured no longer replay as a blank screen.** A `WKWebView` that was never
  passed to `NoibuWebViewTracking.enable`, or any webview while `trackWebViews` is off, replayed as an
  empty white area. It now replays as a grey box labelled "Web content not captured". Nothing from its
  page is recorded, as before. Taps on it keep their tap marker in replay. A webview passed to
  `NoibuWebViewTracking.enable` shows the same box until its page sends its first snapshot, so a page
  that never loads leaves the box, not an empty frame.
- **A tracked webview keeps recording after its user scripts are replaced.** If a tracked webview's
  content controller had its user scripts replaced (`removeAllUserScripts()` followed by the app
  adding its own) after `NoibuWebViewTracking.enable` (react-native-webview does this when
  `injectedJavaScript` or `injectedJavaScriptBeforeContentLoaded` changes, or `onMessage` is added or
  removed), pages loaded afterwards were not recorded and replayed blank. The SDK now restores its
  recorder, and its message handlers only if the page no longer sees them. A webview left with no
  scripts at all, as react-native-webview does for Apple Pay after mount, is left alone. Removing the
  SDK's user scripts does not stop recording: call `NoibuWebViewTracking.disable(webView)`.
- **A webview enabled after its page loaded records that page.** `NoibuWebViewTracking.enable` on a
  webview that already showed a page left an empty box in the replay until the webview navigated. The
  page is now recorded from the moment `enable` runs or, if it is still loading, once it finishes
  loading. A page with nothing painted yet is recorded when its first content appears, and a hidden
  webview once it is shown. A page still before DOMContentLoaded is recorded by the SDK's scripts as it
  reaches it. A page that defines its own `rrweb` global is recorded and its global is left alone.
- **Tracked webviews keep their content to the end of the page's replay.** The frame a page's replay
  ends on showed the webview empty.
- **Error messages and stacks no longer carry personal data.** In every privacy mode an error's
  message and stack went to Noibu as raised, so a webview's `Error("… jane@doe.com")`, a rejected
  promise with a card number or a native exception message shipped in clear. Now every word of an
  error message, a network error message or a stack line that may hold personal data becomes
  `******` whole, keeping only the quotes, brackets and punctuation around it: one holding an email
  or other `@`, a URL, a `key=value` pair (or the value after a `key=`), a query, a `%XX` escape, a
  card or phone number, an SSN/SIN, a JWT or an encoded blob. Card and phone numbers printed in
  groups (split by spaces, tabs, Unicode spaces or invisible characters, here and in captured HTTP
  bodies) are masked whole, also right after a label (`Phone: 555 123 4567`) and, in error text, with
  ` - ` between groups. The values of sensitive `"key": "value"` pairs are masked as in captured HTTP
  bodies.
  A message is first handled as the web SDK handles one (its first 1,024 characters, stack-frame lines
  dropped, web's masking rules), so it never ships more than on web; a stack is kept to its first
  16 KB. A stack line keeps its shape only when it reads as a frame (V8, Hermes and JVM `at …`, JSC
  `fn@…`, iOS and Kotlin/Native `N  Module  0x…  symbol + offset`, Dart `#N  fn (…)`): its location
  (file, line and column) ships as raised when it holds no personal data, without its query when only
  that holds any, and as `******` otherwise; the rest of the line gets the message rules. Any other
  stack line is masked as message text. If the scrub fails, the text ships as `******` and the error
  is still sent; so does a failed request's URL or message. An error's page and request URLs ship
  exactly as that page's and request's.
- **The URL of a captured HTTP request, and of an HTTP or GraphQL error, no longer carries personal
  data**: it is scrubbed with the same rules as a page URL. Query values go by key name and by pattern
  (`?access_token=******`, `?phone=******`, a presigned URL's `X-Amz-Signature=******`), so do the
  fragment's and `;jsessionid=`; `user:pass@` and emails and JWTs in the path are masked, and a `data:`
  URL keeps only its type, charset and `;base64`. Keys such as `sortKey` or `modelName` are masked, as on a
  page. Ids and other numbers in the path, the scheme and the host are sent as before.
  A URL is never masked less than by the web SDK's built-in rules (a domain's own URL rules set there
  are not applied yet), and one longer than 8 KB is cut at a whole parameter or path segment (ending
  in `…`). Unless the mode is `ALLOW_ALL`, the screen name, title and URL-like attributes
  `trackNavigation` sends get the same rules on top of its own.
- **Errors raised faster than they can be scrubbed no longer use memory without bound.** Errors waiting
  to be written share an 8 MB budget across pages: over it, waiting stacks are first cut to their first
  2 KB, then the oldest waiting error of the page with the most is dropped and logged. A page still keeps
  up to 500 errors otherwise, and the newest error is never dropped.
- **Card numbers, emails and phone numbers split by an inline image or an invisible character are masked in
  labels.**
  Under `.maskSensitive`, a card number, email address or phone number in a label was sent in clear when an
  inline image (an `NSTextAttachment`) or a zero-width or formatting character (zero-width space or joiner,
  word joiner, soft hyphen, variation selector VS1–VS16, direction mark) sat between its parts, and a card or
  phone number also when a single no-break space did. It is now masked, keeping its spaces and the image; a
  number that only such an image or character separates from a card number is masked with it when the card is
  split the same way, and stays in clear beside a card written in one piece. A tab, two or more spaces or a
  line break between the parts of a card or phone number are handled as before, and so is an image or
  invisible character with a space on each side, which reads as two spaces: those numbers are masked only
  where they already were, and columns and rows of numbers stay as readable as before. An email address with
  a space beside its `@` reads like ordinary text and is still sent as written.
- **Request and response bodies no longer show on the wrong request, or go missing.** When a page's
  connection dropped and reconnected, or the app restarted with the page still pending, the SDK
  numbered the page's captured HTTP data from 1 again, so a later request's bodies and headers
  replaced an earlier one's. Each page now numbers its requests once, across reconnects and restarts.
- **A page whose screen never changes no longer replays ending on an earlier screen.** The SDK kept such
  a page's last screen playing until the page ended, but it could do that before the page's last screen
  changes were sent, so the video stopped on an older screen. The last screen is now held after the
  changes the page had waiting, and the page's end is saved as soon as the app goes to the background or
  shuts down, so a page killed in the background keeps its video if the SDK's background send ran first.
- **The end of a page's replay is no longer lost when it was still being processed as the page
  closed.** Screen changes still waiting to be processed then arrived after the page and were dropped.
  The page now waits for them for up to three of the SDK's send cycles (about 30 seconds at the default
  10-second interval); a screen change outside a web view still left after that is sent the next time
  the app goes to the background, if that happens within 20 minutes.
- **A tracked webview moved to another container, or hidden and shown again,
  keeps its page in replay.** The webview replayed empty from then until its page changed.
- **Very deeply nested screens can no longer crash the app.** A replayed screen keeps its first 128
  levels of nesting and leaves out anything deeper.
- **Text in iOS 26+ glass and in SwiftUI toolbar items no longer ships as an image under masking.**
  `.glassEffect()`, `.buttonStyle(.glass)`/`.glassProminent`, `GlassEffectContainer` and `.toolbar` items
  are drawn by SwiftUI inside UIKit views, which were rasterized as layer-drawn content: their text was
  readable in the image under `maskSensitive` and `maskAll` (since 2.0.0). Under those modes they are no
  longer rasterized; glass text is replayed as masked text, and a toolbar item's text and a symbol on glass
  are left out.
- **A password field revealed by a "show password" toggle keeps `***`.** Turning `isSecureTextEntry` off
  made the field show its placeholder in session replay and changed the element's name in analytics.
  It now stays `***`, like the hidden field. What was typed was never sent. A `UITextField` with the
  `.password` or `.newPassword` content type is sent as `***` too, even if it was never hidden, instead
  of its placeholder. A UIKit password field's accessibility label is sent as `***`, so a label set to
  the password no longer reaches the replay or the element name (not a SwiftUI `SecureField`'s label).
  A field reused from a password field (a recycled table or collection cell) sends `***` instead of its
  placeholder until it is filled.
- **A pushed screen's bottom button is no longer taken for the tab bar.** SwiftUI's accessibility tree
  repeats a control, and a single wide button near the bottom (an "Add to Cart" or "Place Order") read
  several times over passed for a row of tabs: it was replayed as the bottom navbar and page analysis hid
  its taps. A tab bar now has to hold controls in distinct columns, none of them spanning the bar.
- **Taps on SwiftUI screens on iOS 26 are named, and the screens replay as the user saw them.** Taps
  no longer resolve to the tab bar's container, and they are named by the element's visible text when
  no accessibility client is running, as on Android.
- **SwiftUI lists, materials, bars and TabView pages replay as content,** with their fills, and text on
  a material reads the right way round on iOS 18 and earlier.
- **The selected segment of a `UISegmentedControl` replays on iOS 26,** in UIKit and in a SwiftUI
  segmented `Picker`. iOS 26 keeps an invisible cut-out view over it, which erased the segment's title.
- **An SF Symbol or image shown at several sizes replays at each of its sizes.** UIKit shares one image
  across an icon and buttons of different sizes, and every copy replayed with the raster captured first.
- **`noibuPrivacy` on a hosting controller's view, or on a UIKit view around it, applies to the SwiftUI
  content inside.** A `.mask` there was ignored: the text replayed legible and named the tapped element.
  `.mask` on a tab's title label, a button's title label or a chip's label also applies to the text the
  element ships.
- **A mark on a view inside a UIKit element now applies to the element's accessibility label.** UIKit
  builds a control's label from the views inside it, so a `.hidden` button title label left the title in
  the label that names the button's taps. `.hidden` there now removes the label and `.mask` masks it.
- **A host nested in a SwiftUI screen no longer changes the privacy mode for the rest of the screen.**
  A `List` row under a different mark set how the screen's other elements were named.
- **Streamed request bodies reach the server whole.** A request with an `httpBodyStream` was sent with a
  short or empty body.
- **HTTP authentication challenges no longer hang captured requests.** Basic, Digest and NTLM challenges
  are relayed to the app's delegate, which now gets its answer through.
- **A POST is sent again whole after a 307 or 308 redirect or an authentication retry.** The body was
  sent empty and the request timed out.
- **An upload task's body is sent again whole after a 307 or 308 redirect or an authentication
  retry, without asking the app's delegate for a stream** (Alamofire uploads crashed). An upload task
  (data or file) is captured only when the SDK can keep a copy of its whole body in memory for that
  resend: a declared body of at most 2 MB, with all copies in flight sharing 8 MB. Nothing is written to
  disk, and the copy goes when the load ends. **An upload above 2 MB, one with no declared length (an
  `uploadTask(withStreamedRequest:)` without a stream on its request), or one past the shared budget is
  not intercepted:** it loads exactly as without the SDK, and no network event is recorded for it.
- **A redirect the app refuses ends the request with the 3xx,** its headers and its body, as without the
  SDK; OAuth and SSO flows read its `Location`. The request used to hang until it timed out.
- **A request the app cancels while it is being forwarded is not sent.**
- **A request the server answered is reported as answered** even when the app's body stream fails
  after the answer.
- **Going to the background no longer waits for replay image uploads.** The SDK uploaded replay
  images while holding the lock the background send needs, which held that send up for a second or
  more, so a page left just before the app was closed could be lost. Images now upload without that
  lock, and the background send no longer waits for uploads already under way; images not uploaded
  yet go up with a later send.
- **A send that never finishes no longer holds up every later page.** A connection that never
  opens, a message stuck on a stalled connection, a server that never answers a close, or a stalled
  write to the event cache could block all later sends, including the one made as the app goes to
  the background. Each wait is now bounded (20 s to connect, 10 s to send a message, 2 s to close,
  and up to 5 s for pending cache writes in the background send, plus up to 20 s more when some land
  late; while a write never lands, every background send spends that extra wait), and the background
  send as a whole stops before the time the system grants it runs out, or as soon as the server can't be reached;
  events and replay that didn't go out stay on the device and are retried with the next send (the
  message that opens a connection is not resent).
- **A screen left for the background before it was first captured no longer names itself as the
  page it came from.** When the app went to the background right after opening a screen, the visit
  that resumed on it named that same screen as its previous page, a visit the server never received,
  so page analysis and page groups showed the wrong path. It now names the screen the user came from.
- **The first page keeps the name the app gives it.** When requests or errors were queued at launch,
  the page opened before the app named its first screen was announced as `view/<uuid>` and then
  renamed, so the server kept the wrong name. That page now waits up to 30 s for its name before it is
  sent, unless it shows a screen first.
- **An image that loads late replays.** A view that first showed a placeholder with no uploaded image
  got its real image as a change to an image the replay never had, so it stayed blank; an image whose
  upload finished later was never added, and a view that switched to an image still uploading stayed
  blank. The replay now adds the image once it is uploaded.
- **A request that got no response no longer makes Noibu drop the rest of the page.** A request that
  failed before any response (no connection, a timeout) was sent with status code -1, which the
  server could not read, so it discarded every later event of that page. It is now sent as 0, as
  Noibu's web script does.
- **Data sent again after a dropped connection is no longer stored twice.** Taps, requests and replay
  frames that redraw the whole screen, sent on a connection that closed before the server confirmed them
  (a network change, the app frozen in the background), went out again on the next connection under new
  numbers, so the server kept both copies: a tap or request showed twice in the timeline and heatmap, and
  a frame sent again rewound the replay to the page's start. They now go out again under the numbers they
  first had, and the server keeps one copy. Each send's numbers are saved with it before it goes out, so
  this holds across an app restart and however many sends wait for the server.
- **The tap marker no longer goes missing when the screen changes right after a tap**, for example
  when tapping a search field and typing straight away. The replay now marks the element that was
  under the finger at the tap.
- **Less work per captured frame.** Element selectors are built once per element instead of once per
  ancestor level, which cut most of the per-frame cost on screens with a few hundred elements.
- **A WebView that loads its page before it is on screen replays that page.** A tracked WebView whose page
  loaded (or changed) before the WebView was on screen sent that page to the replay before the WebView
  itself, so the replay dropped it and the WebView stayed blank until the screen's next full capture (up to
  5 minutes). The page now appears as soon as the WebView does. A tap or swipe made before the WebView
  shows in the replay is drawn once, at its own time. Known limitation: this works only when the page and
  the WebView reach the replay in the same 10 s replay batch as a full capture of the screen (its first
  one, a reconnect, or the 5-minute refresh); otherwise the WebView still replays blank until the next
  full capture.
- **`NoibuWebViewTracking.enable` no longer crashes on a shared `WKWebViewConfiguration`.** Webviews built
  from one configuration (a shared one, or a popup from `createWebViewWith`) share its user content
  controller, and enabling the second raised `NSInvalidArgumentException`. Each one now records into its own
  slot, and disabling one leaves the others recording. A webview on that configuration that was never
  enabled is not recorded, and one freed without `disable` no longer keeps its `onRouteChange` closure
  alive or, if it was the last tracked one, leaves the recorder on the configuration.
- **A WebView disabled and enabled again no longer sends its current page's clicks, errors and HTTP
  calls under the earlier privacy mode.** That page is recorded again under the new mode. A WebView that
  shares a configuration and loaded before its `enable` is now recorded without a reload.
- **A WebView shown again after being hidden no longer sends each click, error and HTTP call once per
  time it was shown.** Hiding a WebView still only pauses its replay: its errors and HTTP calls keep counting,
  and a call still in flight when it is shown again is reported once. Enabling a hidden WebView on a page it
  already loaded puts the recorder in at once and starts its replay when it is shown.
- **A tracked WebView follows `privacyMode` beyond page text and field values.** Under `.maskSensitive`
  (default) only values in fields were masked; card numbers, SSNs, emails, phone numbers, and a card
  security code or expiry date written after its label (`CVV 123`, `Expiry 12/28`) are now masked in
  page text, attribute values (`title`, `alt`, `aria-label`, `data-*`…) and the labels of taps in the
  page. They are masked also when a zero-width or formatting character or a single no-break space sits between
  their parts, as in labels, and digits are read in every script labels read (Bengali, Thai and others). Under
  `.maskAll`, attribute values, tap labels and text placed directly inside a web component's
  shadow root (GitHub's `<relative-time>` dates, for instance) were sent in clear; they are now masked
  like the rest of the page, except short single-word attribute values that pages style by (`open`,
  `primary`). Ids that contain an email address are masked in the replay (and in attributes that reference
  them) and never used in click selectors; other ids are kept so page styles still apply. `.allowAll` keeps ids as they are; its click selectors now escape an id that is not valid CSS (or use the element's position), so heatmaps for those elements may split across SDK versions. See the README for the full table.
- **WebView URLs drop personal data.** Under `.maskSensitive` and `.maskAll`, query values named for
  personal data (`phone`, `name`, `address`, `zip`, `dob`, `card`, `cvv`, `ssn`, `otp`…) are masked in
  link and resource URLs like credentials already were, `tel:`, `sms:`, `facetime:`, `geo:` and similar
  links keep only their scheme, userinfo (`user:password@`) is masked, `url(...)` in inline styles is
  scrubbed the same way, and text inside a `data:` URL (an inline SVG or HTML) is masked like page text;
  images and fonts stay as they are. Under `.maskAll`, link targets keep only their origin, and resource
  query values that read as words (`?label=Jane+Doe`) are masked too, except in stylesheet links. Keys
  match by substring and by whole word, camelCase included (`usermail`, `authToken`, `userPin`); only
  `author`, `authority`, `gzip`, `monkey` and `discard` are left alone.
- **WebView HTTP request URLs are capped** at 2048 characters (256 for a `data:` URL), ending in `…` and
  never splitting a `%XX` escape or a multi-byte character, so a long URL no longer crosses the bridge whole.
- **A UIKit view's `accessibilityLabel` is masked like text.** A view with no text of its own (an icon
  button, a cell) is named in taps and selectors by its `accessibilityLabel`, which was sent in clear in
  every mode and inside a `.mask` view. It now follows `privacyMode` like text (masked under `.maskAll`,
  card numbers, SSNs, emails and phone numbers masked under `.maskSensitive`), and `.mask` masks it.
  Heads-up: where the label is masked (every one under `.maskAll` or `.mask`, those with personal data
  under `.maskSensitive`), the element gets a new selector (`nb-txt-Add_to_cart` becomes
  `nb-txt-xxx_xx_xxxx`), so its heatmap history does not carry over, and labels of the same shape share a
  name on the heatmap. Give such views an `accessibilityIdentifier` to keep them distinct.
- **A text field's placeholder follows `privacyMode` and `noibuPrivacy` in keyboard events.** The
  keyboard event named the field by its raw placeholder. It now names it by what the replay shows for
  that field: masked under `.maskAll`, card numbers, SSNs, emails and phone numbers masked under
  `.maskSensitive`, unchanged under `.allowAll`; masked under `.mask` and `***` under `.maskInputs` on the
  field or a view around it; and only the field's class inside a `.hidden` view.
- **A segmented control's titles are one tap target each.** A tap on a segment's title and a tap beside
  it were recorded as two different elements; both now resolve to the segment.
- **Gradient icons and buttons replay in their colours**, not as black shapes.
- **Glass tab bars (iOS 26) replay with the grey iOS draws**, and no longer as a black strip in dark
  mode, so their icons and titles stay readable.
- **A screen revealed when a sheet or cover closes replays as it settles, at its scroll position**, not
  as the frame captured mid-animation.
- **The navigation bar's back button is recorded as "Back".** Without an accessibility client it had no
  name; with one it took its localized label or the previous screen's title. The name is fixed, the
  same in every locale and on UIKit and SwiftUI screens; Android uses the platform's localized
  "Navigate up" instead.
- **A captured HTTP body with JSON nested more than 64 levels deep no longer crashes the app.** A server
  response of a few KB of nested objects overflowed the network thread's stack while it was redacted; such
  a body is now replaced whole with `******`.
- **More captured HTTP headers that identify a user, device or request are masked.**
  `Device-Id`, `User-Id`, `X-Customer-Id`, `X-Advertising-Id` and client-IP headers (`X-Client-IP`,
  `True-Client-IP`, `CF-Connecting-IP`, `CF-Connecting-IPv6`, `Fastly-Client-IP`, `X-Cluster-Client-IP`,
  `X-Original-Forwarded-For`, `X-Azure-ClientIP`), any casing, are replaced with `******`.
- **`maskSensitive` now masks a card's expiry date and security code shown as text.** A label like
  "Card 4111 … · exp 12/29 · CVV 123" kept the date and the code readable while the card number beside
  it was masked. A 3–4 digit code after CVV, CVC, CVV2, CVC2, CID, CVN, CSC or "security code", and a MM/YY,
  MM/YYYY or MM-YY date after "exp date", "expiry date", "expiration date" or MM/YY, are now replaced
  with `x`s; the keyword stays readable, and a "(CVV)" or "(MM/YY)" hint or a `:`, `=` or `-` may sit
  in between. After "exp", "expires", "expiration", "expiry", "valid thru" or "valid through" the date
  is masked only when that is the whole label ("Expires 12/28", a card's "VALID THRU 12/29") or the
  text also shows a card (a card number, "card", CVV/CVC or a card brand), so promo dates such as
  "Offer expires 11/30", "Offer valid through 12/25" or "Coupon expiry 12/26" stay readable. Dates and
  numbers with no such keyword in front are unchanged.
- **Captured HTTP bodies now redact card security-code and expiry fields.** Values under keys such as
  `cvv`, `csc`, `cvc2`, `securityCode`, `cardCode`, `exp_month`, `expYear`, `expiration`, `cc-exp`, `cardNum` or `cardNo` are replaced with
  `******`, in JSON and now also in form-urlencoded bodies (including Stripe-style `card[cvc]=…` and
  percent-encoded keys), GraphQL inline arguments (`login(password: "…")`) and XML elements
  (`<password>…</password>`).
- **HTTP body keys are matched by their words, not by substrings.** `first_name`, `card_number`,
  `zip`, `dob`, `ssn`, `iban`, `pin` or `client_secret` are now redacted in any casing (camelCase,
  snake_case, kebab-case, `a[b]`). Kept readable: a key whose last word only describes the value
  (`accountType`, `ipAddressVersion`, `tokenExpiresIn`), boolean values (`emailVerified: true`), and
  `credit` keys other than `creditCard`/`creditScore` (`storeCredit`).
- **Card numbers written in groups (`4111 1111 1111 1111`, `4111-…`, `4111+…`) and JWTs (`eyJ…`) are
  now scrubbed anywhere in a captured HTTP body.**
- **`Authorization`, `Proxy-Authorization`, `Authentication`, `Cookie`, `Set-Cookie` and `API-Key` header
  values, with or without an `X-` prefix, are always replaced with `******`**, scheme included: the session no longer shows whether a
  request sent `Bearer` or `Basic` credentials.
- **A redacted JSON body is still valid JSON.** Patterns are scrubbed from string keys and values only, so
  timestamps and long numbers (`"ts":1733011200123`) are no longer cut into invalid JSON; a number is
  redacted under a sensitive key or when it is a card number. `account`, `mobile` and `cc` headers
  (`X-Account-Region`) now keep values that are not number-like, and `Basic Shipping`-style text is no longer
  taken for a credential. Bodies still pass the iOS redactor first, so in a body `account`/`mobile`/`cc` and
  metadata keys (`addressId`, `token_expires`) stay masked and long digit strings can still lose their tail.
- **More credentials are redacted in captured HTTP bodies:** `api_key`/`apiKey`, `pwd`, `passcode`,
  `privateKey` and `csc` keys, `sk_live_…` secret keys, `BEARER`/`Token …` in any casing, a form body
  inside a JSON string, multipart parts with any `Form-Data` or `NAME=` casing, `<entry key="password">`
  elements, cards written with dots (`4111.1111.1111.1111`), `cookie`, `authorization`, `credentials`,
  `accessKey`, `sessionId`, `pass`, `pw`, `otp` and `auth` keys, sensitive XML/HTML attributes
  (`password="…"`, `<meta name="csrf-token" content=…>`), arguments in GraphQL or JSON escaped inside a cut
  JSON string, `password: hunter2` in plain text, unquoted values, duplicate keys and non-Latin digits.
- **Also redacted:** card, SSN and phone numbers written against CJK or accented text (`カード番号4111…`),
  `X-Session-Id`/`session` keys, `Ocp-Apim-Subscription-Key`, OAuth `code_verifier` (and `code` in a token
  request), card `exp`, `cardholderName` and `nameOnCard`, plist `<key>password</key>` values, `password=…`
  in free text or logfmt, `;`-separated pairs and URL-encoded JSON inside a form value. Server validation
  messages (`Email: has already been taken`), GraphQL aliases, `boardingPass`/`auth` objects and the words of
  a URL path are no longer masked.
- **More one-time codes are redacted in captured HTTP bodies:** `verificationCode`, `smsCode`, `mfaCode`,
  `otpCode`, `oneTimeCode`, AWS Cognito's `ConfirmationCode`, ASP.NET Identity's `twoFactorCode`,
  `twoFactorRecoveryCode` and `resetCode`, `backupCode`, and a `code`/`Code` shaped like a one-time code
  (4–8 digits, or a long opaque authorization code) next to a phone, email or user name key, a phone or email
  value (Twilio's `To=…&Code=…`) or Firebase's `sessionInfo`, also as a GraphQL argument
  (`verifyPhone(phoneNumber: …, code: "…")`). A promo or error code next to an email (`SUMMER20`, `E1001`)
  stays readable; in an OAuth token request (`grant_type`, `redirect_uri`, `client_id`, `code_verifier`)
  `code` goes whatever it looks like.
- **Travel and identity fields are redacted in captured HTTP bodies:** `holder`/`holderName`, `passport`,
  `pnr`, `recordLocator`, `bookingReference`, `bcbp`, and a boarding pass's barcode (BCBP,
  `M1DOE/JOHN…`) under any key, an Apple Wallet `message` included. Product barcodes (UPC/EAN, Code128 SKUs such as `ABC-123456`) and `barcodeType`/
  `barcodeFormat` stay readable. A card `exp` is also masked as `2029-12` or `1229`; a JWT's numeric `exp`
  and a full date (`2029-12-31`) stay.
- **The value-shape rules (card `exp`, boarding-pass barcode, one-time `code`) apply to every body shape**:
  JSON, forms, a JSON body cut at the capture limit, GraphQL, XML elements and plist `<key>`s.
- **Also redacted in captured HTTP bodies:** `authKey`/`authCode`; the generic `key`, `value`, `code`,
  `signature`, `hash` and `secret` leaves of an `auth` or `boardingPass` object (an `auth` object is walked,
  not dropped whole, so `auth.provider` stays); name/value objects such as Spring's
  `{"field":"password","rejectedValue":…}`, `{"name":"address","value":…}` or Postman's
  `{"key":"token","value":…}`; a form body inside a value; `&` or `;` inside an unquoted value
  (`Tr0ub4dor&3`); an unquoted value holding `\`, `<` or `"` (`password: Tr0ub\4dor`); keys with spaces,
  `(` or `/` in a cut JSON body (`"address (line 1)"`); and a value still percent-encoded after three levels
  of decoding, which goes whole. `authProvider`, `authMethod` and `passThrough` keys stay readable.
- **The iOS redactor still runs on a body first**, so a value under any key it treats as sensitive
  (`password` or `email` under `errors` included) and a bare 10-digit string such as an epoch timestamp stay
  masked there.
- **`maskSensitive` also masks numbers written in fullwidth or other non-Latin digits (`４１１１ …`),
  HTML-escaped emails (`ada&#64;example.com`) and card expiry/security codes after a non-breaking space
  (`Expires 12/28`), right after CJK text (`カードCVV 123`) or after a fullwidth colon (`CVV：123`).**
- **Scrubbing a long body or label no longer takes seconds.** The email pattern was quadratic on long
  runs such as `a.a.a…`; a 40 KB body took about 10 s.
- **Emails next to accented or CJK text, and run-together emails, are masked on every platform.** Masked:
  `ric@videotron.ca` in `frédéric@videotron.ca`, `taro@example.jp` in `連絡先taro@example.jp`,
  `info@example.com` in `info@example.comです`, and all of `a%40b.coa%40b.co`.
- **`maskSensitive` no longer masks a short number at the start of a text.** On iOS a label like
  "80 cells" or "60 Hz timer" replayed as "xx cells": the card-number pattern matched two digits
  followed by a space or hyphen at the start of the text. Card numbers are still masked as before.
- **A web page with a very deep structure in a webview no longer crashes the app.** The SDK
  decoded the page's recorded structure one level at a time on a background thread, and a page nested
  about 200 elements deep ran that thread out of stack. The recording stayed on the device, so the next
  launch could crash again. Recordings nested more than about 98 elements deep are now dropped and
  deleted, including ones an earlier version left on the device; pages nested more than about 46
  elements deep still replay, without their deepest elements.
- **A web page can no longer crash the app through a deeply nested message.** Clicks, errors and
  requests a tracked webview reports are now ignored when nested more than 16 levels deep; reading
  one nested a few hundred levels deep could run the reporting thread out of stack.
- **`track` no longer crashes on a payload nested hundreds of levels deep.** A payload nested more
  than 64 levels deep is now rejected with "Event payload is not JSON-serializable.", by
  `track(name:data:)` and `track(name:dataJson:)` alike.

## [2.1.3] - 2026-11-20

### Fixed
- **Apps no longer crash at launch on iOS 16 and earlier.** With `trackNetwork` on (the default),
  2.1.1 and 2.1.2 stopped the app on its first HTTP request with `NSInvalidArgumentException`
  ("-[NoibuSessionReplay.NoibuURLProtocol task]: unrecognized selector sent to instance"). Those iOS
  versions don't provide the method the SDK used to find which `URLSession` a request came from.
  The SDK no longer intercepts network requests on those iOS versions: they run exactly as without
  the SDK, on your app's own sessions, so cookies, cache, credentials, certificate pinning and
  network policy are untouched. The cost is that network requests are not captured on iOS 16 and
  earlier; session replay, navigation and errors are. iOS 17 and later are unchanged.

## [2.1.2] - 2026-11-19

### Removed
- **CocoaPods is no longer supported for the iOS SDK; use Swift Package Manager.**

### Fixed
- **Apps that start Noibu after launch no longer crash on iOS 18 and earlier.** The SDK registered
  its background upload task when `Noibu.initialize` ran. When that was after the app had finished
  launching, iOS 18 and earlier stopped the app with `NSInternalInconsistencyException` ("All launch
  handlers must be registered before application finishes launching"). The task is now registered
  only when `com.noibu.sessionreplay.process` is in `BGTaskSchedulerPermittedIdentifiers`, and a
  registration iOS refuses is logged and skipped. Pending events are still sent as the app goes to
  the background.

## [2.1.1]

### Changed
- **The SDK is distributed through Swift Package Manager only.** CocoaPods trunk is read-only, so no
  new versions are published to CocoaPods. Versions up to 2.0.1 remain installable from CocoaPods;
  2.1.0 and later are available through Swift Package Manager
  (`https://github.com/Noibu/session-replay-ios.git`). See the README's Installation section to switch.

### Fixed
- **Apps no longer freeze at launch waiting on Noibu.** `trackNavigation`, and the first touch after a
  session went idle, made the calling thread — usually the main thread — wait until the SDK had
  written its pending events to disk. When the app kept the system's background queues busy, that wait
  could hold an app on its launch screen. Nothing on the calling thread waits for those writes now.
- **Going to the background and shutting the SDK down wait at most 300 ms.** Both used to wait for
  pending events with no limit. Whatever is not written in time still lands afterwards, off the main
  thread.
- **Pages whose screen never changes keep their video.** A page that showed one unchanging screen —
  most often the screen an app returns to from the background — was recorded as a single frame and
  shown with no video. Its last screen now plays until the moment it left the screen: when the app went
  to the background, the next page opened, or the SDK shut down. A page that ends because the session
  went idle is not extended.
- **The release frameworks no longer carry code-coverage instrumentation.** In 2.1.0, every function
  in `NoibuSessionReplay` updated a code-coverage counter on the device as it ran. The build now fails
  if those counters are present, so they cannot ship again.
- **Capturing a screen costs the main thread far less.** On icon-heavy React Native screens most of
  the SDK's main-thread time went to redrawing and PNG-encoding `react-native-svg` icons, re-reading
  New Architecture text, and re-checking the whole screen for changes. An icon that has not changed
  now reuses its last image until it redraws, the page changes, or a periodic recheck finds it
  changed; a new screen's icons are encoded off the main thread, and identical icons once, and the
  icons a navigation leaves in place are not redrawn while the new page settles. A New Architecture
  text view's content is read only when it changes (it was rebuilt several times per view on every
  capture), class names and fonts are looked at once each, new photos are named without converting
  their whole bitmap, and the per-frame change check is far cheaper.
- **Scrolling costs the main thread less.** While only scroll positions change, a capture reuses the
  previous one and moves what scrolled instead of walking the whole screen again (a full capture still
  runs on any other change and at least every 2 seconds). The capture rate also adapts to how long a
  capture takes on the device; a navigation is still captured right away.
- **Web views no longer hold up the main thread.** Replay, tap, error and request messages from a
  tracked web view are processed in order off the main thread; a navigation or shutdown waits at most
  50 ms for one still in progress.
- **Only real SwiftUI screens are captured as SwiftUI.** Any view whose class name ends in
  `HostingView` — React Native's root view, a share sheet, a web or map view — was walked as a SwiftUI
  screen, which stalled the main thread (one capture measured 278 ms). Now only SwiftUI's own host
  views that cover at least a quarter of the window are.
- **Capture returns to its normal rate after a navigation.** When a screen reported a page that had
  already been captured (for example a host reporting its screen a second time), the SDK kept
  capturing every 100 ms instead of returning to its normal interval.
- **A navigation no longer writes the SDK's page state to disk on the calling thread.** The state is
  written in the background, and the file always ends on the newest state.
- **A backgrounded page's last moments reach Noibu before the app is suspended.** Every check of the
  SDK's on-disk queue asked iOS for the file's full attributes, owner and group names included, which is
  slow where the account has no directory entry; the send that runs when the app goes to the background
  spent seconds on those checks before sending anything. They now read only what they need.
- **The SDK's background work no longer grows with the age of the install.** Sent events' files were
  deleted but their folders were not, so every session left empty folders behind, and the SDK walked all
  of them several times a minute (one test install had about 7,700). Emptied folders are now removed,
  the ones earlier versions left are cleared a little at a time in the background, and the size check
  runs a full scan only when the queue may be over its limit.
- **Pages that ended when the app went to the background no longer keep their last screen in memory**
  after the next page opens.
- **On iOS 27, the glass tab bar's selected-tab highlight replays.** iOS 27 draws the selection capsule
  differently from iOS 26; the capsule replayed with no fill.
- **Certificate pinning and other authentication handlers work again with network capture on.**
  Captured requests are re-sent through the SDK's own `URLSession`, which answered every TLS and HTTP
  authentication challenge itself with the system default. The app's session delegate was never asked,
  so certificate / public-key pinning (TrustKit, Alamofire's `ServerTrustManager`, a delegate's own
  checks), client certificates and HTTP auth handlers were skipped — a request a pinned app should
  have refused was loaded. Each challenge now goes to the app's session, which answers it exactly as it
  does without the SDK.
- **A pinned session no longer reuses connections another session opened.** Captured requests from
  every `URLSession` were re-sent through one SDK session and shared its connections. The server's
  certificate is checked only when a connection is opened, so a pinned session could reuse a connection
  an unpinned session (`expo/fetch`, another SDK) had opened to the same host and skip its pin check.
  That SDK session also used the shared cookie store, URL cache and default timeouts, so an ephemeral
  session's requests went out with the shared cookies. Each app session's requests now go through a
  session of their own, built from that session's configuration: connections, cookies, cache,
  timeouts and TLS settings are the app session's, as without the SDK.

## [2.1.0] - 2026-11-02

### Added
- **Page titles: `Noibu.shared.trackNavigation(screenName:attributes:title:)`.** An optional `title` is
  what Noibu shows for the page (e.g. the product's name on a product page); without one, the screen
  name is the title. Existing calls keep working.
- **Device language** is reported with every page.

### Fixed
- **Taps replay on the element that was tapped**, not on the page as a whole.
- **Drags replay as finger movement**, so a scroll or swipe shows where the finger went.
- **Nothing lingers on screen after a scroll.** Once a screen had scrolled, anything that disappeared
  while still in view stayed drawn in the replay: the text cursor at every position it had been, a
  closed menu or picker, a dismissed message. It now leaves the replay when it leaves the screen.
- **An empty text field's placeholder replays once**, in its placeholder color — it appeared twice,
  slightly offset (SwiftUI and UIKit).
- **Replays of complex screens play reliably** in every browser (element ids now fit what a browser can
  hold exactly).

## [2.0.1] - 2026-10-28

### Fixed
- **SwiftUI tab bars are pinned in page analysis on real devices.** SwiftUI only exposes a bar's
  `.isTabBar` trait while an accessibility client is running, so on most devices a custom bar (for
  example one placed with `.safeAreaInset(edge: .bottom)`) was not recognised, and page analysis scrolled
  it away with the page instead of pinning it to the bottom of the snapshot. The SDK now also recognises
  the bar by its shape. Nothing to configure.

## [2.0.0] - 2026-10-26

### BREAKING
- **Pages now come exclusively from `trackNavigation` calls.** Automatic screen and WebView route
  detection is removed: no view controller, SwiftUI view or webview navigation opens a page.
- **One navigation API: `Noibu.shared.trackNavigation(screenName:attributes:)`.** Call it from every
  screen (`viewDidAppear`, SwiftUI `.onAppear`), including when Back reveals it.
- **Automatic page reporting removed.** The SDK no longer opens a page per appearing view controller
  (`NoibuConfig.autoTrackNavigation` is gone). Apps that relied on automatic tracking must now call
  `trackNavigation` on every page.
- **WebViews open no pages.** A navigation inside a tracked webview no longer opens a page visit named
  after its URL; its replay, clicks, errors and requests land on the current page. Report web steps with
  `trackNavigation` (see [Web steps as pages](README.md#web-steps-as-pages)).
- **Deprecated APIs removed:** `didNavigate(pageName:)`, SwiftUI `.trackView(name:)` and the no-op
  tap annotations (SwiftUI `.trackTapAction(name:)`, UIKit `trackTapAction(name:)` /
  `noibuTrackTapAction(name:)`).
- **Unnamed or blank calls report nothing.** A blank `screenName` opens no page.
- **Pages without a `trackNavigation` call.** On a fresh start (no previous screen), events land on a
  `view/<uuid>` placeholder that the first screen takes over (within 2 s, or before any replay frame);
  on a return from background, a relaunch or a new session, the next page copies the previous screen's
  name, group and attributes; an app that never calls it gets `view/<uuid>` pages. See
  [What happens without a call](README.md#what-happens-without-a-call).

See [Migrating from 1.x](README.md#migrating-from-1x).

### Added
- **Screen names and attributes.** `trackNavigation(screenName:attributes:)` reports a page by its
  template name (`Product Detail`, `Cart`), which is also its page group, with per-visit `attributes`
  (`productId`); the same name with different attributes is a new visit.
- **`pageType` attribute.** A standard type (`NoibuPageType` constants, any case) is the page group
  instead of the screen name. Reserved names (`None`, `Page Check`, `Exit`…) are never sent as a group.
- **Page groups** in page analysis: every page is grouped by its screen name or `pageType`.
- **`onRouteChange` on `NoibuWebViewTracking.enable`.** Called with the route's `path?query` each time the
  page inside a tracked WebView moves to a different route, so the app can report web steps with
  `trackNavigation` (see [Web steps as pages](README.md#web-steps-as-pages)). The document the webview
  loads first is not passed to it: the hosting screen reports that one with its own `path`.

### Changed
- `beginNavigationTransition()` is internal to the React Native bridge and no longer public API.

### Removed
- `NoibuConfig.autoTrackNavigation` and the automatic page per appearing view controller.
- `didNavigate(pageName:)`, `.trackView(name:)`, `trackTapAction(name:)` (SwiftUI and UIKit),
  `noibuTrackTapAction(name:)`.

### Fixed
- **UIKit views inside SwiftUI replay.** A `UIViewRepresentable` (a label, a Lottie view, a frame
  animation) and a `TabView`'s tab bar were never walked; they now are, in paint order.
- **A SwiftUI screen sliding over another stays opaque.** Its background, and the other screen's
  content outside any scroll view, kept their paint order; a scroll view's content is only what is
  inside it, and a moving fill keeps one node instead of a new one per frame.
- **Animated splash content replays.** A `UIImageView` frame animation (`animationImages`) shows its
  current frame, and a view drawn only by its layers (a `CAShapeLayer`, Lottie) is rasterized while it
  animates, within the existing per-view cap.
- **A screen sliding over another replays as a slide, not a scroll.** Children moving together under a
  node that cannot scroll (an inner navigation the app does not report, a pager) were read as that node
  scrolling: the screen sliding out was kept as an off-screen ghost and the move replayed as a scroll.
  Only a node the walker marks scrollable scrolls now, and rows a pixel apart from float rounding no
  longer make a list's scroll frame read as none.
- **Sessions end after 29 minutes without input.** A page visit stayed open for as long as the process
  lived when the app was never told it went to the background (launched straight into it, or
  suspended before the lifecycle callback ran), so a visit hours later continued it. Now, as on the
  web, 29 minutes with no tap, scroll, keystroke or navigation ends the session and seals its pages;
  the next input starts a new session on a new page visit. Animations and network traffic don't count
  as activity.
- **Replay survives a crash or a kill.** The server stores a screen's replay only when its
  connection closes; a long screen's connection is now checkpointed every 2 minutes, so a process that
  dies with it open loses at most the last 2 minutes instead of the whole screen.
- **The first replay frame of a screen is always its snapshot**, also when a tap opens the screen.
- **Visits stay in order after a quick background.** A request begun on one screen and answered after
  the app left it was filed to the next visit with its start time, so that visit started before the
  one it followed and the two traded places (and referrers) in the timeline.
- **Changes that don't move anything now reach the replay.** A label whose text or colour changes in
  place (an auto-advancing banner), an image swap, or a fade or hide was skipped until the next tap,
  because capture only re-walked the screen when a frame or scroll offset moved.
- **iOS 27 scene-based apps seal the page on background.** Core now observes UIScene as well as
  UIApplication lifecycle notifications, and treats a launch straight into the background as one.

## [1.2.1]

### Fixed
- **Image-heavy screens no longer freeze while Noibu records.** Every image the capture had not seen was
  redrawn at its full size, PNG-encoded and hashed on the main thread, and a recycled list cell counted as
  unseen — so a grid of product photos (a FlashList of `expo-image` cards, a `UICollectionView`) stopped
  drawing for close to a second on landing and after every fling. Images are now drawn and encoded off the
  main thread, at the size they are shown (at most 2x), photos as JPEG; the same photo is captured once
  however often a cell shows it again. Nothing to configure.

## [1.2.0]

### Added
- **Custom tab bars in page analysis.** A view carrying the `.tabBar` accessibility trait (a
  `UITabBar`, a React Native `accessibilityRole="tablist"`, or your own bar with
  `accessibilityTraits.insert(.tabBar)`) is the page's bottom bar. In SwiftUI, put
  `.accessibilityElement(children: .contain).accessibilityAddTraits(.isTabBar)` on a hand-rolled bar;
  a `TabView` needs nothing. Scroll views are marked by intent (`alwaysBounceVertical`, tables) as
  well as by content size.

### Fixed
- **React Native text replays on the old architecture.** An old-architecture `RCTTextView` keeps its
  string only in a private text storage, with no `attributedText` to read, so every `<Text>` of such an
  app replayed as an empty box: labels, prices, buttons and tab titles. It is now read, with its font,
  colour, line height and decoration.
- **React Native borders replay in their own style on the old architecture.** The border style was read
  one step off React Native's enum, so every solid border replayed dotted, and a dotted one dashed.
- **No crash on a screen with a view whose frame isn't finite.** A view laid out with `CGRect.infinite`
  or a NaN size — OneTrust's Preference Center has one — stopped the app as soon as the screen opened,
  in the capture's change check. Such a value now reads as 0 there and in every other geometry the
  SDK records, and a finite one too large to convert (a text box, corner radius or line height past
  the integer range, a gradient stop that is NaN) is clamped instead of crashing.
- **Page analysis: each visit names the screen it came from.** The referrer is recorded when the page
  opens, so a visit whose predecessor had already been sent no longer arrives without one.
- **Page analysis: a tap on empty space no longer lights up the whole page.** A tap between rows, on a
  large unlabelled container, keys to the nearest content-sized element instead of a page-sized one.
- **No blank page visit at launch.** Work that runs before the first screen names itself (a network
  call at startup) no longer opens a visit of its own; the first screen adopts it.
- **Page analysis: taps land on the element under the finger after a scroll.** A reused accessibility
  read follows the scroll, and elements scrolled into view are added.
- **No junk page visit on backgrounding.** The app-switcher snapshot no longer opens a one-frame visit.
- **Grayscale and dark-mode backgrounds replay.** `.white`, `.black` and `.gray` fills and a dark
  page's black background are kept, and UIKit text uses its resolved dynamic colour.
- **Page analysis: click selectors are resolved at the tap.** The tapped element is looked up when the finger lifts, against what is on screen then, instead of when the pipeline drains seconds later — a tap followed by a scroll was attributed to whatever had moved under that point.
- **Page analysis: scroll and tab-bar markers follow the screen.** A list that only becomes scrollable once its content loads, or a bar that settles into place after a transition, is re-marked instead of keeping the state of the first frame; nested Material bars pin once. A node's
  selector class follows its key as siblings come and go, so a click always finds its element.

## [1.1.3]

### Fixed
- **App Store uploads no longer fail with ITMS-90208 on Swift Package Manager installs.** Xcode
  copied an empty `NoibuSessionReplay.framework` into the app, built for the app's own minimum iOS
  version, so any app with a minimum other than iOS 14.0 was rejected at upload ("does not support
  the minimum OS Version specified in the Info.plist"). The SDK is now linked straight into the app;
  only `coreKit.framework` is embedded. A build phase you added to delete the empty framework can be
  removed. CocoaPods installs were not affected.
- **Replay processing stays light however much of a screen changes.** Its per-capture work is now
  proportional to the screen; a large part of a screen disappearing and coming back used to cost
  time that grew with the square of its size. Nothing to configure.
- **SwiftUI colours replay at their real shade.** Resolved SwiftUI colours were read as linear light,
  so every mid-tone replayed noticeably darker than the app drew it.
- **Bundled fonts replay in the right face and weight.** SwiftUI text now uploads its bundled font as
  UIKit text does; each bundled weight is its own face, so Medium and Bold no longer replay as one
  file; text set in a bundled font keeps the position it has on screen instead of sitting a few points
  low; and the weight sent is the face's own (Medium was replayed as Regular or Bold).
- **Shadows and letter spacing replay.** A layer's `shadow*` on a UIKit view, and kerning and tracking
  on UIKit, SwiftUI and React Native text, were dropped.
- **React Native views on the new architecture keep their borders, corners, shadows and gradients.**
  Fabric draws a border, a `boxShadow` and a `backgroundImage` gradient into its own sublayers; they
  replayed as plain square boxes. `opacity` on a layout `View` that paints nothing now fades the views
  under it, as it does on screen.
- **Views inside a bordered view sit where they are drawn.** Every child of a view with a border was
  replayed shifted in by the border's width.
- **Fonts are on the first frame of a screen.** A screen whose font finished uploading after its first
  capture replayed in a fallback font for the whole visit.
- **Webview HTTP calls are reported with absolute URLs.** A page's fetch or XHR to a relative URL
  was reported as written, and the backend dropped the whole session it could not parse.

## [1.1.2]

### Fixed
- **Builds again with Xcode 26.** `1.1.1` was built with Xcode 27, so Xcode 26 could not read its
  Swift interface (`expected type` / `expected '{' in extension`) and it required iOS 15. This
  release is the same code as `1.1.1` built with Xcode 26.0.1: it builds with Xcode 26 and supports
  iOS 14 again.

## [1.1.1]

### Fixed
- **No more 100% CPU, crash or crash loop on SwiftUI screens that nest a background in a same-size
  background.** Layer ids came from geometry alone, so a view filling a same-size view with a
  background (a card and its content) took its parent's id and became its own parent. The replay
  differ then looped forever on a background thread — a core pinned at 100%, the device heating up
  until iOS killed the app — or, with that view on a screen's first frame, overflowed its stack and
  crashed the app, again on every launch while that frame waited on disk. Ids are now unique within
  each capture, and the replay core repairs any tree with a repeated id or a parent cycle before
  diffing it, so an app already caught in that loop recovers on update, with its data intact.
- **SwiftUI replays no longer come out blank or missing layers** where repeated ids confused the
  player, such as a home screen whose sections nest backgrounds.

## [1.1.0]

### Added
- **`track(name:data:)` — ecommerce and custom events.** The counterpart of NoibuJS's
  `track(name, payload)`: report a standard ecommerce event (`product_viewed`,
  `product_added_to_cart`, `cart_viewed`, `checkout_started`, `checkout_completed`, …) or any custom
  event with a JSON payload, and it appears on the session's timeline and in Explorations exactly as
  the web event does. Standard payloads are checked against the shared ecommerce schema (unknown
  properties are dropped, type mismatches rejected); a custom payload only has to be a JSON object.
  Event names are capped at 500 characters and payloads at 10,000 characters serialized — the
  payload cap also applies to standard events, which web leaves to its schema — and up to 500 events
  are kept per page visit. Nothing is thrown: the call answers a `NoibuTrackResult` with `success`
  and the validation `errors`, in the same words as web. `track(name:dataJson:)` takes an
  already-encoded payload.
  Called off the main thread, `track` is ordered behind a `didNavigate` already on its way there,
  so an event tracked as a screen appears lands on that screen's page visit.
  Events tracked between `sealCurrentPageReplay` and the boundary that follows it are held by the
  core and attributed to the page the boundary opens (the Android Compose add-on's transition
  pattern); no iOS caller uses that pattern today.

### Fixed
- **Capture no longer crashes on iOS 26 when a screen shows a tab bar.** The Liquid Glass tab bar
  reports an infinite corner radius for its capsule layers, and the replay walkers converted layer
  geometry to integers with Swift's checked `Int32(_:)`, which traps on a non-finite value — the app
  died on the first capture of any `UITabBar` or SwiftUI `TabView` screen. Every layer-derived
  conversion now treats a non-finite radius or frame as zero and clamps the rest. Nothing changes in
  an app and there is nothing to configure.

## [1.0.1]

### Fixed
- **Sessions are now attributed to the SDK that recorded them.** Every session reported an internal
  build number rather than the SDK and version installed in your app, so a session recorded by this
  SDK could not be told apart from one recorded by another Noibu mobile SDK, or by an earlier release
  of this one. A session now reports this SDK and its version. Nothing changes in an app and there is
  nothing to configure; what is captured is unchanged.

## [1.0.0]

### Fixed
- **Web content inside a wrapped webview now appears in replay.** A `WKWebView` you add to a screen
  yourself was always captured, but one nested inside a container view — the shape React Native's
  WebView component uses — replayed as an empty area. Everything else about those screens was
  recorded normally: the page visit, the native UI around the webview, and its network requests. You
  enable tracking exactly as before; nothing to change in an app.

## [1.0.0-rc.3]

Everything since `1.0.0-alpha06`, including what first shipped in the `1.0.0-rc.1` and `1.0.0-rc.2`
prereleases — published without release notes of their own, so their contents are folded in here.

### Fixed
- **The published XCFramework now exposes its API to Objective-C.** The framework shipped a stub
  umbrella header and no generated `NoibuSessionReplay-Swift.h`, so an Objective-C consumer could
  `@import NoibuSessionReplay;` and see nothing at all — any `.m`/`.mm` file referencing, say,
  `NoibuHTTPInterceptor` failed to compile against the released pod. Swift consumers were unaffected.
  The header now ships per slice, declared as the `NoibuSessionReplay.Swift` submodule.
- The framework's module map no longer declares `DatadogCore`, `DatadogInternal`, `DatadogRUM` or
  `DatadogSessionReplay`. There is no Datadog dependency in this build; the declarations were left
  over from the fork era.

### Added
- `addError` is capped at 500 errors per page visit. A component stuck in an error loop, or a
  tracked webview whose page throws on every interaction, wrote one event per throw for the whole
  life of the screen. The cap resets on every page visit — including the ones the SDK opens itself
  after a background return, a relaunch or a session rotation.
- GraphQL errors are now detected on successful responses. A GraphQL server answers a failed
  operation with `200 OK` and an `errors` array, so a declined payment looked like a successful
  request. Core parses the captured response body of a 2xx GraphQL request (JSON at a `graphql`
  URL, or `application/graphql`) and reports one `gql` error event per entry, with the message,
  locations, path and extensions.
- `NoibuHTTPInterceptor.installNetworkInstrumentation(on:)` — adds Noibu's HTTP capture to a
  `URLSessionConfiguration` you build yourself. `URLProtocol.registerClass` (what `initialize`
  does) only reaches `URLSession.shared`, so any session with its own configuration — React
  Native's networking, Alamofire, … — was silently uncaptured. Callable before `initialize` (a
  session is built once and cached, and React Native builds its own on the app's first request):
  the protocol goes in unconditionally and `NoibuURLProtocol` stays inert until capture is up.
  Android analog: `installNetworkInstrumentation()` on an OkHttp builder.
- Capture switches on `NoibuConfig` — `trackTouches`, `trackKeyboard`, `trackNetwork`,
  `trackWebViews`, `trackErrors` (all default `true`). The config surface now mirrors Android's
  `SessionReplayConfig` field for field, so the React Native and Flutter shims map one config onto
  both platforms. `trackWebViews: false` makes `NoibuWebViewTracking.enable` a no-op.
- Configurable diagnostic logging via `NoibuConfig.logLevel`. Logging is **off by default**;
  set `.info` to surface integration-debugging diagnostics in the Xcode console / Console.app
  (filter `NB>`). See [Diagnostic Logging](README.md#diagnostic-logging).
- Background sync: with the `BGProcessingTask` `Info.plist` keys, data captured right before
  the app is suspended/terminated is delivered while the app is in the background. See
  [Background Sync](README.md#13-background-sync).

### Removed
- `NoibuConfig.environment`, `NoibuConfig.sampleRate` and `NoibuConfig.firstPartyHosts`. They were
  accepted and read nowhere — a `sampleRate` of `0.0` still captured every session. Drop them from
  your `NoibuConfig(...)` call; no behaviour changes.
- `NoibuConfig.ingestHost`. Where sends go is not an integration setting — a customer build always
  delivers to Noibu production — and a public field made it a supported knob that could be pointed
  anywhere. Noibu-side development redirects it in the app's debug wiring instead
  (`NOIBU_DEV_INGEST_HOST` env var or a `NoibuDevIngestHost` Info.plist key), which only a debug SDK
  build reads.

### Fixed
- The CocoaPods integration docs no longer require `use_frameworks!`. CocoaPods embeds a vendored
  dynamic xcframework under any linkage mode — measured against this pod with `:linkage => :static`
  and with no `use_frameworks!` — so the stated requirement was wrong, and following it breaks
  React Native hosts, where Hermes rules out dynamic frameworks. The `Podfile` sample also pinned a
  long-superseded `~> 0.1.0-rc.1`.
- `NoibuConfig.privacyMode` now takes effect. It was declared, defaulted and documented while being
  read by no line of the SDK, so a customer who set `.maskAll` got `.maskSensitive` behaviour and no
  error. The mode is forwarded into the KMP core and applied by the UIKit walker (React Native's text
  views included), the SwiftUI structural text reader and the SwiftUI accessibility walker, using the
  same `TextMasking` policy Android and Flutter use. `.maskSensitive` also gained PII scrubbing of
  DISPLAY text — a card number, SSN, email or phone rendered in a plain label was shipping verbatim.
  Typed input content is still never captured in any mode, `.maskAll` included. Note that SwiftUI
  views the structural reader can't read are rasterized, and text in those pixels is not redacted.
- Line height is captured. UIKit and React Native both carry it on the attributed string's
  `NSParagraphStyle`, which the walk never read and `NodeStyle` has no field for, so replay fell back
  to CSS `normal` (roughly 1.2x the font size): a paragraph styled looser replayed cramped and one
  styled tighter lost its last line to the box's clip. It now ships as a `line-height` CSS override,
  on both React Native architectures.
- Underlined and struck-through text is captured. UIKit and React Native both carry
  `textDecorationLine` as an `NSAttributedString` attribute, which the walk never read and
  `NodeStyle` has no field for, so a struck-out original price beside a sale price replayed as a
  second live price and an underlined link replayed as plain text. The decoration now ships as a
  `text-decoration` CSS override, on both React Native architectures.
- React Native borders are captured in replay. `RCTView` writes `CALayer.borderWidth` only when the
  border is uniform, solid AND the view clips — otherwise it renders the border into a layer image,
  so the layer reports none at all. The walk read only the layer, so an outlined card, a list
  separator's `borderBottomWidth`, an input underline or a tab indicator replayed with no border
  whatsoever. React Native's own props are now read (a logical `start`/`end` edge wins over the
  physical one, swapped under RTL, then the `borderWidth`/`borderColor` shorthand) and a per-edge or
  dashed border ships as `border-width`/`border-color`/`border-style` CSS. A sub-point width
  (`StyleSheet.hairlineWidth`) floors at 1px rather than rounding away. Old architecture only — under
  Fabric the props live in C++ and are unreadable from the walk.
- A `UISlider` is captured in replay. Its track and thumb are drawn by private UIKit subviews
  carrying no text, image or background, so the walk elided the whole control as a structural
  wrapper and reparented its internals to the window — a slider (React Native's
  `@react-native-community/slider`) replayed as loose fragments with no node to resolve as a click
  target. It is now rasterized like a `UISwitch`, so the replayed slider follows its value.
- A `UIActivityIndicatorView` is captured in replay. Its spinner is drawn by private UIKit subviews
  carrying no text, image or background, so the walk elided the whole control as a structural
  wrapper and a loading screen (React Native's `<ActivityIndicator>`) showed no sign the app was
  waiting. It is now rasterized like a `UISwitch`, and frozen at its first raster — its rotation
  carries no information, and every accepted change stages and uploads a separate asset.
- A `UISwitch` is captured in replay. Its track and thumb are drawn by private UIKit subviews that
  carry no text, image or background, so the walk elided the whole control as a structural wrapper
  and every toggle (React Native's `<Switch>`) was missing from the session. It is now rasterized
  the way a react-native-svg root already is — the ref follows the drawn content, so the replayed
  toggle shows its on/off state — and its internals are no longer walked over the image.
- Alerts and other overlay windows are captured, and no longer replace the screen behind them.
  Capture walked the key window only, so a `UIAlertController` in its own window (React Native's
  `Alert`, and most toast/banner libraries) either replaced the whole app screen in replay once it
  became key, or was missing entirely. The active scene's visible windows are now walked
  lowest-level first, with the overlays nested under the app window's node, and the capturer's
  change-detection fingerprint covers them so an alert opening over a static screen isn't skipped.
- A react-native-svg view is rasterized only when what it draws changes. Every capture walk rendered
  each `RNSVGSvgView` on screen at full resolution and PNG-encoded it on the main thread, then
  re-staged identical bytes as an asset. A 64px fingerprint raster now gates the full render, and
  accepted changes are bounded at 30 per view (matching Android) so an animating vector can't ship
  one asset per capture.
- `didNavigate` is now safe to call from any thread. The page rotation reads the snapshot capturer's
  main-thread state and runs `evaluateJavaScript` on every tracked webview, so calling it off the
  main thread — which the React Native bridge does, since RN dispatches module methods on its own
  serial queue — raced the replay capture and touched WebKit off-main. It hops to the main thread
  first, the way Android's `navigateTo` already did.
- HTTP redirects follow the app's policy again, and each hop is captured. `NoibuURLProtocol`
  forwards intercepted requests on its own session, which followed every 3xx silently — so a
  session delegate's `willPerformHTTPRedirection` never ran (React Native rebuilds the next
  request's headers from the cookie jar on every hop, which means the original request's headers
  were carried to the redirect target instead of being dropped), and the whole chain collapsed into
  one `Network` event carrying the first URL with the last status. The redirect is now handed to
  the URL Loading System, which re-issues the new request under the app's policy — captured on its
  own, since the re-issued request no longer carries capture's already-handled marker.
- WebView capture no longer records what the user types in the page. The injected rrweb recorder ran
  with the library's default input masking, which covers `<input type="password">` only, so a webview
  checkout shipped the card number, email and address into replay — while the native walkers have
  always masked a text field (they ship its placeholder, never its content). Every input value is now
  masked, and a click on a text field no longer reports that field's value as the click label (it fell
  back to `.value`, which is a custom control's visible caption but a field's typed text — wrappers
  such as `ion-input` nest a real `<input>` and leaked the same way). Buttons keep their caption.
- HTTP responses are streamed to the app instead of being buffered whole. `NoibuURLProtocol`
  forwarded each request on a task with a completion handler, which accumulates the entire response
  in memory and hands the app every byte at once at the end — so a large download (a file, an image,
  a paginated API response) was held in memory in full by capture, `URLSession` progress and
  incremental delivery arrived only on completion, and a `downloadTask` lost its stream-to-disk
  behaviour. Capture now forwards response, data and completion as they arrive and keeps only a
  64 KB-capped copy of the body, while still reporting the response's true size.
- Cancelled HTTP requests are now cancelled. `NoibuURLProtocol` forwards each intercepted request
  on its own `URLSession` task but never cancelled it in `stopLoading()`, so a request the app
  aborted (`AbortController`, a task cancelled on screen dismissal) kept downloading its response
  into memory for the rest of its life, and the completion handler then messaged a client the URL
  Loading System had already torn down — which it forbids. The forwarded task is cancelled on stop
  and nothing is forwarded to the client afterwards.
- Oversized HTTP responses are no longer silently dropped, and the capture cap is now 64 KB
  (was 256 KB, matching Android). A body over the cap used to be cut at a byte offset, which
  splits a multi-byte codepoint whenever one straddles the boundary — the UTF-8 decode then failed
  and the whole payload vanished from the event. An oversized body is now reported as
  `[Body too large: N bytes]`, the same marker the request path already used. Response capture also
  honours the `Content-Type` allowlist Android has always applied, so binary responses are no
  longer read as text.
- Stack frames are parsed more accurately. The frame parser now uses the pattern the JavaScript SDKs
  use; Swift crash frames are unchanged, and a leading message line is no longer turned into a bogus
  frame when it happens to contain a parenthesis. JavaScript stacks — those a `WKWebView` or a
  cross-platform shim reports — were the ones actually broken before, losing the file and line of
  every anonymous frame.
- Captured HTTP payloads and header values are now PII-redacted before they are cached or uploaded.
  `NoibuURLProtocol` captures request/response bodies verbatim, so a login or checkout POST carried
  the plaintext password and card number. Core scrubs values under sensitive keys and card / email
  / SSN / SIN / phone patterns at the raw-cache boundary.
- Opening a page visit is now atomic. Events arrive on whatever thread produced them (the URL
  protocol's delegate queue for network, the main thread for replay and taps, a shim's JS/platform
  thread for custom errors), and the page open below was a read-modify-write spanning two lock
  acquisitions — so concurrent callers could each mint a page for the same screen.
- Returning from the background no longer records into a closed page visit. Backgrounding finalizes
  every open page so it can flush, and a relaunch finds the previous run's page in the same state,
  but that page stayed *current* — so everything captured after the app resumed was filed under a
  page visit that had already been processed and sent, and after a session rotation the new
  session's events landed in the previous session's page. A finalized page now yields to a
  successor, which keeps the screen's name.
- The first `didNavigate(pageName:)` no longer leaves an extra `view/<uuid>` page visit behind.
  Capture opens a nameless page as soon as the first event lands; a host that names its opening
  screen a moment later (React Native and Flutter do, once their async init resolves) split off it,
  shipping that placeholder as its own page visit. The first page name now adopts it instead.
- A React Native `<TextInput>` no longer leaks what the user typed. On the old architecture RN wraps
  the field in a plain `UIView` that re-exposes the typed value as its own `attributedText`, which
  the walker read as display text — past the `UITextField` masking. Such a wrapper now defers to the
  field it wraps (placeholder, or `***`). An editable `UITextView` and an unlabelled filled field
  likewise emit `***` instead of their content (previously the text view emitted nothing at all, so
  the box vanished from the replay as the user typed).
- Replay now captures a view's border (uniform `layer.borderWidth` / `layer.borderColor`), and a
  view whose only paint IS that border — an outlined card, a divider, a bordered text field — is no
  longer dropped from the replay as an empty layout wrapper.
- Custom attributes are no longer lost after a session rotation. The 10-attribute budget and the
  no-duplicate-names rule are documented as per session, but they only reset on SDK shutdown — so
  once the SDK rotated to a new session (a background stay of 15+ minutes), an app re-sending its
  customer id had it dropped as a duplicate and the new session carried no attributes at all.
- Session replay video now aligns with the session timeline — taps, keyboard input, and
  navigation appear at the same moment in the replay as on the timeline.
- Replay video is attributed to the correct screen during rapid navigation between pages.
- Single-page sessions (no navigation) now reliably deliver session replay and events.

## [1.0.0-alpha06]

Initial public alpha.

- Session replay capture.
- RUM events: taps, navigation, and errors.
- Network monitoring.
- WebView capture.
- Custom attributes and custom errors.
- Privacy modes: `.maskAll`, `.maskSensitive`, `.allowAll`.
