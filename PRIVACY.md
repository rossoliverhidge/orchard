# Orchard plugin privacy policy

Last updated: 2 December 2026

This covers the Orchard plugin for Claude Code and Codex, the `orchapp` command-line tool, the Orchard connector for Claude and other chat apps (`api.orchapp.dev/mcp`), and the service behind them at `api.orchapp.dev`. Questions or deletion requests: support@orchapp.dev.

## What leaves your computer, and why

| What | When | Why |
|---|---|---|
| Your Xcode project folder, packed as a `.tar.gz` | Each build, preview, screenshot or TestFlight run | To compile it on a Mac |
| Your email address | When you sign in | To identify your account |
| Your App Store Connect API key, Issuer ID and Key ID | Only if you link an Apple account, on a page at orchapp.dev (never through the AI agent) | To sign and upload your app to your own Apple account |

Before uploading, the tool leaves out version-control folders, build output and dependencies, and never uploads credential files (`*.p8`, `*.p12`, `*.cer`, `*.mobileprovision`, `*.pem`, `*.key`, `.env*`, `.npmrc`, `.netrc`, SSH keys, `credentials.json`). The server strips them again before anything reaches a Mac, in case one slips through.

The plugin does not read anything outside the project folder the agent points it at, does not send your prompts or conversation, and has no analytics or tracking.

## The connector (Claude.ai and other chat apps)

When you use Orchard as a connector in a chat app, there is no project folder on your computer, so your project's files are kept in your Orchard account on our server between builds. The AI writes them there through the connector's file tools. We receive the files and the tool requests, not your conversation.

When you connect, you sign in to Orchard on our own page and approve the app. We record the internet address you approved from, and use it for the one-free-build-per-connection rule. The app gets a token that only works with the Orchard connector. It expires after an hour and is renewed for up to 30 days.

## What we keep

- **Your project source (plugin and command-line tool):** deleted from our server and from the build Mac as soon as each build finishes.
- **Your project files (connector):** kept in your account until you or the AI delete them, and deleted automatically 30 days after the project was last changed or built. The copy sent to the build Mac is deleted when each build finishes.
- **Build logs and screenshots:** kept for 30 days after the build so you and your agent can look back at them, then deleted. Logs can include file names and compiler messages that quote lines of your code. App Store screenshot sets are kept until you replace them.
- **Build records** (time, status, minutes used, error codes): kept with your account for billing and support.
- **Previews:** the compiled app is uploaded to Appetize so you can try it in a browser. On the free plan it is deleted when your preview minutes run out.
- **Apple credentials:** stored encrypted and used only for your own builds.
- **Billing:** handled by Stripe. We never see your full card number.

## Who processes it

| Provider | What | Where |
|---|---|---|
| Render | Runs `api.orchapp.dev` | Frankfurt, Germany |
| Scaleway | The build Macs | Paris, France |
| Appetize | Browser previews | United States |
| Supabase | Sign-in | |
| Stripe | Payments | |
| Apple | TestFlight and App Store uploads, only when you ship | |

We do not sell your data or use your code to train AI models.

## Your choices

You can stop at any time by uninstalling the plugin or disconnecting the connector. To have your account, projects, build records, logs and screenshots deleted, email support@orchapp.dev from your account's address.
