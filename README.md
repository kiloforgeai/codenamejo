# Codename Jo

A hands-free voice assistant for your inbox and the tools around it. You talk, and Jo walks
you through your mail. It:

- reads you the week, ranked by what matters
- summarises, drafts and sends replies
- archives, labels and unsubscribes
- puts things on your calendar
- hands longer jobs to a background worker, so the conversation keeps moving

**Fully client-executed.** Every tool, ranking, summary and decision runs on your device, on
your own OpenAI key. The only server is a thin, stateless Google connection shim that adds
our verified client's secret to Google's token calls. It stores nothing and never sees your
mail.

This repository contains the iPhone app and Mac Catalyst workspace, sharing the same client core,
with a watchOS companion and an iPhone Live Activity.

## What runs where

| Piece | Where it runs |
|---|---|
| Voice session (`gpt-live-1.1`) and the reasoning model behind it (`gpt-5.6-luna`) | OpenAI, called straight from the device with your API key |
| Gmail and Calendar reads and writes | The device, calling Google's APIs directly |
| Ranking your mail by importance, email summaries, per-category playbooks | The device, which asks OpenAI on your key |
| The mail queue, profiles, history, settings | The device's local database |
| Your Google, Notion, Granola, Slack, GitHub and custom MCP credentials | The device's Keychain |
| Google sign-in and token refresh | Our hosted token shim, which adds the web client's secret to Google's token request and returns the result. It has no database and never logs tokens |

What leaves your device, and to whom:

- **To OpenAI, on your key:** your voice, and the mail, calendar and connector content Jo
  needs to answer you. That means senders, subjects and previews, plus full message bodies
  when Jo reads them.
- **To Google, Notion, Granola, Slack, GitHub and any MCP server you add:** the API calls Jo
  makes for you, with your own tokens.
- **To the token shim:** a Google sign-in code or refresh token, once at sign-in and about
  once an hour per account after that. Nothing about your mail.
- **To Hugging Face:** a one-time download of the local voice model and its pronunciation
  lexicon, the first time the local voice is used. Nothing about you goes with it.

There is no analytics, telemetry, push, call recording or feedback upload.

## Connectors

| Connector | How you connect | What Jo can do |
|---|---|---|
| **Gmail and Google Calendar** | Google sign-in during onboarding. Add more inboxes in Settings | The core: read, rank, summarise, draft, send, forward, archive, trash, label, filter, unsubscribe; read and change your calendar |
| **Notion** | Settings → Connections | Search, read pages and databases, add notes, create pages, update properties. It can't delete pages: Notion's MCP server has no tool for it |
| **Granola** | Settings → Connections | List meetings, read notes, pull action items |
| **Slack** | Settings → Connections | Walk your unread Slack in a call (important Slack after important mail), read channels and threads, send, schedule, react, mark read |
| **GitHub** | Settings → Connections, by entering a short code on github.com (device flow) | Pull requests, checks, issues, commits, notifications and workflow runs. Merging, editing issues and starting workflows only happen after you confirm, unless one of your own saved commands does them |
| **Custom MCP** | Settings → Connections → Custom MCP, by entering any MCP server's https address. Sign in with OAuth, paste a token, or connect with no credential | Every tool the server lists, as `mcp_<server>_<tool>`. Jo lists them when you add the server and again behind each call |

The app talks to each service directly:
- **Notion and Granola** through their own hosted MCP servers.
- **Custom MCP servers** through the endpoint you entered, over streamable HTTP.
- **Slack** through its Web API.
- **GitHub** through its REST API.

None of them goes through any server of ours.

## Requirements

- An iPhone on iOS 26.4 or later, or an Apple Silicon Mac on macOS 26.4 or later.
- A Mac with Xcode 27 or later and [XcodeGen](https://github.com/yonaskolb/XcodeGen)
  (`brew install xcodegen`).
- An OpenAI API key whose project can use `gpt-live-1.1`, `gpt-5.6-luna` and `gpt-6-luna`.
- An Apple ID. A free one works, with Apple's limits: the app has to be reinstalled from
  Xcode every 7 days.

## Build and run

```sh
git clone https://github.com/kiloforgeai/codenamejo.git
cd codenamejo
cp Config/Local.xcconfig.example Config/Local.xcconfig   # then fill it in, see below
xcodegen generate
open CodenameJo.xcodeproj
```

Pick your iPhone as the run destination and press Run. On first launch, Jo asks for your
OpenAI key, then walks you through Google sign-in and the microphone permission, and dials
your first call.

`Config/Local.xcconfig` (git-ignored) holds the settings that are specific to you:

| Setting | Required | What it is |
|---|---|---|
| `DEVELOPMENT_TEAM` | Yes | Your Apple team ID (Xcode → Settings → Accounts) |
| `APP_BUNDLE_ID` | Yes | A bundle ID you own, such as `com.yourname.jo` |
| `JO_SLACK_CLIENT_ID` | No | Your own Slack app, instead of ours. It needs PKCE turned on and the redirect `com.kiloforge.codenamejo://oauth/callback` |
| `JO_GITHUB_CLIENT_ID` | No | Your own GitHub OAuth App, instead of ours. It needs "Enable Device Flow" turned on |

With only the first two set, everything works. Google sign-in uses our hosted shim and our
verified, CASA-assessed Google client, so you don't need a Google Cloud project of your own.

### Mac app

The `JoDesktop` scheme builds a Mac Catalyst workspace from the same `CodenameJo`, `Shared`,
`WatchShared`, and `prompts` sources as the iPhone app. It adds a work queue, current item,
conversation, background activity, and keyboard controls. Select **My Mac (Mac Catalyst)** in Xcode.
The Mac requires macOS 26.4 or newer; Apple Silicon is the tested architecture.

Use the configuration steps above, then run `xcodegen generate` and open `CodenameJo.xcodeproj`.
The desktop bundle identifier is `$(APP_BUNDLE_ID).desktop`. Choose your Apple development team
and let Xcode manage signing: a provisioned app-scoped Keychain group is required for API keys and
connector grants. The sandbox permits WebRTC's inbound UDP audio as well as outgoing connections.
CarPlay, Watch pairing, Live Activities, and the locked-phone Siri shortcut stay iPhone-only.
Local fallback speech uses the installed macOS system voice; Live voice uses the shared transport.

Use **Feedback** in the workspace, or ask Jo to save feedback during a call. Notes stay in local,
account-scoped logs with their session reference; Jo does not upload them or open GitHub issues.
The workspace's log export includes only the signed-in user's feedback and lifecycle records.
Settings also offers a speaker sample, and onboarding can continue when no microphone is connected.

Start a work session to walk the feed. Settings lets you enable and reorder important mail,
other mail, calendar, and connector sections. The sidebar refreshes in the background and
prefetches across inboxes; clicking an item brings it into focus. The center shows the full
email or thread, with clickable links and a separate conversation pane below it.

Use the action buttons for common commands, or edit your saved commands in Settings. Longer
jobs keep their source and receipts in Activity; selecting one opens it in the center workspace.
Drafts are reviewed there before you choose to save them to Gmail. Browser jobs use an isolated
embedded browser; open its task panel to inspect the page and approve a specific pending action.
Opening the page alone does not approve a submission. Narration controls let you keep a session
quiet or have Jo speak as it goes.

```bash
xcodebuild test -project CodenameJo.xcodeproj -scheme JoDesktop \
  -destination 'platform=macOS,variant=Mac Catalyst' -allowProvisioningUpdates \
  DEVELOPMENT_TEAM=YOUR_TEAM_ID
```

The existing on-device model dependencies require Xcode 27 and its Metal Toolchain
(`xcodebuild -downloadComponent MetalToolchain`). Enable the MLX package macro when Xcode asks.
These are build requirements; the app deployment minimum remains 26.4.

## Your OpenAI key

Jo runs on **your** OpenAI account, and you pay OpenAI directly for what it uses. Create a
key at <https://platform.openai.com/api-keys>. The key stays in the device's Keychain and is
sent only to OpenAI. Nothing calls a model until a key is saved. Deleting the app forgets
the key, so a reinstall asks for it again.

## Limitations

- **Background work needs the app alive.** A dispatched job or a send keeps going after
  you hang up, and the next call tells you how it went. Started on screen, a job gets
  minutes off screen; started from the Lock Screen, about 30 seconds. Force-quitting stops
  it, and nothing is fetched or prepared overnight.
- **History keeps the last 30 days.**
- **Slack checks at most 50 conversations per sweep,** to stay inside Slack's rate limits.
- **Profiles and settings live on one device.** They don't sync between devices.

## Tests

```sh
xcodebuild -scheme CodenameJo -destination 'platform=iOS Simulator,name=iPhone 17' test
```

## Contributing

Read [PRINCIPLES.md](PRINCIPLES.md) first. Every change in this repository is held to it.

## Adding a connector

To add a service Jo can read or act on (Linear, Notion and the like), follow
[docs/adding-a-connector.md](docs/adding-a-connector.md) from start to finish. It names every
file to create and every existing one to touch, in order. Coding agents get the same guide
through `AGENTS.md`, and Claude Code has an `add-connector` skill, so "add Linear as a
connector" is enough to start.

## License

MIT. See [LICENSE](LICENSE).
