# Orchard for Claude Code and Codex

Build iOS apps without a Mac. Your coding agent writes the Swift; Orchard compiles it on a real Mac, gives you a browser preview, and ships it to TestFlight with your own Apple developer account.

## Claude Code

```
/plugin marketplace add rossoliverhidge/orchard
/plugin install orchard@orchard
```

Then, in a terminal: `npx orchapp login`.

You get:
- MCP tools: `check_build`, `preview`, `run_simulator`, `ship_testflight`, `build_status`, `build_logs`, `connect_apple`
- the `orchard-ios` skill, which teaches the agent the build, fix and preview loop
- `/orchard:build`, `/orchard:preview`, `/orchard:ship`

## Codex

Copy the block in `codex/config.toml` into `~/.codex/config.toml`, and `codex/AGENTS.md` into your project's `AGENTS.md`. Then run `npx orchapp login`.

## Terminal

```
npx orchapp new MyApp        # start a SwiftUI app ready to build and ship
npx orchapp build            # compile on a Mac, show errors
npx orchapp preview          # browser preview link
npx orchapp screenshots      # simulator screenshots
npx orchapp connect-apple    # link your App Store Connect API key (once)
npx orchapp ship             # sign and upload to TestFlight
```

## Plans

The AI work runs on your own Claude or OpenAI plan; Orchard only charges for Mac build time and browser previews.

| | Free | Pro, $19/month | Max, $49/month |
|---|---|---|---|
| Mac minutes | 60 a month, 1 successful build | 300 a month | 1,000 a month |
| Browser preview minutes | 2 | 100 a month | 400 a month |
| TestFlight and App Store submission | no | yes | yes |

Pro and Max can top up: 100 Mac minutes for $5, 30 preview minutes for $5. Top-ups last until used.
`npx orchapp account` (or the `account` tool) shows what is left; `orchard upgrade`, `orchard topup` and `orchard billing` open Stripe pages.

## Shipping to TestFlight

You need an Apple Developer Program membership. `connect-apple` opens a page where you upload an App Store Connect API key with the Admin role; it is stored encrypted and used only for your builds. Orchard registers the bundle ID and creates a distribution certificate and profile on your account. Apple does not allow creating the App Store Connect app record through its API, so the first time you ship an app you create that record once by hand; Orchard tells you exactly what to pick.

Apps with extensions (widgets, share sheets) cannot be shipped yet.

## Licence

The plugin files in this repository are MIT licensed. The Orchard service is not open source.
