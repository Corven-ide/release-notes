# Changelog

## 14 Dec 2026

### Fixed
- **JoyID sign-in.** JoyID rejected Corven's sign-in message ("Signing this message could authorize a transaction…"). The message contained a random 64-character hex code, the same shape as a CKB transaction hash, which JoyID blocks. It now uses a shorter code that doesn't look like a hash. Start a fresh sign-in if it failed for you before.

## 8 Dec 2026

### Added
- **Workspace sharing.** Make a link that works for 30 minutes.
  - *Read-only:* anyone with the link can browse files, follow the owner from file to file, and watch builds and tests live, with no Corven account needed. Secrets (`.env` files, keys and similar) are never shown.
  - *Full access:* visitors can work in the workspace: edit, use the terminal, build, test and deploy.
- **Web app previews.** Run a server in your workspace on `0.0.0.0` and get a private preview link.
- **Admin and privacy pages.**
- **MCP plugin 0.4.0:** web app previews from your AI assistant.

## 7 Dec 2026

### Added
- **Corven MCP server.** Use Corven from Claude Code, Cursor and other MCP clients: create workspaces, edit files, build, test and deploy to the workspace devnet. Create an access token in [Settings → MCP & Access Tokens](https://corvanide.space/settings#mcp), then see the [plugin repo](https://github.com/Corven-ide/corven-claude-plugin). [Demo video](https://www.youtube.com/watch?v=m_ApzB7tv4E).
- **Fiber from MCP.** Start 2–6 Fiber nodes on the devnet (FNN 0.9.0, 0.10.1 or 0.11.0-rc2), open channels, create invoices and pay, including multi-hop routes and UDT (token) payments.
- **Access tokens** for the MCP server and other tools.
- **Fiber usage tracking**: channels opened and payments made now count in the public impact stats.

## 4 Dec 2026

### Added
- **Public impact page** at [corvanide.space/impact](https://corvanide.space/impact): accounts, workspaces, builds, tests and deploys, with no personal information.
- **Workshop links** (`?cohort=<event>`): activity from people who sign up through an event's link is counted for that event.

## Before December 2026

Earlier milestones, by the month they went into the code:

- **Oct 2026:** Google sign-in, with a Corven-managed testnet wallet for Google users; Corven Connect (wallet sign-in for other apps, with a dashboard); guest sessions with temporary workspaces, so you can try Corven without signing in.
- **Sep 2026:** community board (news, feedback, proposals); contract deployment records; workspaces spread across several servers; idle workspaces save their files and devnet state.
- **Jul–Aug 2026:** CKB wallet sign-in; per-workspace CKB runtime and devnet.
- **Jun 2026:** first cloud workspaces.
