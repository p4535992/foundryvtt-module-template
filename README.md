# Foundry VTT Module Template

![Latest Release Download Count](https://img.shields.io/github/downloads/p4535992/foundryvtt-module-template/latest/module.zip?color=2b82fc&label=DOWNLOADS&style=for-the-badge)
[![Forge Installs](https://img.shields.io/badge/dynamic/json?label=Forge%20Installs&query=package.installs&suffix=%25&url=https%3A%2F%2Fforge-vtt.com%2Fapi%2Fbazaar%2Fpackage%2Ffoundryvtt-module-template&colorB=006400&style=for-the-badge)](https://forge-vtt.com/bazaar#package=foundryvtt-module-template)
![Foundry Core Compatible Version](https://img.shields.io/badge/dynamic/json.svg?url=https%3A%2F%2Fraw.githubusercontent.com%2Fp4535992%2Ffoundryvtt-module-template%2Fmain%2Fsrc%2Fmodule.json&label=Foundry%20Version&query=$.compatibility.verified&colorB=orange&style=for-the-badge)
![Latest Version](https://img.shields.io/badge/dynamic/json.svg?url=https%3A%2F%2Fraw.githubusercontent.com%2Fp4535992%2Ffoundryvtt-module-template%2Fmain%2Fsrc%2Fmodule.json&label=Latest%20Release&prefix=v&query=$.version&colorB=red&style=for-the-badge)
[![Foundry Hub Endorsements](https://img.shields.io/endpoint?logoColor=white&url=https%3A%2F%2Fwww.foundryvtt-hub.com%2Fwp-json%2Fhubapi%2Fv1%2Fpackage%2Ffoundryvtt-module-template%2Fshield%2Fendorsements&style=for-the-badge)](https://www.foundryvtt-hub.com/package/foundryvtt-module-template/)
![GitHub all releases](https://img.shields.io/github/downloads/p4535992/foundryvtt-module-template/total?style=for-the-badge)

[![JavaScript](https://img.shields.io/badge/source-JavaScript-f7df1e)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Foundry VTT](https://img.shields.io/badge/Foundry_VTT-v14_target-orange)](https://foundryvtt.com/api/v14/)
[![Vite](https://img.shields.io/badge/build-Vite-646cff)](https://vite.dev/guide/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

## Summary

> **Working in TypeScript?** Use the [TypeScript template](https://github.com/p4535992/foundryvtt-module-template-ts). This repository is the JavaScript version.

A reusable **JavaScript + Vite** foundation for Foundry Virtual Tabletop modules. It combines a small Foundry lifecycle, a settings application, native Foundry 14 remote queries, optional libWrapper integration, development tools, and reproducible release packaging.

The current module and package version is **14.1.1**, targeting Foundry VTT 14. See [verification](wiki/verification.md) for the automated checks and two-client runtime results on Foundry 14.371.

## Features

- JavaScript ES modules with Vite builds, watch mode, and a development proxy.
- Three explicit identity files, with derived asset paths, translation namespaces, and style scoping.
- `ModuleApi` with readiness, status, settings-window access, and a native `ModuleSocket` service.
- A GM can choose **Reset settings to default** in **Configure Settings → your module**. After confirmation, Foundry restores this module’s visible world settings and the current user’s personal settings. New settings registered with `config: true` are included automatically.
- A reusable `ModuleSettingsApplication` for the module's real client debug setting.
- Named remote actions using Foundry 14 `CONFIG.queries`, `User.query`, and `User.queryMany`.
- An opt-in `SocketlibProxy` for socketlib-style instance methods over the same native service.
- Optional libWrapper integration with no registered wrappers in a fresh module.
- Targeted renaming, safe Foundry linking, a launcher, and optional compendium tools.
- Release assets named `module.json` and `module.zip`, with the module-id directory inside the archive.
- Branch checks, verified release drafts from version tags, manual stable/prerelease publication on GitHub.
- Versioned guides in `wiki/`, consistent formatting, and manual upstream source comparison.

The template targets Foundry v14. Set `compatibility.verified` only after testing the derived module in an actual Foundry build. Automated source checks do not establish runtime compatibility.

## How to use it and Documentation

For the complete and most up-to-date guide, see the [official README on GitHub](https://github.com/p4535992/foundryvtt-module-template/blob/main/README.md).

## API

All information about the API can be found here: [API](https://github.com/p4535992/foundryvtt-module-template/blob/main/wiki/api/api.md).

## Issues

Report bugs and feature requests in the [Foundry VTT Module Template issue tracker](https://github.com/p4535992/foundryvtt-module-template/issues).

<!-- When creating a module from this template, replace the Summary, Features, and documentation URLs with those of your own module. Maintain its public API reference at wiki/api/api.md. -->

## Installation

It's always easiest to install modules from the in game add-on browser.

To install this module manually:

1. Inside the Foundry "Configuration and Setup" screen, click "Add-on Modules"
2. Click "Install Module"
3. In the "Manifest URL" field, paste the following url:
   `https://raw.githubusercontent.com/p4535992/foundryvtt-module-template/main/src/module.json`
4. Click 'Install' and wait for installation to complete
5. Don't forget to enable the module in game using the "Manage Module" button

### libWrapper

This template supports [libWrapper](https://github.com/ruipin/fvtt-lib-wrapper) for wrapping Foundry core methods. Installing it is optional.

## Requirements

- Node.js 24. The template tools require 24.14.1 or later. To launch the Foundry 14.371 Node distribution, use 24.22.3 or later on the Node 24 line selected by `.nvmrc`.
- npm and the committed `package-lock.json` for reproducible installs.
- A separately installed, licensed Foundry VTT v14 for runtime development and smoke testing.

Foundry runs the generated JavaScript. Node, Vite, Sass, and linting tools are development dependencies.

## Create your module

Create your repository from this project and clone it outside Foundry's data directory.

```sh
nvm use
npm ci
npm run rename-module -- --id example-module --title "Example Module" --version 14.1.1 --description "An example Foundry VTT module." --repository your-account/example-module
```

In a local clone, `npm ci` enables a Git pre-commit hook that formats staged files with Prettier.

Only three authored files contain the identity fields that need manual changes:

| File                       | Identity and metadata                                                                                   |
| -------------------------- | ------------------------------------------------------------------------------------------------------- |
| `src/module.json`          | Module id, title, version, author information, compatibility, and project URLs                          |
| `package.json`             | Matching package name and version, author information, and repository metadata                          |
| `src/scripts/constants.js` | Literal `MODULE_ID`, `MODULE_TITLE`, and `MODULE_VERSION`; paths and translation keys derive from these |

The module id must match the package name and `MODULE_ID`. The title must match `MODULE_TITLE`, and all three version fields must agree exactly. Keep these constants as exported string literals. The source checker rejects an inconsistent identity, and the rename utility refuses computed constants.

The rename command changes those three files and refreshes the generated root metadata in `package-lock.json`. It does not search and replace unrelated source, documentation, changelog history, or provenance. Use `--dry-run` to review the intended edits. Review author details before publishing. If editing the three files manually, regenerate the lockfile and commit it with the source changes.

Translation source uses the root key `__MODULE_ID__`. Build, watch, and hot mode replace that root structurally with the current id. Vite injects Sass `$module-id` for style scoping. Generic application classes and template filenames do not need renaming.

Copy `foundryconfig.example.json` to `foundryconfig.json` and set your local paths. Its `dataPath` is Foundry's **Data directory**, containing `modules`, `systems`, and `worlds`.

```sh
npm run dev
npm run link
```

The link command connects `dist/<module-id>/` to `Data/modules/<module-id>/`. Enable the module in a test world and reload Foundry. Open its settings window from the browser console using your actual module id:

```js
await game.modules.get("example-module").api.openSettings();
```

See [development](wiki/development.md) and [configuration](wiki/configuration.md) for local setup, identity validation, watch mode, compendiums, and project conventions.

## Source structure

```text
src/
  module.json                 Package metadata and module identity
  module.js                   Styles and lifecycle entry point
  lang/
    en.json                   English strings under __MODULE_ID__
  styles/
    module.scss               Sass styles with injected $module-id
  templates/
    module-settings.hbs       Reusable settings template
  assets/
    module-icon.svg           Original reusable artwork
  scripts/
    constants.js              Literal identity constants and derived paths
    api.js                    ModuleApi class and readiness contract
    module-registry.js        API attachment and guarded runtime socket alias
    settings.js               Client debug setting registration and access
    handlebars-helpers.js     Module-scoped Handlebars helper registry
    logger.js                 Module-scoped diagnostics
    wrappers.js               Optional libWrapper integration
    socket/
      module-socket.js        ModuleSocket over native Foundry queries
      handlers.js             Named operations and authorization policies
      socketlib-proxy.js      Optional instance-method compatibility adapter
    hooks/                    init, setup, and ready registration
    applications/
      module-settings.js      ModuleSettingsApplication
    lib/
      libwrapper-shim.js      Attributed optional fallback

build/                        Node.js development, build, and release scripts
tests/                        Built-in Node test runner suites
wiki/                         Configuration, development, runtime, and release guides
.github/workflows/            Checks and explicit publication workflows
.github/RELEASE_TEMPLATE.md    English release installation section
CHANGELOG.md                  Unreleased work and dated version history
foundryconfig.example.json    Portable local configuration example
upstream.json                 Template file hashes and workflow action pins
vite.config.js                JavaScript Vite configuration
```

`src/` contains the authored runtime and resources. The [development guide](wiki/development.md) lists the build commands and explains how to use them. The package declares `main: "module.js"`; Foundry loads the generated entry listed in `src/module.json.esmodules`.

### Filename guidelines

These conventions apply to files under `src/`.

- **Source files** use lowercase letters and hyphens between words, as in `settings-reset.js`.
- **Images, video, audio and other assets** should have filenames without whitespace. When an asset naming convention calls for it, replace spaces with underscores, as in `tavern_ambience.ogg`. Keep role suffixes such as `_PRT` and `_TKN`.

### Where to put media

The image and sound folders use Moulinette's publisher and pack layout. Here, `<module-id>` is the `id` in `src/module.json`, and `shared` is the media collection. When starting a new module, rename the example folder under both `images/custom/` and `sounds/custom/` to your module ID before adding files.

```text
src/assets/
|-- module-icon.svg  # Module icon
|-- images/custom/<module-id>/shared/
|   |-- actors/    # Portrait on an actor sheet (PC, NPC or creature)
|   |-- tokens/    # Token image shown on the scene
|   |-- maps/      # Scene background or battle map
|   |-- tiles/     # Image placed as a tile, such as a rug or a roof
|   |-- items/     # Item icons, including equipment and spells
|   |-- cards/     # Card faces and backs
|   `-- artwork/   # Journal illustrations, handouts and adventure covers
`-- sounds/custom/<module-id>/shared/
    |-- ambience/  # Looping background audio, such as rain
    |-- effects/   # One-shot sounds, such as a bell
    `-- music/     # Music tracks
```

#### Portrait and token filenames

Use the same base name for an actor's portrait and map token. Keep each image in its role folder and add the role suffix immediately before the extension. Prefer `_PRT` for portraits and `_TKN` for tokens, following the Token Variant Art examples `Dragon_PRT.png` and `Dragon_TKN.png`.

| Foundry image         | Preferred filename             | Alternative filename              |
| --------------------- | ------------------------------ | --------------------------------- |
| Actor sheet portrait  | `actors/harbor-guard_PRT.webp` | `actors/harbor-guard_Avatar.webp` |
| Prototype Token image | `tokens/harbor-guard_TKN.webp` | `tokens/harbor-guard_Token.webp`  |

If you use Token Variant Art, configure its **Portrait** and **Token** search filters to match the suffixes you use. For example, include `_PRT` in portrait searches and `_TKN` in token searches. [Token Variant Art search filters](https://github.com/Aedif/TokenVariants/wiki/Search-Filters)

With the module ID `atlas-library`, the installed token path is `modules/atlas-library/assets/images/custom/atlas-library/shared/tokens/harbor-guard_TKN.webp`.

Runtime sources are JavaScript ES modules. Use typed JSDoc and type-only JSDoc imports for declarations, so the module runs without a TypeScript compilation step. The initial template version was `14.0.0`.

### Where new functionality belongs

Keep lifecycle handlers short. They register or start components; the actual behavior belongs in the component that owns it.

Small shared services can live in `src/scripts/services/`. Larger features can group their service, hooks, and application under `src/scripts/features/<feature-name>/`. Add these directories when there is real code to put in them.

Keep system-specific assumptions and third-party integrations in dedicated files. Prefer public Foundry APIs and documented hooks. Pass dependencies explicitly when doing so makes the behavior easier to understand or test.

Keep the versioned guides in `wiki/` and Node development, build and release scripts in `build/`. Write documentation, comments, workflow labels and source translations in English. Use `ModuleSettingsApplication` with the registered client debug setting. Register custom Handlebars helpers in the module-scoped registry during `init`.

## Lifecycle and public API

See the [module API reference](wiki/api/api.md) for public methods, readiness, and examples for macros and integrations. Keep that page up to date when your module exposes new functionality.

The public API is **`game.modules.get(MODULE_ID).api`**. In module source, import `MODULE_ID` from `src/scripts/constants.js`; in the browser console, use the id from your manifest.

`ModuleApi` exposes `id`, `title`, `version`, `ready`, `status`, `error`, `whenReady`, `open()`, `openSettings()`, `getStatus()`, and the canonical `socket` service. Both opening methods display the settings application.

`init` registers the client debug setting, API, and named query handlers. `setup` reads saved settings and configures logging. `ready` preloads the template, activates the socket service, exposes the runtime alias, and resolves `whenReady`. Foundry does not await hook promises, so integrations must observe this readiness contract.

```js
const api = game.modules.get(MODULE_ID).api;
await api.whenReady;
await api.openSettings();

const socket = api.socket;
const status = await socket.executeAsGM("getStatus", {}, { timeout: 5000 });
console.log(status);
```

After readiness, while the service is active, the public convenience path is **`game.modules.get(MODULE_ID).socket`**. It refers to the same instance as `.api.socket`. The latter remains the canonical service path.

Foundry also uses `module.socket` as a manifest boolean. The runtime alias is installed only when the field can be safely replaced without changing manifest serialization. The source manifest retains its boolean; verify `toObject(true)` and `toJSON()` in a real Foundry smoke test. An unsupported field shape fails initialization instead of overwriting an unknown accessor.

### Native socket service

`ModuleSocket` uses [Foundry's registered queries](https://foundryvtt.com/api/v14/variables/CONFIG.queries.html), [User.query and User.queryMany](https://foundryvtt.com/api/v14/classes/foundry.documents.User.html#query), and the [active GM selection](https://foundryvtt.com/api/v14/classes/foundry.documents.collections.Users.html#activeGM). It implements no additional RPC transport and needs no socketlib dependency or fallback.

Register operations in `src/scripts/socket/handlers.js` using `register(action, handler, { authorize })`. Authorization defaults to GM callers. The included `getStatus` operation explicitly permits active users because it returns a read-only status snapshot. Handlers receive the canonical caller through core's query context; payload fields cannot replace that identity. The caller must also have Foundry's `QUERY_USER` permission.

The service provides `executeAsUser`, `executeAsGM`, `executeForUsers`, `executeForEveryone`, and `executeForOthers`. Multi-user calls preserve core's `Map<User, PromiseSettledResult>`, including individual failures. Timeouts bound waiting; do not treat a timeout as cancellation or automatically retry a mutating action.

See [runtime behavior](wiki/runtime.md) for exact signatures, result handling, authorization, lifecycle rules, and multiplayer smoke tests.

### Socketlib-style instance methods

Use the cached `SocketlibProxy` at **`game.modules.get(MODULE_ID).socket.compat`** after readiness, or through the canonical **`.api.socket.compat`** path:

```js
const api = game.modules.get(MODULE_ID).api;
await api.whenReady;
const socket = api.socket.compat;
const status = await socket.executeAsGM("getStatus");
```

The included `getStatus` action is registered on both interfaces. The proxy accepts variadic arguments and a registered handler name or function reference. Its `executeAsGM` and `executeAsUser` calls await results, including `undefined`. Its `executeFor*` broadcasts resolve after initiating queries and report later failures separately; they do not return the native service's per-user result map. The final argument is always handler data, never native timeout options.

This original adapter supports the documented socketlib instance methods. It adds no socketlib dependency, global, factory, readiness hook, wire protocol, or error-class emulation. The native `ModuleSocket` payload/options API remains unchanged. See the [socketlib migration guide](wiki/socketlib-migration.md) for registration, authorization, supported methods, and broadcast error reporting.

Reserve the `compat-` and `compat_` action prefixes for the adapter. A registered authorization policy must return `true` explicitly. Handlers receive a frozen sender context, and cleanup removes only registrations the instance owns. Use `onError` to handle recipient failures reported after a broadcast has started.

### Optional libWrapper integration

The integration is available for features that need to wrap a method. The starter itself does not wrap Foundry methods or require the lib-wrapper module.

Features that need the full libWrapper API should declare it as a dependency. The included fallback supports basic wrapping and does not provide the full API or conflict management. Preserve the wrapped function's return value and its `this` binding.

The bundled fallback and the optional full library have separate licenses. See [License](#license).

## Development commands

Generate declarations from the annotated JavaScript sources with `npm run types`. Run `npm run types:check` to compile an example consumer and `npm run docs` to generate the searchable HTML API reference. Both checks run in `npm run check`. See [the development guide](wiki/development.md#types-and-api-documentation).

| Command                                                           | Purpose                                                                 |
| ----------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `npm run dev`                                                     | Create one development build with source maps.                          |
| `npm run watch`                                                   | Rebuild while source and copied resources change.                       |
| `npm run hot`                                                     | Start Vite's local proxy to the running Foundry server.                 |
| `npm run stage`                                                   | Create a staging build.                                                 |
| `npm run build`                                                   | Create the production distribution.                                     |
| `npm run clean`                                                   | Clean managed build output while protecting live compendium data.       |
| `npm run link`                                                    | Link the built module into the configured Foundry Data directory.       |
| `npm run foundry -- --version 14`                                 | Launch a configured Foundry installation.                               |
| `npm run pack`                                                    | Build declared compendiums from source data.                            |
| `npm run unpack`                                                  | Extract declared compendiums back into editable source data.            |
| `npm run rename-module -- --help`                                 | Show the identity-change options.                                       |
| `npm run lint`                                                    | Check JavaScript and JSON/source conventions.                           |
| `npm run format:check`                                            | Check formatting without changing files.                                |
| `npm run format`                                                  | Format project text files.                                              |
| `npm test`                                                        | Run behavioral tests with Node's built-in test runner.                  |
| `npm run verify:package`                                          | Validate a built module and its manifest paths.                         |
| `npm run check`                                                   | Run lint, formatting, tests, build, and package verification.           |
| `npm run release:prepare -- --tag 14.1.1 --repository OWNER/REPO` | Prepare release assets for the given version.                           |
| `npm run upstream:check`                                          | Manually compare approved upstream files against the recorded baseline. |

In hot mode, CSS can update without a page reload. JavaScript and other module resources use a full reload so lifecycle hooks and wrappers are not registered twice. Ordinary watch mode updates the output on disk; reload Foundry to load the rebuilt JavaScript.

### Formatting

The Prettier configuration uses a 120-character print width, four-space default indentation, and two spaces for JavaScript, JSON, and YAML. Parser overrides cover stylesheets, HTML, and Handlebars, and the file patterns include `.yaml`, `.mjs`, and `.cjs`.

EditorConfig uses the same indentation rules. Generated output, the npm lockfile, local configuration, and the attributed libWrapper fallback are excluded from formatting. Markdown documentation, including the changelog, is checked. Run `npm run format` before `npm run check` when you change project files.

### Changelog

Maintain [CHANGELOG.md](CHANGELOG.md) for module users. Record meaningful changes under `Unreleased`, grouped into `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, or `Security` as needed. Explain the user-visible result and include migration instructions when a change requires action.

Keep `src/module.json`, `package.json`, and `MODULE_VERSION` in `src/scripts/constants.js` synchronized for regular development. Before publishing, move the applicable changes into a dated heading for the release version you intend to enter, such as `## [1.2.3] - 2026-11-19`, leaving `Unreleased` available for future work. Keep the newest version first. The release tag must match that changelog entry, but it does not have to match the source metadata versions. A prerelease such as `1.2.3-beta.1` needs its own dated entry.

Release preparation reads the entry for the exact manually requested version and refuses to publish changelog content from `Unreleased` or another version. The workflow includes that entry and the generated installation instructions in the release description while preserving maintainer text outside its managed sections. The packaged module also includes the changelog.

## Distribution and release assets

A build produces the complete module beneath its ID:

```text
dist/
  <module-id>/
    module.json
    module.js
    styles/
      module.css
    lang/
    templates/
    assets/
    wiki/
    LICENSE
    README.md
    CHANGELOG.md
```

Optional dependency chunks and declared compendium data are included when used. Source code, local configuration, build tools, and development dependencies are not part of the installable package.

The release preparation command builds in a separate staging directory and emits:

```text
artifacts/
  module.json
  module.zip
```

The ZIP retains the module directory:

```text
<module-id>/
  module.json
  module.js
  styles/
  lang/
  templates/
  assets/
  ...
```

The attached `module.json` and the manifest inside the ZIP must be byte-identical.

### Versioned downloads and the update feed

For a release tagged `1.2.3`, the generated manifest uses:

```json
{
    "version": "1.2.3",
    "manifest": "https://github.com/OWNER/REPOSITORY/releases/latest/download/module.json",
    "download": "https://github.com/OWNER/REPOSITORY/releases/download/1.2.3/module.zip"
}
```

`download` identifies the archive for that exact release. Stable releases use the latest stable manifest as their update feed. Prereleases point to the manifest attached to their own tag; choosing another prerelease or the stable channel is an explicit installation decision.

The manual publication workflow requires a complete version input such as `14.1.1` or `14.1.1-rc.1`. The selected version becomes the Git tag and the version of the generated release manifests without rewriting source metadata. A leading `v` is rejected rather than removed.

### Create a release or prerelease

Commit the intended changes and a dated changelog entry for the exact version you want to publish. In GitHub Actions, open **Create Release → Run workflow**, choose the source branch, select `stable` or `prerelease`, and enter the complete version without a `v` prefix. Stable versions omit the suffix; prereleases use one such as `-rc.1` or `-beta.1`. Both channels share the same validated build and publication jobs.

The workflow checks and packages the exact selected commit before creating its tag. It then creates a draft release, uploads and verifies both assets, and publishes the completed release. No tag or release needs to exist before the first run. Existing tags must already point to the same commit; published releases cannot be replaced. A failed upload leaves a draft that can be resumed from the same source revision.

Stable publication must advance the latest stable version. Prereleases are explicitly marked on GitHub and do not replace the stable update feed.

The **Check release notes in CHANGELOG.md** step runs before dependency installation. If it fails, open the run summary for the expected heading. For a manual release, commit the corrected notes and start a new run from that branch. Retrying the old run uses its original commit.

After publishing a stable GitHub release, submit its tagged manifest to the Foundry package directory and share the release on Discord manually if desired.

### Install a published release

To install a particular release, copy the URL of the **module.json asset attached to that release** and paste it into Foundry VTT's **Install Module → Manifest URL** field. That manifest downloads the ZIP attached to the same release.

To install the latest version, open the latest published release and use the `module.json` attached there.

For manual installation, download `module.zip` and extract it into `Data/modules/`. The archive already contains the correctly named module folder.

See [releasing](wiki/releasing.md) for the workflows, immutable source selection, tag creation, validation gates, release notes, and draft recovery.

## Tracking template updates

In a module created from this template, run `npm run upstream:check` to see which files have changed on [the JavaScript template’s main branch](https://github.com/p4535992/foundryvtt-module-template). The command compares template files with the hashes in `upstream.json`. Review the changes you want to bring into your module. See the [maintenance guide](wiki/upstream.md).

Keep the lockfile and workflow action pins aligned with reviewed revisions. When importing upstream changes, preserve local architectural decisions and update the reviewed file hashes in `upstream.json`. Run the declaration consumer and TypeDoc checks before publishing. Changes to build or release logic also need behavioral tests and package validation in a clean staging directory, separate from live development compendiums.

## Verification

Run `npm run check` before a release. The behavioral tests cover initialization, optional wrapping, safe local tooling, release manifests, archive layout, and packaging failures.

Build-time checks do not replace a Foundry runtime check. Test the module in a clean v14 world, open and close the settings window repeatedly, exercise its settings, check localization and console errors, and verify the installed ZIP rather than only the source tree. Add multiplayer and permission tests when a feature starts modifying shared documents.

## License

See **[Third-party notices](THIRD_PARTY_NOTICES.md)** for the shim’s MIT notice, the optional module’s LGPLv3 license, and Foundry’s platform terms.

- **Module template** — MIT License. Copyright (c) 2025 Derek Fredrickson. See the [project license](LICENSE).
- **Bundled libWrapper shim** — MIT License. Copyright © 2021 fvtt-lib-wrapper Rui Pinheiro. The template adapts the compatibility shim in `src/scripts/lib/libwrapper-shim.js`. See the [upstream shim license](https://github.com/ruipin/fvtt-lib-wrapper/blob/master/shim/LICENSE).
- **Optional libWrapper module** — the separately installed library uses the GNU Lesser General Public License, version 3. See the [libWrapper project](https://github.com/ruipin/fvtt-lib-wrapper) and its [license](https://github.com/ruipin/fvtt-lib-wrapper/blob/master/LICENSE).
- **Foundry Virtual Tabletop** — the platform has its own [End User License Agreement](https://foundryvtt.com/article/license/), including the Limited License for Package Development.

Keep upstream licenses and attribution notices in the repository and the distribution. Package metadata declares `main: "module.js"` and `license: "SEE LICENSE IN LICENSE"`. The license files contain the applicable terms.

### MIT terms for the template and bundled shim

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
