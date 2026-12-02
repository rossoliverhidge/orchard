---
name: orchard-ios
description: Build, run and ship iOS/SwiftUI apps from a machine without Xcode by using Orchard's Macs. Use when writing or changing Swift/iOS code and you need to compile it, see it running, give the user a preview link, upload to TestFlight, or submit to the App Store.
---

# Building iOS apps with Orchard

This machine cannot run Xcode. The `orchard` MCP tools upload the project to a Mac, build it, and send back the result. Use them instead of guessing whether Swift code compiles.

## Project layout Orchard accepts

The folder you pass (default: the current folder) must have one of these at the top level:
- `MyApp.xcworkspace` or `MyApp.xcodeproj`
- `project.yml` (XcodeGen). **Prefer this for new projects.** It is plain text, so you can write and edit it reliably, unlike `project.pbxproj`.
- `Package.swift` (Swift package with an iOS app target)

Starting from nothing, call `new_app` (uses no minutes). It writes an XcodeGen project that compiles first time and is ready for TestFlight: a theme of design tokens, an accent colour, a starting app icon, and `LaunchRoute` for opening screens by launch argument. It does not decide what the app is or how it looks; replace and restyle all of it to suit what you are building. If you write a project yourself instead, use XcodeGen, an iOS 17+ SwiftUI target, a unique `PRODUCT_BUNDLE_IDENTIFIER` and sources under `<App>/`.

Never put signing keys, certificates, provisioning profiles or `.env` files in the project. Orchard never uploads them anyway. Signing for TestFlight is done on the server with the user's linked Apple account.

## The loop

1. Write or change the Swift code.
2. Call `check_build`. It compiles for the iOS Simulator and returns errors as `path:line:col: error: message`, with paths relative to the project folder.
3. Fix **every** error it reports, then call `check_build` again. Repeat until it succeeds. Do not tell the user the app works until `check_build` has succeeded.
4. To see the UI yourself, call `run_simulator`. It returns screenshots of the running app (the launch screen, or the `screens` you name, optionally in dark mode). Look at them and fix what looks wrong.
5. When the app is finished (see below), or whenever the user wants to try it, call `preview` and give the user the link it returns, so they can tap through the real app in their browser. The link stays the same for the project, so they can keep the tab open and it shows the newest build. You cannot see that page yourself; it uses the user's preview minutes only while they have it open.
6. Only when the user asks to ship, call `ship_testflight`:
   - If it reports that no Apple account is linked, call `connect_apple` and give the user the link it returns.
   - The first time for an app, it registers the bundle ID and then asks the user to create the app once in App Store Connect. Pass on those steps and wait.
   - Apps with extensions (widgets, share sheets and so on) cannot be shipped yet.
   - Never ask the user to paste an API key, `.p8` file or password into the chat.
7. When the user wants the app on the App Store, follow `appstore.md` in this skill's folder step by step. It uses `appstore_screenshots`, `appstore_check`, `appstore_submit` and `appstore_status`, and covers the listing, screenshots, privacy answers, age rating and what App Review rejects most. Never submit without the user's explicit go-ahead.

## Getting to a finished app

Build whatever the user asks for, in whatever style fits it. Nothing here limits what the app is, how it looks or how it is put together; it only describes when an app is finished rather than merely compiling.

- **Decide what you are making before coding.** For a new app, or a big change, write a few lines for yourself (and the user, if they want to see it): what the app is for, its main screens, and the look and feel you are going for. Keep that look consistent across every screen.
- **Everything visible works.** Every tab, button, link and menu does what it says. If something can't work yet, leave it out rather than showing a dead control. No "Coming soon", "TODO", "Lorem ipsum" or `Text("Placeholder")`.
- **It feels real on first launch.** Show believable content that fits the app (sample entries, a starting state, a clear invitation to add the first item) rather than a blank screen, and keep user data the app creates between launches unless it is meant to be temporary.
- **The awkward cases are handled.** Empty lists, long text, errors and loading have their own states. It looks right in dark mode and at larger text sizes.
- **It has its own app icon** (a 1024x1024 image in the asset catalog's AppIcon). A blank icon is the first thing users notice.
- **Look at it before you call it done.** Make the main screens reachable by launch arguments (for example read `UserDefaults.standard.string(forKey: "screen")`, which `-screen settings` sets), then call `run_simulator` with those `screens` and `dark: true`. Look at every screenshot as a user would: clipped or overlapping text, misaligned or crowded layouts, unreadable colours, empty areas. Fix what you see and look again. Only say the app is finished once the screenshots show it working.
- **Hand it over.** When it is finished, call `preview` and end with that link, so the user can try the app themselves.

## Things to know

- **Builds use the user's Mac minutes; previews use preview minutes.** Don't call `check_build` after every small edit. Batch changes, then check. Each build result ends with a line saying what is left; pass it on only when it says running low.
- **Plans:** Free (1 build of up to 2 Mac minutes and a 30-second preview, enough to see Orchard work), Pro and Max (monthly Mac and preview minutes, TestFlight and App Store submission), plus top-ups for Pro and Max. `account` shows the plan and minutes left. Its buying actions only return a Stripe link: use them only when the user asks, hand the link over, and never pay or open it yourself. The AI work runs on the user's own Claude or OpenAI plan; Orchard minutes only pay for Macs and previews.
- **If a tool says the build is still running,** call `build_status` with the build id instead of starting a new build.
- **If the reported errors don't explain a failure,** call `build_logs` for the raw `xcodebuild` output.
- **The simulator has no camera,** no real push notifications and limited sensors. Features that use these need a TestFlight build on a real iPhone; tell the user so instead of faking them.
- **Error codes from the API come as `code: message`:**
  - `not_logged_in`: call `login` and give the user the link and code it returns. Once they say they have approved, carry on.
  - `apple_not_connected`: call `connect_apple`.
  - `quota_exceeded`: the plan's Mac minutes (and any top-ups) are used up. Tell the user; if they want more, call `account` with `buy_mac_minutes` (Pro and Max) or `upgrade_pro` (free) and give them the link.
  - `free_build_used`: the free plan includes one successful build. If they want to keep going, `account` with `upgrade_pro` gives a link.
  - `plan_required`: TestFlight and App Store submission are part of Pro and Max. Same as above.
  - `app_record_missing`: the user creates the app in App Store Connect (the message says how), then ship again.
  - `cert_limit`: their Apple account has no free distribution certificate slot. The message lists the certificates; the user decides which one to revoke. Never revoke one yourself.
  - `apple_key_rejected` / `apple_key_role`: the linked key was revoked or is not Admin. Call `connect_apple` again.
  - `listing_missing` / `listing_invalid`: create or fix `appstore/listing.json`; the message names each field.
  - `not_ready`: `appstore_submit` refused because checks failed. Fix the FIX lines and check again.
  - `submit_failed`: a step at Apple failed; the message says which. Fix it and submit again (finished steps are reused).
