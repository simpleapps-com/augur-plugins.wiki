# Platform Support

What a plugin can use on each Claude surface, how users add the marketplace, and how connectors, plans, and updates work. Every augur plugin MUST work on all four surfaces, so the narrowest one (chat) sets the limits.

Sources: [plugins overview](https://claude.com/docs/plugins/overview), [platform support](https://claude.com/docs/plugins/platform-support), [org sync](https://claude.com/docs/plugins/org-sync), [admin](https://claude.com/docs/plugins/admin), [custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp), and Claude Code's [install docs](https://code.claude.com/docs/en/plugins/install.md).

## What each surface loads

| Component | Chat (web, desktop, mobile) | Cowork | Claude Code |
|-----------|-----------------------------|--------|-------------|
| Skills | Load | Load | Load |
| Commands | Load as skills, not as `/` commands | `/plugin:command` | Load |
| Agents | Ignored | Load | Load |
| Hooks | Ignored | Load | Load |
| Remote MCP (http/sse, fixed URL) | Works once added and connected | Works | Works |
| Local stdio MCP, `.mcpb` | Ignored | Only when Cowork runs on the local machine | Works |
| MCP URL using `${user_config.*}` | Ignored | Ignored without a default | Prompts for values |
| LSP, output styles, themes, `settings` | Ignored | Ignored | Work |
| Top-level `bin/` | Plugin refused | Plugin refused | Works |

What this means for augur plugins:

- Plugins MUST be built from skills and commands, plus at most one remote MCP connector with a fixed URL.
- Plugins MUST NOT have a top-level `bin/`: chat and Cowork refuse the whole plugin. Executables, if ever needed, go in `scripts/`.
- Plugins MUST NOT depend on hooks, agents, or local MCP servers for core behaviour, because chat ignores them.
- `plugin.json` `commands` MUST be a path or a list of paths in a chat plugin. The object form, which carries per-command metadata such as `argumentHint`, works in Claude Code (the hint shows after the full `/<plugin>:<command>` and a space) but claude.ai rejects it: "commands must be a string or list, not a dict" (augur-build 2026.11.10). Use a `commands/` folder instead: [[Skill-Authoring#subcommands-and-argument-hints]].
- The exceptions are Claude Code-only plugins ([[Home#principles]]): a [[mod|Mods]], a hooks plugin such as `simpleapps-worktrees` (command hooks in `hooks/hooks.json`, which chat and Cowork never run), and an LSP plugin such as `augur-php-lsp`. Its `.lsp.json` maps server names to `command` (a binary on the user's PATH, which the plugin does not install), `args`, `extensionToLanguage` and `settings` (sent by `workspace/didChangeConfiguration`). It MUST NOT hold a licence key or other secret; `scripts/validate.ts` checks this ([[Development#quality]]).

Limits: 5,000 files and 200 MB per plugin; 25 self-added marketplaces per account per organization.

## Adding the marketplace

**claude.ai, Desktop, Cowork.** Customize > Plugins > Add > Add marketplace, then `simpleapps-com/augur-plugins`. In Cowork, open the Cowork tab first. The marketplace is recorded on the user's account for the organization they are in, and its plugins then appear in chat, Cowork, and Claude Code (as synced plugins at the next session). Plugins need a paid plan: Pro, Max, Ultra, Team, or Enterprise.

**Claude Code.** `/plugin marketplace add simpleapps-com/augur-plugins`, or `claude plugin marketplace add simpleapps-com/augur-plugins` from a shell. The marketplace is named `augur`, so plugins install as `<plugin>@augur`, not `@augur-plugins`. A plugin installed from the Claude Code CLI is not pushed to the user's claude.ai account; only a claude.ai install syncs across surfaces.

### Team and Enterprise

- **Each member adds the marketplace.** Org sync (an Owner syncing a repo for everyone) requires a private or internal repo and rejects public ones, and this repo is public. Team and Enterprise members MUST be told to add it themselves.
- **Admins can block it.** With "User-created skills" turned off, members do not see Add marketplace. Admins can also limit which repos members may add.

## Connectors

Installing a plugin does not add its connector. The plugin's Connectors tab shows each one as Connected, Not connected, or Not added. Its skills load either way.

- **Team:** only Owners and Primary Owners add a custom connector, in Organization settings > Connectors > Add > Custom > Web. **Enterprise:** also a custom role with Manage access to Libraries.
- Members then connect with their own account from Customize > Connectors. There is no member self-service add on Team or Enterprise.
- **Pro and Max** users add their own connectors. Free is limited to one.
- Connectors used from Cowork MUST be reachable from Anthropic's IP ranges.

Each plugin's README MUST tell Team and Enterprise users to ask an Owner to add its connector.

## Updates

**Claude Code:** auto-update is off by default for third-party marketplaces, including this one. Users turn it on in `/plugin` > Marketplaces > `augur` > enable auto-update. It runs only in interactive sessions, after the first message, with a random delay of up to 10 minutes. Manual update: `claude plugin marketplace update augur`.

**claude.ai:** a marketplace added from GitHub offers Check for updates and Sync automatically. The docs do not say which is the default.

Either way, users only see a new release when the plugin's `version` changes; see [[Versioning|Plugin-Format#versioning]].
