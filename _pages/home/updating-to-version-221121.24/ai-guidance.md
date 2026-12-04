---
title: AI Assistant Guidance in Spartacus 221121.24
permalink: /ai-guidance-221121-24/
---

The installation schematic adds `@spartacus/skills` and copies its development and upgrade instructions into `.agents/skills/` by default. These are local Markdown files. Using an AI coding assistant remains optional.

## Fresh Installation Defaults

The `aiTools` option defaults to `["agents"]`. It adds the skills package as a development dependency and copies two skill directories after npm installation:

- `.agents/skills/spartacus-developer/`
- `.agents/skills/spartacus-major-upgrade/`

Select `claude` to use `.claude/skills/`, or both tools to copy the files to both locations. In an explicit generator command, repeat the array option:

~~~bash
npm exec -- ng generate @spartacus/schematics:ai-context \
  --ai-tools=agents --ai-tools=claude
~~~

The standalone `ai-context` generator expects `@spartacus/skills` to be installed already.

## Skip the Files in a New Application

For an installation without assistant guidance, install schematics and use the explicit `add-spartacus` generator. Pass `--ai-tools` with no values to select an empty array:

~~~bash
SPARTACUS_VERSION=221121.24.0
npm install --save-dev @spartacus/schematics@$SPARTACUS_VERSION
npm exec -- ng generate @spartacus/schematics:add-spartacus \
  --base-url=https://commerce.example.com --base-site=electronics-spa \
  --currency=USD --language=en \
  --features=Cart --features=User-Account --features=User-Profile \
  --ai-tools --interactive=false
~~~

This example selects a minimal cart/user feature set. The empty `--ai-tools` option prevents registration of the skills dependency and the copy task. Use the feature selection required by your application. The [installation guide]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/installation.md %}) includes a B2B selection.

## Existing Applications

When the `add-or-update-ai-skills` update migration runs, its behavior depends on the terminal and existing files:

| Situation | Result |
| --- | --- |
| Interactive terminal | Prompts to install or update the skills. Declining skips that operation. |
| Non-interactive process with existing Spartacus skill directories | Updates the package and refreshes the existing tool directories. |
| Non-interactive process without Spartacus skill directories | Prints manual installation instructions. |

The empty `--ai-tools` generator option applies to installation/copy commands; it is not an opt-out flag for `npm exec -- ng update`.

## Files Refreshed by an Update

The upgrade migration deletes and recopies the two generated Spartacus skill directories for the detected tools. Keep application-specific instructions in your own `AGENTS.md`, `CLAUDE.md` or project documentation, rather than editing the generated skill files.

Other skill directories and the project's `AGENTS.md` and `CLAUDE.md` are preserved. The copied instructions come from the installed skills package, so they correspond to the selected Spartacus version.

To install or copy guidance later:

~~~bash
SPARTACUS_VERSION=221121.24.0
npm install --save-dev @spartacus/skills@$SPARTACUS_VERSION
npm exec -- ng generate @spartacus/schematics:ai-context --ai-tools=agents
~~~
