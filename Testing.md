# Testing

The checks that prove the marketplace and its plugins work for real users. There is no app to run; the tests are the validator, the local hooks, and installing from GitHub on each surface. Installing tests what users get, so those checks MUST run against what is on `main`, not a local copy.

## Automated

| Check | How | Pass |
|-------|-----|------|
| Marketplace and plugin manifests | `claude plugin validate .` (local and CI) | "Validation passed" (warnings allowed until `--strict` is on; see [[Development#validation]]) |
| Each plugin, directory profile | `claude plugin validate plugins/<name> --profile directory` | No refusals ([[README, license, icon|Plugin-Format#plugin-directory]]) |
| Hooks are on | `git config --get core.hooksPath` | Prints `.githooks` |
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
