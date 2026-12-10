# augur-plugins

The `augur` Claude plugin marketplace from SimpleApps. One public repo, `simpleapps-com/augur-plugins`, that users add themselves in claude.ai (chat, Desktop, Cowork) and in Claude Code. Each plugin serves one audience and lands in its own issue.

This wiki is the source of truth for how the marketplace works. The repo [README](https://github.com/simpleapps-com/augur-plugins#readme) is the short user guide; this wiki is for the people and agents building it. The wiki is public, like the repo, so it MUST NOT hold anything private.

## Plugins

| Plugin | For | Connector | Issue |
|--------|-----|-----------|-------|
| `augur-intelligence` | Business users asking ERP questions in plain language, read-only for ERP data (it stores only feedback reports the user approves) | `intelligence.augur-mcp.com` | [#2](https://github.com/simpleapps-com/augur-plugins/issues/2) |
| `augur-api` | Site admins reading and managing their site's Augur services data, and turning a customer's order into a checkout form they submit (`order-entry`) | `api.augur-mcp.com` | [#3](https://github.com/simpleapps-com/augur-plugins/issues/3) |
| `simpleapps-work` | SimpleApps staff, working from any device, with Basecamp 2 | `basecamp.augur-mcp.com` | [#4](https://github.com/simpleapps-com/augur-plugins/issues/4) |
| `simpleapps-seo` | The SimpleApps team first, and clients with a Semrush API plan: SEO data through Semrush, and a site's findings turned into reviewed cleanup tasks | `mcp.semrush.com` (Semrush's own) | [#64](https://github.com/simpleapps-com/augur-plugins/issues/64) |
| `augur-build` | Developers, including third parties, building on Augur | none | [#5](https://github.com/simpleapps-com/augur-plugins/issues/5) |
| `simpleapps-statusline` | SimpleApps developers: status lines in Claude Code ([[a mod|Mods]], Claude Code only) | none | ported from augur-skills |
| `simpleapps-work-pane` | SimpleApps staff: the [[Work pane|Work-Pane]] for a `simpleapps-work` project ([[a mod|Mods]], Claude Code only) | uses `simpleapps-work`'s | [#14](https://github.com/simpleapps-com/augur-plugins/issues/14) |
| `simpleapps-worktrees` | SimpleApps developers: Claude Code's worktrees placed in `{project}/worktrees/`, removed only when they hold no work (a hooks plugin, Claude Code only; its decisions proved) | none | ported from augur-skills (its GH #77) |
| `augur-php-lsp` | Developers on the Augur monorepo: Intelephense tuned for it, vendor copies and caches out of the index (an LSP plugin, Claude Code only) | none | [#36](https://github.com/simpleapps-com/augur-plugins/issues/36) |

**Naming.** `augur-*` plugins are for clients and third parties. `simpleapps-*` plugins are for SimpleApps staff and developers.

`augur-build` replaces the Claude Code-only `simpleapps` plugin in [augur-skills](https://github.com/simpleapps-com/augur-skills), which is archived once the migration finishes.

## Principles

- **Every surface.** Plugins MUST work in claude.ai chat, Desktop, Cowork, and Claude Code. That rules out components chat ignores or refuses; see [[what each surface loads|Platform-Support#what-each-surface-loads]]. Three kinds of plugin are the exception, because they exist only in Claude Code: a [[mod|Mods]], an LSP plugin (a `.lsp.json` language server, which chat and Cowork ignore), and a hooks plugin (`hooks/hooks.json` command hooks, such as `simpleapps-worktrees`). Each ships as its own plugin, says "Claude Code only" in its `plugin.json` description and README, and carries the `claude-code-only` marketplace tag.
- **Public by default.** The repo and wiki are public. Nothing private is committed, and a [[local banned-strings check|Development#banned-strings-check]] blocks commits and pushes that would publish client names, ids, or internal hostnames.
- **Plain language.** Plugin text says "ERP" and names Prophet 21 only minimally. No internal table or field names.
- **Fresh history.** Content is written fresh or copied in. History is never imported from other repos.
- **Proved, not only tested.** Every decision in the code is a function proved against a Dafny model, as in atlas; see [[Proofs]].
- **One version per plugin.** Each plugin has its own CalVer, set only in its `plugin.json`; see [[the versioning rule|Plugin-Format#versioning]].

## Pages

- [[Plugin-Format]]: which fields go in `marketplace.json` and which in `plugin.json`, versioning, and Anthropic's plugin directory requirements
- [[Skill-Authoring]]: how to write a skill with progressive disclosure, and the rules every augur skill follows, with links to Anthropic's docs
- [[Mods]]: Claude Code-only plugins that run code (status lines, panes, commands): where they run, security, layout, API, and testing
- [[Proofs]]: how code is proved with LemmaScript and Dafny against a model, and how to run the proofs
- [[Platform-Support]]: what works on each surface, how users add the marketplace, connectors, plans, and updates
- [[Development]]: repo layout, setup, the banned-strings check, validation, and adding a plugin
- [[Testing]]: the manual checklist for the marketplace and each plugin
- [[Deployment]]: how changes ship and how a plugin is released
