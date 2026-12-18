# Foundry VTT Module Template

![Latest Release Download Count](https://img.shields.io/github/downloads/p4535992/foundryvtt-module-template/latest/module.zip?color=2b82fc&label=DOWNLOADS&style=for-the-badge)
[![Forge Installs](https://img.shields.io/badge/dynamic/json?label=Forge%20Installs&query=package.installs&suffix=%25&url=https%3A%2F%2Fforge-vtt.com%2Fapi%2Fbazaar%2Fpackage%2Ffoundryvtt-module-template&colorB=006400&style=for-the-badge)](https://forge-vtt.com/bazaar#package=foundryvtt-module-template)
![Foundry Core Compatible Version](https://img.shields.io/badge/dynamic/json.svg?url=https%3A%2F%2Fraw.githubusercontent.com%2Fp4535992%2Ffoundryvtt-module-template%2Fmain%2Fsrc%2Fmodule.json&label=Foundry%20Version&query=$.compatibility.verified&colorB=orange&style=for-the-badge)
![Latest Version](https://img.shields.io/badge/dynamic/json.svg?url=https%3A%2F%2Fraw.githubusercontent.com%2Fp4535992%2Ffoundryvtt-module-template%2Fmain%2Fsrc%2Fmodule.json&label=Latest%20Release&prefix=v&query=$.version&colorB=red&style=for-the-badge)
[![Foundry Hub Endorsements](https://img.shields.io/endpoint?logoColor=white&url=https%3A%2F%2Fwww.foundryvtt-hub.com%2Fwp-json%2Fhubapi%2Fv1%2Fpackage%2Ffoundryvtt-module-template%2Fshield%2Fendorsements&style=for-the-badge)](https://www.foundryvtt-hub.com/package/foundryvtt-module-template/)
![GitHub all releases](https://img.shields.io/github/downloads/p4535992/foundryvtt-module-template/total?style=for-the-badge)

[![JavaScript](https://img.shields.io/badge/source-JavaScript-f7df1e)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Vite](https://img.shields.io/badge/build-Vite-646cff)](https://vite.dev/guide/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

<!--
Maintainers and AI assistants, keep this README focused on using the module.
Follow wiki/development.md#readme-guidelines for all projects based on this template.
-->

## Summary

Use this JavaScript template to create a module for Foundry VTT 14. It includes a working settings window, a public API for macros and integrations, and support for communication between players and the GM.

> **Working in TypeScript?** Use the [TypeScript template](https://github.com/p4535992/foundryvtt-module-template-ts).
>
> **Working with Svelte?** Use the [Svelte template](https://github.com/p4535992/foundryvtt-module-template-svelte).
>
> This repository is the **JavaScript** version.

[Create your module](wiki/development.md#create-your-module) · [Browse the guides](wiki/README.md) · [Explore the API](wiki/api/api.md)

## Features

- Players can turn on diagnostic logging for their own client from the module settings.
- GMs can choose **Configure Settings → your module → Reset settings to default**. After confirmation, Foundry resets the module’s visible world settings and the current user’s personal settings.
- Macros and integrations can check whether the module is ready, open its settings and request status from the GM.
- The template supports optional [libWrapper](https://github.com/ruipin/fvtt-lib-wrapper) integration and works without it.

## Installation

Use Foundry’s add-on browser when the module is listed there. You can also install it manually.

1. Copy the [template manifest URL](https://raw.githubusercontent.com/p4535992/foundryvtt-module-template/main/src/module.json). For a specific release, use the link to its `module.json` asset.
2. Open **Setup → Add-on Modules → Install Module** in Foundry.
3. Paste the link into **Manifest URL** and select **Install**.
4. Open your world and enable the module under **Manage Modules**.

For an offline installation, extract the release’s `module.zip` into `Data/modules/` and enable the module in your world.

## Issues

To report a bug or request a feature, visit the project’s [GitHub Issues page](https://github.com/p4535992/foundryvtt-module-template/issues) and search for similar issues. If you don’t find a match, select **New issue**.

## License

See **[Third-party notices](THIRD_PARTY_NOTICES.md)** for the shim’s MIT notice, the optional module’s LGPLv3 license, and Foundry’s platform terms.

- **Module template** — MIT License. Copyright (c) 2025 Derek Fredrickson. See the [project license](LICENSE).
- **Bundled libWrapper shim** — MIT License. Copyright © 2021 fvtt-lib-wrapper Rui Pinheiro. See the [upstream shim license](https://github.com/ruipin/fvtt-lib-wrapper/blob/master/shim/LICENSE).
- **Optional libWrapper module** — the separately installed library uses the GNU Lesser General Public License, version 3. See the [libWrapper project](https://github.com/ruipin/fvtt-lib-wrapper) and its [license](https://github.com/ruipin/fvtt-lib-wrapper/blob/master/LICENSE).
- **Foundry Virtual Tabletop** — the platform has its own [End User License Agreement](https://foundryvtt.com/article/license/), including the Limited License for Package Development.

Keep the licenses and attribution notices with any copy you distribute.

### MIT terms for the template and bundled shim

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
