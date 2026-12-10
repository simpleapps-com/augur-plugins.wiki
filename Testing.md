# Testing

The checks that prove the marketplace and its plugins work for real users. There is no app to run; the tests are the validator, the local hooks, and installing from GitHub on each surface. Installing tests what users get, so those checks MUST run against what is on `main`, not a local copy.

## Automated

| Check | How | Pass |
|-------|-----|------|
| Quality suite | `pnpm quality` (pre-push and CI) | Every step passes, tests at 100% coverage ([[Development#quality]]) |
| Marketplace and plugin manifests | `claude plugin validate . --strict` (local and CI) | "Validation passed" with no warnings ([[Development#validation]]) |
| Each mod | `claude plugin test plugins/<name>` | All tests pass ([[Mods#develop-and-test]]) |
| Each plugin, directory profile | `claude plugin validate plugins/<name> --profile directory` | No refusals ([[README, license, icon|Plugin-Format#plugin-directory]]) |
| Hooks are on | `pnpm exec lefthook run pre-commit` | Runs `banned-strings`; `git config --get core.hooksPath` prints nothing |
| Banned strings | A commit adding a listed string | Blocked, with the matching line shown |

## Marketplace

Run after any change to `marketplace.json`, and once after the first push.

- [ ] Claude Code: `/plugin marketplace add simpleapps-com/augur-plugins` succeeds
- [ ] Claude Code: `claude plugin marketplace list` shows `augur`
- [ ] claude.ai: Customize > Plugins > Add marketplace with `simpleapps-com/augur-plugins` succeeds and lists every plugin in `marketplace.json`
- [ ] Cowork: the same marketplace is visible from the Cowork tab
- [ ] `claude plugin marketplace update augur` picks up a change pushed to `main`

## Each plugin

Run for a new plugin and for every release. Each surface is a separate check, because each loads plugins differently ([[Platform-Support#what-each-surface-loads]]).

- [ ] Installs from `augur` in claude.ai chat, Desktop, Cowork, and Claude Code (four checks)
- [ ] Its skills load on each surface
- [ ] Its connector, if any, signs in and answers a tool call on each surface
- [ ] On a Team or Enterprise account, the connector shows "Not added" until an Owner adds it, and connects after
- [ ] A new `version` reaches an existing install after an update ([[Platform-Support#updates]])
- [ ] Plugin text says "ERP", names Prophet 21 only minimally, and has no internal table or field names
- [ ] `/<skill> help` (and `/<command> help` for a mod) answers with how it is used, and changes nothing
- [ ] Outside facts in its skills and README link a page that states them ([[Skill-Authoring]])

For `simpleapps-seo`, the release check in Claude Code: `/mcp` connects the Semrush server at `https://mcp.semrush.com/v2/mcp` with a Semrush sign-in, one `domain_overview` report runs with its units stated, and `web-vitals` returns a PageSpeed Insights result for one public page.

A Claude Code-only plugin (a mod, an LSP plugin, or a hooks plugin) is checked in Claude Code only, plus a check that claude.ai chat and Cowork install it without error. For an LSP plugin, the release check is a live lookup in the project it serves. For `augur-php-lsp`, in the Augur monorepo after indexing: `findReferences` on `AmznSpHelper::patchFulfillmentQuantity` returns its caller in `packages/markets/src/Helpers/AmznListingsItemsHelper.php`, and nothing under `vendor/`.
