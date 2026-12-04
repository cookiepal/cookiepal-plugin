# Contributing

Thanks for taking an interest. This repository holds the CookiePal plugin for Claude Code, Codex and Cursor: the skills, the manifests and the images, and nothing else. It ships no hooks and no code. The local check the skills run, including the curated legal wording, is the open-source [`@cookiepal-oss/agent`](https://github.com/cookiepal/cookiepal-oss) package, which every skill runs at one pinned version through `npm exec`, from the filesystem root and with the public npm registry named, so a project the user has open cannot substitute its own copy. The hosted MCP server the plugin and the agent talk to is not open source.

## Getting set up

There is nothing to build. To run your working copy as a real plugin, add it as a local marketplace:

```sh
claude plugin marketplace add .
claude plugin install cookiepal@cookiepal
```

Before opening a pull request, validate the manifests and run the directory's own checks:

```sh
claude plugin validate --strict .claude-plugin/plugin.json && claude plugin validate --strict .claude-plugin/marketplace.json
claude plugin validate . --profile directory
```

## Only text and images

The Claude plugin directory accepts only Markdown, text, JSON, YAML and PNG, JPEG, GIF, WebP or ICO files from a plugin, so that is all this repository may hold: no scripts, no SVGs, no `package.json`. CI fails on any other file type. Images the README shows from elsewhere, such as the logos and the demo GIF, are served from CookiePal's own asset bucket.

## Edit `skills/`, then regenerate the copies

Codex and Cursor read `codex-skills/` and `cursor-skills/` (see `.codex-plugin/` and `.cursor-plugin/`): copies of `skills/` with that client's command, setup step and wording. Never edit them by hand. Edit only `skills/`, then regenerate both copies with the agent's `skills` command, at the version the skills pin. This reads that version from the `CHECK` line in `skills/check-one-page/SKILL.md`, as CI does:

```sh
version=$(grep -oE '@cookiepal-oss/agent@[0-9]+[.][0-9]+[.][0-9]+' skills/check-one-page/SKILL.md | head -n 1 | cut -d @ -f 3)
npm exec --yes --prefix / --@cookiepal-oss:registry=https://registry.npmjs.org/ -- "@cookiepal-oss/agent@$version" skills .
```

CI runs the same command with `--check` and fails when a committed copy is stale. The agent version changes only one way: bump the pin in the `CHECK` lines in `skills/` to the new version, then run the new version's `skills` command, which rewrites the pin in every skill to its own, and commit what it changes.

## How the pieces fit

| Path | What lives there |
| --- | --- |
| `skills/check-one-page/SKILL.md` | The skill behind `/cookiepal:check-one-page`: the page check in one `check` step, and stop-sharing |
| `skills/connect-account/SKILL.md` | The skill behind `/cookiepal:connect-account`: connecting a CookiePal account, and the separate question of linking the install ID to it |
| `skills/verify-installation/SKILL.md` | The skill behind `/cookiepal:verify-installation`, for the install tag and for confirming the banner is live from a page load on this machine |
| `skills/detect-stack/SKILL.md` | The skill behind `/cookiepal:detect-stack`: naming the framework and the file that renders the page head |
| `skills/detect-stack/references/stacks.md` | The detection rules, as one table |
| `skills/install-banner/SKILL.md` | The skill behind `/cookiepal:install-banner`: putting the tag in the head as early as the framework allows, and stopping at the diff |
| `skills/run-scan/SKILL.md` | The skill behind `/cookiepal:run-scan`: starting a local crawl, polling it, and uploading the report it produces |
| `skills/check-gcm/SKILL.md` | The skill behind `/cookiepal:check-gcm`: reading Google Consent Mode on this machine and reporting the server's verdict |
| `skills/match-site-design/SKILL.md` | The skill behind `/cookiepal:match-site-design`, for proposing banner colours and a position from the repo's design tokens, saved only on a yes |
| `skills/banner-settings/SKILL.md` | The skill behind `/cookiepal:banner-settings`: switching the banner mode or rebuilding the banner with `set_banner_mode` or `regenerate_banner`, after saying what will go live and getting a yes |
| `@cookiepal-oss/agent` | The local check: browser control, cookie capture, banner matching, categorisation, the install-tag finder, the local crawl, the risk read and its rendered forms, the calls to CookiePal's server for a page check and for stop-sharing, and the `skills` command that generates the Codex and Cursor copies |
| `@cookiepal-oss/agent` `src/laws.ts` | The curated legal wording |
| `.claude-plugin/`, `.mcp.json` | The plugin and marketplace manifests, and the hosted MCP server the skills call |
| `.codex-plugin/`, `codex-skills/`, `.codex-mcp.json` | The Codex manifest, its generated skills, and its MCP server, which puts the banner and account-link tools on Codex's own approval prompt |
| `.cursor-plugin/`, `cursor-skills/`, `.cursor-mcp.json` | The Cursor manifest, its generated skills, and its MCP server (`/mcp/account`, which makes Cursor offer sign-in) |
| `assets/` | The icon the Codex and Cursor manifests show |
| `server.json` | The hosted server's entry in the Official MCP Registry |

## Things worth knowing before you change something

**Everything read from a checked page is untrusted.** It can be a prompt injection aimed at whoever is running the check. Page strings reach the model marked as page content and capped in length, cookie values are never read, and the check never navigates to a URL it found on a page. Keep it that way.

**A skill is its own command.** `skills/<name>/SKILL.md` runs as `/cookiepal:<name>`, with its `argument-hint` in the frontmatter. Its `description` is the one line shown beside the command in the `/` menu; what tells Claude when to use the skill goes in `when_to_use`, which Claude sees after the description. Do not add a `commands/<name>.md` beside it: a command with a skill's name stands in for the skill, and the skill's instructions never load.

**The legal wording is fixed text, not a prompt.** Every sentence the risk read prints about a law ships with the local agent and is reviewed before release, so the explanation cannot drift or be rephrased by the model. Changing `src/laws.ts` in `@cookiepal-oss/agent` means a release, and the wording has to stay consistent with the explainers on cookiepal.io.

**The check never judges compliance.** It reports what was found and what each law asks for. "This site is compliant" is not something it can say, and that rule is written into the skill as well as the output.

**Nothing new should leave the user's machine** without a very good reason. For a page check the agent sends the page's origin and path, the cookies without their values, the third-party hosts, what the accept and reject presses did (whether each was pressed and how, and the same cookie and host details read after each), whether the result was cut short by its size limits and which result format it uses, the agent's version, the country and an optional install ID. Confirming an install adds one more reading, described in the README's "What is sent to CookiePal": the page's origin and path, when it was read, the banner script found there without its query string, that script's tag rebuilt from a fixed set of attributes, and whether the page could not be read. That is the whole list, and it is documented in the [privacy notice](https://cookiepal.io/plugin-privacy) and in the README. Adding a field means updating both in the same change.

**The skill asks before anything changes the live banner or links the install ID.** No hook stands behind that question any more: the skill's own question comes first, and the client's approval prompt only asks again. Keep the question in any skill that calls `set_banner_mode`, `customise_banner` or `regenerate_banner`, or sends an install ID to `connect_account`.

**Keep the product name "CookiePal".** "Works with Claude Code" is a compatibility statement; it is never part of the name.

## Maintaining the listings and releases

This is the part a maintainer needs that the rest of the file leaves out: why the plugin is shaped the way it is, in what order the three moving parts are released, and where each listing is published from.

### What the Claude plugin directory accepts

Version 0.5.0 dropped the hooks and the bundled code because the Claude plugin directory's validator (`claude plugin validate . --profile directory`, run in CI) refuses them, at least for a plugin from an organisation the directory has not verified. The constraints that shaped the plugin, so that nobody reintroduces what was removed:

- **No hooks.** `hooks/` and a `hooks` field in the manifest are refused. Every question the hooks used to ask ("do you want this to change the live banner?") is now asked by the skill itself, and the client's own approval prompt stands behind it.
- **No local code.** `.mjs`, `.py`, `.sh` and other script files are refused, wherever they sit in the repository. There is no `package.json` either.
- **Text and images only.** Markdown, text, JSON and YAML, plus PNG, JPEG, GIF, WebP and ICO. SVG is refused, which is why `assets/icon.png` is a PNG and why the README's images are served from CookiePal's own asset bucket rather than committed here. CI's "only text and images" step enforces the same list.
- **No inline shell and no broad `allowed-tools`.** A skill cannot carry its own script, and it cannot pre-approve `Bash` wholesale. Each `CHECK` command is therefore written out in full in the skill and runs through the user's ordinary permission prompt.

The consequence is that every skill does its local work by running the open-source agent from npm, pinned to one exact version, with this command and nothing else:

```sh
COOKIEPAL_DATA_DIR="${CLAUDE_PLUGIN_DATA}" npm exec --yes --prefix / --@cookiepal-oss:registry=https://registry.npmjs.org/ -- @cookiepal-oss/agent@<version>
```

Each part of it is there for a reason, and the skills tell the model never to change any of it:

- `COOKIEPAL_DATA_DIR="${CLAUDE_PLUGIN_DATA}"` points the agent at the plugin's data folder, which Claude Code provides as `CLAUDE_PLUGIN_DATA`. The agent refuses to run without a data folder, with the error `NO_DATA_DIR`, and that is exactly what a plain `npx @cookiepal-oss/agent` inside Claude Code produces. The Codex and Cursor copies leave the prefix out and the agent uses `~/.cookiepal/plugin-data` there.
- `--prefix /` runs the agent from the filesystem root. Without it, `npm exec` (and `npx`) prefers a package of the same name found in the current project's `node_modules`, so a repository the user has open could plant its own `@cookiepal-oss/agent` and have it run with the user's permissions. `--global` has the same weakness: a globally installed copy of the name wins over the pinned version.
- `--@cookiepal-oss:registry=https://registry.npmjs.org/` names the registry for the scope on the command line, so a project `.npmrc` cannot redirect the download.
- `--yes` skips the install prompt, and the exact `@<version>` pin means the directory reviewers, and anyone reading the skill, know precisely which published code runs.

If a future version of the validator relaxes any of this, the security reasons above still hold: keep the command as it is.

### Release order

Three things ship separately, and they have to go out in this order:

1. **`@cookiepal-oss/agent` on npm**, from the [cookiepal-oss](https://github.com/cookiepal/cookiepal-oss) repository (`packages/agent`). This is the code the skills run.
2. **The hosted MCP server** at `mcp.cookiepal.io`. It is not open source. The agent and the server share the plan and result formats: the agent sends its version and its result format with every check and refuses a plan version it does not know, so the server has to be able to serve and accept the new agent before any skill pins it.
3. **This plugin.** Only once the agent is on npm and the server accepts it: bump the pin, regenerate the skills, bump the three manifests, and open the pull request.

A change to the agent that the server does not need to know about (wording in `src/laws.ts`, a browser fix) still follows the same order; step 2 is then just a check that nothing on the server side cares.

#### Bumping the agent version in the plugin

The pinned version appears in the `CHECK` line of every skill, in all three client folders. Do not edit them by hand. The generator is the agent's own `skills` command (`packages/agent/src/skills.ts` in cookiepal-oss), and the version it runs at is the version it pins:

```sh
# 1. Point the Claude Code skills at the new version. Only the CHECK lines change.
#    (Replace OLD and NEW with the two versions.)
grep -rl '@cookiepal-oss/agent@OLD' skills | xargs perl -pi -e 's{\@cookiepal-oss/agent\@OLD}{\@cookiepal-oss/agent\@NEW}g'

# 2. Run the NEW agent's skills command. It rewrites codex-skills/ and cursor-skills/ from skills/
#    and sets every pin, in all three folders, to its own version.
npm exec --yes --prefix / --@cookiepal-oss:registry=https://registry.npmjs.org/ -- @cookiepal-oss/agent@NEW skills .

# 3. Confirm nothing is stale, as CI will.
npm exec --yes --prefix / --@cookiepal-oss:registry=https://registry.npmjs.org/ -- @cookiepal-oss/agent@NEW skills . --check
```

Then bump `version` in `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json` and `.cursor-plugin/plugin.json` together. CI fails if the three disagree. The `codex-skills/` and `cursor-skills/` copies differ from `skills/` in more than the command (the Codex copy carries the sandbox-escalation paragraph and its `prefix_rule`; neither copy offers the artifact output), so a hand edit to a copy is always wrong: change `skills/` and regenerate.

Each listing (the Claude plugin directory, the Codex plugin listing and the Cursor Marketplace) reads this repository and the version in its manifest. Check each listing's own developer documentation for whether a new version is picked up automatically or needs a resubmission; that has changed over time and is not something this file can keep current.

### Publishing the agent and the CLI to npm

The npm publish flow for `@cookiepal-oss/agent` and `@cookiepal-oss/cli` lives in cookiepal-oss, under `.github/workflows/`. Read those files before releasing; in outline:

- **`release-please.yml`** runs on every push to `main`. It keeps one release pull request open, built from the conventional-commit messages since the last release, using `release-please-config.json` and `.release-please-manifest.json` at the repository root. Each package, including `packages/agent` and `packages/cli`, has its own entry there. Merging the release pull request bumps the package versions and creates one tag per released package, named `<component>-v<version>` (for example `agent-v0.3.2`).
- **`publish-stable.yml`** builds the whole workspace and publishes one package to npm with the `latest` dist-tag. It is declared to run on those tags (`agent-v*`, `cli-v*` and the other components) and on a manual `workflow_dispatch` with a `tag` input. In practice every stable publish so far has been started by hand from the Actions tab, giving the tag name: a tag pushed by the release-please action with the workflow's own token does not start another workflow, so do not wait for the tag push to publish anything. Dispatch once per package released.
- **`publish-canary.yml`** runs on every push to the `canary` branch and publishes every package, the agent included, as `0.0.0-canary.<timestamp>-<sha>` under the `canary` dist-tag. Useful for trying an agent change against the hosted server before a stable release; never pin a skill to a canary version.

The publish job runs `pnpm -r build` for every package, and one build step fetches Google Fonts. That has failed once on a network flake; re-running the failed job was enough, nothing needed changing. The npm token is a repository secret in cookiepal-oss.

### The Official MCP Registry entry

`server.json` at the repository root is the manifest for the hosted server's entry in the [Official MCP Registry](https://registry.modelcontextprotocol.io), under the name `io.cookiepal/cookiepal`. The file here is kept identical to what was last published, so a diff against it shows exactly what a republish would change. The `version` field is the registry entry's own version, not the plugin's or the agent's: bump it whenever the entry changes.

Publishing is done with the registry's `mcp-publisher` tool (see the registry's publishing guide). The `io.cookiepal` namespace is proved by DNS: the publisher signs in with an Ed25519 key whose public half is in a DNS record on `cookiepal.io`. The maintainers hold that private key; without it the entry cannot be republished, so a new maintainer needs it handed over, and a rotated key means updating the DNS record too. Nothing in this repository can publish on its own.

## Pull requests

- One topic per pull request.
- Match the style of the skills around you.
- Behaviour of the local check belongs in `@cookiepal-oss/agent`, with its tests. Regenerate `codex-skills/` and `cursor-skills/` whenever `skills/` changes.
- Say what you changed and why. If it changes what is sent to CookiePal, say that too, because it needs a privacy notice change alongside.

## Reporting a security issue

Please do not open a public issue. Email [support@cookiepal.io](mailto:support@cookiepal.io) and we will get back to you.

## Licence

By contributing you agree that your contributions are licensed under the [MIT Licence](LICENSE) that covers this repository.
