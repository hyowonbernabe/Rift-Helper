# In-Client Overlay UI for Rift Helper: Research Report

Research date: July 2026. Read-only research, no code changed. Assembled from a fan-out
web-research pass (33 sources, 80 extracted claims, adversarial verification). Claims that
survived verification are stated plainly; claims that failed verification are corrected or
flagged. Anything unverifiable is marked.

Note on sourcing: OP.GG and Blitz are closed-source. No source publishes their exact Win32
window code. Where this report describes "how it works," it is the documented general
technique plus what each vendor states, not decompiled proof. Flags are called out inline.

---

## TL;DR

- Blitz overlays League through **Overwolf**, the Riot-tolerated overlay platform. Overwolf
  (not Blitz) owns the overlay mechanism: interactive HTML/JS windows in "Standard Mode" that
  are clickable without stealing focus from the game. The SDK hides the underlying Win32/
  injection details.
- OP.GG Desktop is an **Electron app (~84 MB) shipped through the Overwolf appstore**. It very
  likely runs on Overwolf's Electron fork (`ow-electron`), meaning its overlay is also
  Overwolf-powered. This is the single contested point in the research (see flags).
- There is **no official Riot overlay API**. The client is CEF/Chromium with an internal
  plugin system (RCP), but the only third-party way into that is unofficial client mods like
  Pengu Loader, which carry ban risk. The sanctioned surface is exactly what Rift Helper
  already uses: LCU REST + WebSocket.
- **Java can build the overlay** (per-pixel-alpha, always-on-top, tracking the client) but has
  **no native click-through**. That one missing piece must be added via JNA by toggling
  `WS_EX_TRANSPARENT` on the AWT window's HWND. Everything else is standard Swing + the JNA/
  user32 plumbing Rift Helper already has.
- **Anti-cheat verdict:** an external, user-mode overlay window that only reads LCU and messages
  its own window (no injection, no game-process hooks, no memory reading) is in the same
  tolerated category as Rift Helper today and Mobalytics. Vanguard targets injection and memory
  reading, not always-on-top windows. Three real policy flags apply (UI look-alike ban, scout
  tab / name anonymization, automation), detailed below.
- **Recommendation:** build the overlay in Java as a borderless always-on-top companion window
  driven by the existing app, click-through via JNA. Do not adopt Overwolf (full rewrite +
  Riot/Overwolf gatekeeping + loses the self-contained exe). Do not overlay the in-game surface.

---

## (a) OP.GG Desktop: overlay mechanism

What is verified:

- OP.GG Desktop is distributed as an **Electron application (~84.0 MB)** and is listed on the
  Overwolf appstore. [overwolf.com/app/opgg-electron-app]
- The appstore listing was last updated **Nov 18, 2023 (v1.2.2)**, so it reflects nothing about
  2026 Vanguard or overlay changes. [overwolf.com/app/opgg-electron-app]
- OP.GG Desktop **does provide an in-game overlay** (CS/gold comparison, per-level skill-up
  recommendations), so it overlays the in-game surface, not only champ select. [overwolf.com/app/opgg-electron-app]

What was claimed but **failed verification** (corrected):

- Claim: "OP.GG is standalone and does not depend on/bundle the Overwolf runtime." **Refuted,
  high confidence.** The listing only supports "does not require installing the separate
  Overwolf *client*." Multiple verifiers pointed to Overwolf's `ow-electron` docs: `ow-electron`
  is a fork of Electron bundling Overwolf's overlay runtime and APIs. The most-supported reading
  is that **OP.GG Desktop is built on Overwolf-Electron and its overlay is Overwolf-powered**,
  even though no separate Overwolf client install is needed. [dev.overwolf.com/ow-electron/getting-started/overview/]

FLAG (could not fully verify): OP.GG is closed-source. Whether it uses `ow-electron` vs vanilla
Electron with a bespoke Win32 overlay is inferred, not proven. The evidence leans Overwolf, and a
2026 comparison article frames OP.GG within the Overwolf ecosystem, but treat this as "likely,
not certain." [buildzcrank.com/en/blog/lol-companion-app-without-overwolf/]

Practical takeaway: OP.GG's reliability ("just works") is most plausibly *because* it rides
Overwolf's overlay runtime, which handles tracking/click-through/focus for it, rather than a
hand-rolled Win32 tracking window.

---

## (b) Blitz: overlay mechanism (Overwolf)

What is verified:

- Blitz ships its League overlay **through the Overwolf platform**, alongside other established
  LoL companion apps (Porofessor.gg, Mobalytics). [overwolf.com/browse-by-game/league-of-legends]
- Blitz's own support article reassures users it keeps working under Vanguard, on the basis of
  **ToS compliance**, and contains **no technical detail** on how the overlay renders (no mention
  of Win32 layering, injection, or memory reading). [support.blitz.gg article 8744136175375]

What was claimed but **failed verification** (corrected):

- Claim: "Blitz is developed in collaboration with Riot Games." **Refuted, medium confidence.**
  The only source is Blitz's own support page, and the wording is "developed in collaboration
  with game developers *such as* Riot Games", weasel-worded marketing, not a sanctioning. Riot's
  own Vanguard FAQ states there is "absolutely no allow list... no secret handshakes."
  [riotgames.com/en/DevRel/vanguard-faq] A Riot product lead is on record that third-party
  overlays are permitted by policy, not by private arrangement. [pcgamesn.com/league-of-legends/lol-blitz-plugins]

So Blitz's mechanism *is* the Overwolf mechanism, described next.

### The Overwolf mechanism (the real answer for both products)

- Overwolf is a **sanctioned platform/SDK** for in-game overlay apps written in web tech
  (HTML/JS), running on Overwolf's own runtime via two frameworks: **Overwolf Native**
  (100% JS) or **Overwolf Electron** (`ow-electron`). It supports ~1,500 games including LoL.
  [overwolf.com/creators/build-an-app/, dev.overwolf.com]
- For League (mouse enabled during play), Overwolf uses **Standard Mode**: it renders
  **interactive overlay windows on top of the game that the user can click, without stealing
  keyboard/mouse focus** from the underlying game. Click-through and focus are handled by the
  SDK. [dev.overwolf.com/ow-electron/guides/product-guidelines/app-screen-behavior/in-game-overlays/]
- **Exclusive Mode** (hotkey-toggled, semi-transparent, input-blocking) is for mouse-disabled
  games like CS2/Fortnite, **not** LoL. [dev.overwolf.com/.../in-game-overlays/]
- Overwolf's docs **do not disclose** the underlying Win32/injection technique and do not mention
  Vanguard compatibility. [dev.overwolf.com/.../in-game-overlays/]

Overwolf constraints (the cost of the sanctioned path):

- Must be an **Overwolf app** on their runtime; not a generic Java/Swing app. [dev.overwolf.com]
- **Per-app Riot approval is required** even inside Overwolf; Overwolf mandates a "not endorsed
  by Riot Games" disclaimer. [dev.overwolf.com/ow-native/guides/game-compliance/riot-games/]
- **Content limits** for LoL overlays: no enemy ability/ultimate cooldown timers, no power-spike
  (e.g. level-6) alerts; champ select must **anonymize non-party summoner names** ("Ally 1",
  etc.), real names only from the loading screen onward. [dev.overwolf.com/ow-native/guides/game-compliance/riot-games/]
- **Monetization rules:** paid apps must ship a functional free version; ads pre-approved.
  [support.riotgames.com/en-us/riot/events/third-party-applications]
- "Overwolf won't get you banned" is **Overwolf's own marketing**, scoped to official-Appstore
  apps, not a Riot guarantee. It is conditional: NetEase banned the Overwolf app Blitz.gg as
  cheating in Marvel Rivals. [support.overwolf.com/.../overwolf-won-t-get-you-banned, pcgamesn.com/.../lol-blitz-plugins]

---

## The raw Win32 mechanism (for a bespoke, non-Overwolf overlay)

This is the technique set a from-scratch overlay (or Rift Helper's Java+JNA overlay) would use.
All verified against Microsoft/Win32 sources.

- **Transparent + fully click-through window:** combine `WS_EX_LAYERED` + `WS_EX_TRANSPARENT`
  extended styles. Visible, passes all mouse input to windows below. [codeproject.com Transparent-Click-Through-Forms]
- **Caveat:** `WS_EX_TRANSPARENT` makes the *entire* window click-through and **suppresses
  `WM_NCHITTEST`**, so it cannot by itself do per-region "clickable here, transparent there."
  [learn.microsoft.com Q&A directcomposition-click-through]
- **Selective clickable vs pass-through**, three documented approaches:
  1. **Dynamically toggle** `WS_EX_TRANSPARENT` on/off based on cursor position (transparent
     when the cursor is over empty area, interactive when over a control). Most common for mixed
     overlays.
  2. **Color-key** via `SetLayeredWindowAttributes(..., LWA_COLORKEY)`: clicks on the chosen
     transparency color pass through to the window below. [learn.microsoft.com setlayeredwindowattributes]
  3. **`WM_NCHITTEST` handling** returning `HTTRANSPARENT` for empty regions (works for ordinary
     layered windows; reportedly unreliable on DirectComposition-composited windows).
     [learn.microsoft.com Q&A stop-ws-ex-layered]
- **Per-pixel alpha (rounded corners, shadows, soft edges):** use `UpdateLayeredWindow`
  (`ULW_ALPHA`). This is **mutually exclusive** with `SetLayeredWindowAttributes`: once the
  latter is used, `UpdateLayeredWindow` fails until the layered style bit is cleared and re-set.
  [learn.microsoft.com setlayeredwindowattributes]
- `SetLayeredWindowAttributes` gives **whole-window opacity or color-key only, not per-pixel
  alpha**. [learn.microsoft.com setlayeredwindowattributes]
- Rich per-pixel content is typically drawn with **Direct2D + DirectComposition**.
  [medium.com Direct2D circular transparent window, learn.microsoft.com Q&A]
- **Tracking the target window:** follow the client's move/resize/focus with `SetWinEventHook`
  (or a poll loop), and mirror geometry with `SetWindowPos`. (Standard technique; not vendor-
  confirmed for OP.GG.)
- The reference implementations of this pattern are native **C++ (Win32 + Direct2D + DWM)**,
  i.e. not a managed runtime. [medium.com Direct2D article]

Note: `WS_EX_TRANSPARENT` click-through is reported **incompatible with the DWM
`DwmExtendFrameIntoClientArea` transparency approach**, so a bespoke overlay generally picks the
layered-window path, not the DWM-blur path. [codeproject.com]

---

## (c) Comparison table

| Dimension | OP.GG Desktop | Blitz | Bespoke Win32 (C++) | Rift Helper today | Proposed Java+JNA overlay |
|---|---|---|---|---|---|
| UI tech | Electron (likely `ow-electron`) | Overwolf app (HTML/JS) | Win32 + Direct2D | Swing/FlatLaf | Swing + JNA |
| Overlay engine | Overwolf runtime (likely) | Overwolf runtime | Hand-rolled layered window | None (separate window) | Hand-rolled via JNA |
| Click-through | SDK-handled | SDK-handled | `WS_EX_TRANSPARENT` toggle / color-key | n/a | JNA `WS_EX_TRANSPARENT` toggle |
| Focus-steal handling | SDK (no focus steal) | SDK (no focus steal) | manual (no-activate window) | n/a | manual (`WS_EX_NOACTIVATE`) |
| Tracks client move/resize | SDK | SDK | `SetWinEventHook`+`SetWindowPos` | n/a | poll/`SetWinEventHook`+`SetWindowPos` |
| Overlays in-game surface | Yes | Yes | Possible | No | Not recommended |
| Riot approval needed | Yes (via Overwolf) | Yes (via Overwolf) | No (external window) | No | No |
| Anti-cheat posture | Tolerated (ToS/Overwolf) | Tolerated (ToS/Overwolf) | Depends on scope | Tolerated (LCU-only) | Tolerated (external, LCU-only) |
| Reuses Rift Helper stack | n/a | n/a | No (C++) | yes | Yes |
| Effort to adopt | Full rewrite to Overwolf | Full rewrite to Overwolf | New C++ helper process | baseline | Medium (extend existing) |

---

## (d) Vanguard / Riot policy status, July 2026 (with sources)

Verified:

- **Vanguard FAQ for Third-Party Applications** (Riot DevRel): apps built on the **LCU and
  in-game APIs are "still expected to work"** under Vanguard; approved-API overlays are
  permitted; **memory-reading** external tools are explicitly broken. There is "no allow list,
  no secret handshakes." [riotgames.com/en/DevRel/vanguard-faq]
- The LCU and in-game APIs are **not officially supported** by Riot DevRel: no guarantees.
  [riotgames.com/en/DevRel/vanguard-faq]
- Separately, Riot's **"Changes to the LCU API Policy"** requires pre-release contact/approval
  and approved-endpoints-only for LCU apps, so LCU use is tolerated but **not a free-for-all**.
  (Surfaced as a verifier counter-source to an over-broad "LCU is fully in the sanctioned lane"
  claim.) [riotgames.com/en/DevRel/changes-to-the-lcu-api-policy]
- **Third-Party Applications Policy** (announced **May 29, 2025**): **bans overlays that imitate
  Riot's own UI or recreate its game design**; prohibits **real-time ability/ultimate cooldown
  trackers**; permits official-API data apps and overlays that **highlight** optimal decisions
  but do **not automate** play. [support.riotgames.com/.../third-party-applications, lolnow.gg]
- **May 2024 ban wave:** verified that Riot issued suspensions, but the accurate scope is
  **circumventing Champion Select Anonymity** (revealing summoner names Riot intentionally hid),
  not "reading lobby data" in general. Penalty was a **temporary suspension**, not a permanent
  ban. [dotesports.com lobby-reveal-extensions; verifier counter-sources gameriv.com, notagamer.net]
- **Mobalytics** overlay continues to work alongside Vanguard, framed as a result of **ToS
  compliance**, not a technical whitelist or SDK contract. No account sanctions reported.
  [mobalytics.gg/lol/guides/vanguard-and-mobalytics]

Flagged as **contested / could not resolve**:

- **Vanguard On-Demand (June 2026):** a claim that "Vanguard no longer launches at boot" was
  **refuted as overreach.** The change is **opt-in ("100% optional")**; the default still starts
  the driver at boot. When opted in, the driver loads with the game. [riotgames.com/en/news/vanguard-on-demand]
- **Is Vanguard active during champ-select/lobby only (no match)?** Unresolved. The On-Demand
  article implies the driver runs "while playing a Riot title," but Riot's **LoL Vanguard FAQ**
  counter-source states Vanguard must be active "during League of Legends gameplay and any time
  the League client is running," which points the other way. Sources conflict; verify by live
  testing. This affects *tolerance-risk framing*, not technical feasibility, since the proposed
  overlay is external/user-mode regardless.
  [support-leagueoflegends.riotgames.com/.../Riot-Vanguard-FAQ-League-of-Legends]

Bottom line on anti-cheat: Vanguard's enforcement target is injection, memory reading, and
cheats/scripts. An **external, user-mode window that reads LCU over HTTP and messages only its
own window** is not that. It sits with Mobalytics and with Rift Helper's current design.

---

## (e) Official Riot / sanctioned overlay path?

- The League client front-end is **CEF/Chromium rendering HTML5/JS**, with an internal
  **plugin architecture** (Riot Client Plugins, split FE/BE). The client exposes its backend as
  **local REST + WebSocket**, which is exactly the LCU surface Rift Helper already uses.
  [riotgames.com/en/news/architecture-league-client-update]
- That plugin model is **internal only**. There is **no official third-party embedded-overlay or
  CEF-plugin path**. [riotgames.com/en/news/architecture-league-client-update]
- **Pengu Loader** can hook the RCP plugin lifecycle from *inside* the client's CEF/JS runtime,
  but it is an **unofficial client mod**, not a Riot SDK, and its own FAQ discusses Vanguard and
  ban risk. Not a sanctioned route. [pengu.lol/runtime-api/rcp, pengu.lol/guide/faqs]
- **"League Next":** Riot has begun merging the client and game into one engine, a full
  modernization targeted around 2027. A future client overhaul could change or break any
  overlay/LCU assumptions. Plan for churn; do not build anything that depends on current client
  internals beyond documented LCU endpoints. [sheepesports.com/.../lol-riot-begins-work-on-league-next]

Conclusion: there is no official overlay API. The only sanctioned integration surface is LCU
REST + WebSocket, which Rift Helper already speaks.

---

## (f) Java feasibility: can Swing/AWT/JavaFX do this?

Verified:

- Java's public `Window` API **supports per-pixel translucency** via `setBackground(new
  Color(0,0,0,0))` on an undecorated window, gated by
  `GraphicsDevice.isWindowTranslucencySupported(PERPIXEL_TRANSLUCENT)`.
  [docs.oracle.com/javase/tutorial/uiswing/misc/trans_shaped_windows.html]
- These capabilities are **platform-dependent** (probe first; unsupported throws
  `UnsupportedOperationException`) and are **intended for undecorated windows**.
  [docs.oracle.com/.../trans_shaped_windows.html]
- They **do not work in full-screen mode** (`IllegalComponentStateException`), which is one more
  reason not to overlay the in-game full-screen surface. [docs.oracle.com/.../trans_shaped_windows.html]
- **The blocker:** Java's translucency/shaped-window API has **no facility for mouse
  click-through.** The tutorial covers visual transparency only. Corroborated by the long-
  standing bug **JDK-8055834** ("Window.setShape does not work, window fails to pass mouse events
  through"). [docs.oracle.com/.../trans_shaped_windows.html; bugs.openjdk.java.net JDK-8055834]
- **The escape hatch:** JNA can call user32 directly on the AWT window's HWND. `WindowUtils`
  (jna-platform) already does whole-window alpha via `setWindowAlpha`, and the same path can call
  `GetWindowLong`/`SetWindowLong` to add `WS_EX_LAYERED | WS_EX_TRANSPARENT` (and
  `WS_EX_NOACTIVATE`) to make regions click-through and prevent focus-steal.
  [java-native-access.github.io WindowUtils; harryjoy.me transparent-jframe-using-jna]

Verdict: **Java can do it.** Per-pixel visual transparency comes from the standard Window API;
the missing click-through and no-activate behavior are bolted on with a few JNA `SetWindowLong`
calls on the HWND, toggled by a mouse-position hit test. This is exactly the kind of user32
messaging Rift Helper already performs (it already finds the client HWND and posts
`WM_SYSCOMMAND`). No new language or runtime is required. A separate Electron/native helper is
**not necessary**.

---

## (g) Recommended architecture for Rift Helper

Constraints in play: Java 23, Swing/FlatLaf/MigLayout, JNA already wired to user32 (finds
`LeagueClientUx.exe`, posts window messages), LCU-only, no injection, anti-cheat-safe ethos,
Windows-only, self-contained jpackage exe.

### Recommended: Java borderless always-on-top companion overlay (extend the existing app)

Shape:

1. Reuse the existing HWND discovery. You already locate the client's top-level window; call
   `GetWindowRect` (JNA) to read its bounds, and `GetDpiForWindow` for scale.
2. Render Rift Helper's controls in an **undecorated, always-on-top `JWindow`/`JFrame`** with
   `setBackground(new Color(0,0,0,0))` for per-pixel alpha. Position and size it over the client
   using the bounds from step 1.
3. **Track** the client's move/resize/minimize/foreground changes. Cheapest: extend the LCU
   port-poll loop you already run. More responsive: a `SetWinEventHook` (`EVENT_OBJECT_LOCATIONCHANGE`,
   `EVENT_SYSTEM_FOREGROUND`, `EVENT_SYSTEM_MINIMIZESTART/END`) via JNA. Mirror geometry with
   `SetWindowPos`. Hide the overlay when the client is minimized or not foreground.
4. **Click-through:** default the overlay to `WS_EX_LAYERED | WS_EX_TRANSPARENT | WS_EX_NOACTIVATE`
   via `SetWindowLong`. On `mouseMoved`/timer, hit-test the cursor against your control bounds;
   when over a control, clear `WS_EX_TRANSPARENT` so that area is interactive; restore it when
   the cursor leaves. This is the standard workaround for Java's missing click-through.
5. **Z-order:** keep the overlay just above the client rather than global `HWND_TOPMOST`, or
   re-assert order on the client's foreground events, so it does not float over unrelated apps.
6. **Client restart / reopen:** you already re-discover the HWND on reconnect; on loss, hide the
   overlay and resume tracking when the window reappears.

Feasibility: **high**, because it reuses the whole existing Java + JNA stack and stays LCU-only.

Effort: **medium**, roughly 1 to 2 weeks for a solid champ-select/lobby overlay. The two fiddly
parts are (i) reliable click-through toggling and (ii) DPI + multi-monitor + borderless-client
geometry. Neither is novel; both are well-trodden.

Risks (technical): DPI/UI-scale changes and multi-monitor edge cases in geometry mirroring;
click-through toggle latency/edge cases; the client going borderless vs windowed. All
manageable, all worth an explicit test matrix.

### Not recommended: adopt Overwolf

Overwolf would give the most "just works" reliability (it is what OP.GG/Blitz lean on) and a
sanctioned status, but it costs: a **full UI rewrite** to HTML/JS or `ow-electron` off Java,
**per-app Riot approval**, appstore hosting, a "not endorsed by Riot" disclaimer, monetization/
ad rules, and content restrictions (no cooldown timers, champ-select name anonymization). It also
**abandons the self-contained exe** model. Against Rift Helper's constraints and ethos, the
trade is not worth it unless sanctioned status becomes a hard requirement.

### Not recommended: separate C++/Electron helper process

Technically clean overlay, but it adds a second language/runtime and a second process to ship and
keep in sync with the Java app, for a capability JNA already unlocks in-process. Skip it.

### Anti-cheat: hard flags to respect (independent of overlay vs separate window)

1. **Do not imitate the League client UI.** Riot policy explicitly bans look-alike overlays.
   Keep Rift Helper visually distinct (its own theme, not a client reskin).
   [support.riotgames.com/.../third-party-applications]
2. **Do not surface prohibited intel:** enemy ability/ultimate cooldown timers, power-spike
   alerts. [dev.overwolf.com/ow-native/guides/game-compliance/riot-games/,
   support.riotgames.com/.../third-party-applications]
3. **The scout / "Players" tab is the single biggest ban risk**, and it has nothing to do with
   the overlay. The May 2024 suspensions targeted apps that revealed summoner names Riot
   intentionally hides in champ select. If the scout tab exposes pre-game identities the client
   conceals, that is the risky part; review it against Champion Select Anonymity regardless of
   how the UI is drawn. [dotesports.com, gameriv.com]
4. **Automation posture.** Riot permits overlays that *highlight* decisions, not ones that
   *automate* play. Rift Helper's auto-pick/ban/accept run through the LCU and are currently
   tolerated ("LCU apps expected to work"), but automation sits closer to the line than a passive
   overlay. Putting automated controls *on* the client does not change the policy, but it raises
   visibility. [support.riotgames.com/.../third-party-applications, riotgames.com/en/DevRel/vanguard-faq]
5. **Restrict the overlay to the client (windowed) screens. Do not overlay the in-game surface.**
   In-game is where Vanguard is unambiguously active and where hooks/injection get caught; also,
   Java translucency throws in full-screen. All Rift Helper features are champ-select/lobby
   anyway. An external window messaging only itself is not injection, but the in-game surface is
   the higher-risk place to be and buys nothing here.

---

## What could not be verified (do not treat as settled)

- OP.GG's exact internals (`ow-electron` vs vanilla Electron + bespoke Win32). Closed-source; the
  research leans Overwolf-Electron but has no primary confirmation.
- Whether Vanguard is active during champ-select/lobby with no match running. Riot sources
  conflict (On-Demand article vs LoL Vanguard FAQ). Resolve by live testing.
- No source documents OP.GG's precise window-tracking code. The Win32 section is the general
  technique, not OP.GG's confirmed implementation.
- "Overwolf never bans" and "Blitz built with Riot" are vendor marketing; verification downgraded
  both. Treat Overwolf/Blitz sanctioning as "tolerated via ToS compliance," not "Riot-endorsed."

---

## Source list (33)

Win32 / native technique:
- https://learn.microsoft.com/en-us/answers/questions/1096479/how-to-stop-ws-ex-layered-causing-mouse-clicks-to
- https://learn.microsoft.com/en-au/answers/questions/2153247/directcomposition-click-through-in-transparent-are
- https://www.codeproject.com/Articles/12877/Transparent-Click-Through-Forms
- https://medium.com/@python-javascript-php-html-css/using-c-and-direct2d-to-create-a-circular-transparent-window-with-mouse-click-passthrough-035aaa7e3209
- https://www.daniweb.com/programming/software-development/threads/481856/win32-how-make-the-form-transparent-and-opacy
- https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setlayeredwindowattributes

Java / JNA feasibility:
- https://docs.oracle.com/javase/tutorial/uiswing/misc/trans_shaped_windows.html
- https://harryjoy.me/2012/08/25/transparent-jframe-using-jna/
- https://java-native-access.github.io/jna/5.7.0/javadoc/com/sun/jna/platform/WindowUtils.html
- https://coderanch.com/t/659478/java/Draw-screen-transparent-fullscreen-overlay
- https://github.com/electron/electron/issues/1335

Vanguard / Riot policy:
- https://www.riotgames.com/en/DevRel/vanguard-faq
- https://www.riotgames.com/en/news/vanguard-on-demand
- https://support.riotgames.com/en-us/riot/events/third-party-applications
- https://dotesports.com/league-of-legends/news/riot-is-now-banning-lol-players-for-using-lobby-reveal-extensions
- https://lolnow.gg/riot-cracks-down-on-overlays-in-league-of-legends-a-long-overdue-clean-up/
- https://mobalytics.gg/lol/guides/vanguard-and-mobalytics

Overwolf / Blitz / OP.GG:
- https://support.overwolf.com/support/solutions/articles/9000182312-overwolf-won-t-get-you-banned
- https://dev.overwolf.com/ow-native/guides/game-compliance/riot-games/
- https://dev.overwolf.com/ow-electron/guides/product-guidelines/app-screen-behavior/in-game-overlays/
- https://dev.overwolf.com/ow-native/guides/game-compliance/riot-in-game-ads/
- https://www.overwolf.com/creators/build-an-app/
- https://www.overwolf.com/browse-by-game/league-of-legends
- https://www.overwolf.com/app/opgg-electron-app
- https://support.blitz.gg/hc/en-us/articles/8744136175375-Will-Blitz-gg-Continue-Working-with-League-of-Legends-with-the-Introduction-of-Vanguard
- https://buildzcrank.com/en/blog/the-overwolf-question-why-it-matters/
- https://buildzcrank.com/en/blog/lol-companion-app-without-overwolf/
- https://hexgate.app/blog/hexgate-vs-blitz-vs-mobalytics/

Client architecture / plugins / future:
- https://www.riotgames.com/en/news/architecture-league-client-update
- https://pengu.lol/runtime-api/rcp
- https://pengu.lol/guide/faqs
- https://riot-api-libraries.readthedocs.io/en/latest/lcu.html
- https://www.sheepesports.com/en/all/articles/lol-riot-begins-work-on-league-next-a-complete-modernization-set-for-2027
