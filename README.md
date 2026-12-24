<!--
Copyright (c) 2026-present Rubén García Rodela
Licensed under the Open Software License version 3.0
SPDX-License-Identifier: OSL-3.0
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/header-light.svg">
  <img src="docs/header-light.svg" alt="MageLion Admin" width="324">
</picture>

**Languages:** English | [Español](docs/es/README.md)

Administration base for the MageLion modules. It registers the `MageLion::magelion_main` menu and the `magelion_tab` tab under **Stores → Configuration**. Modules that use it declare `MageLion_Admin` in their sequence and define their own entries, sections, and permissions.

The `view/adminhtml/web/images/menu-logo.svg` logo is used in the sidebar (22 px), next to the expanded menu title (34 px), and next to the `MAGELION EXTENSIONS` title in the Configuration sidebar (22 px).

The `magelion_tab` configuration tab includes a search box (rendered by `view/adminhtml/templates/section/search.phtml`) that filters its sections by name, ignoring case and accents. It is enabled by default through `magelion_admin/general/show_search` (`1`); set it to `0` to hide the search box.

The Composer package is `magelion/admin` ([VCS repository](https://github.com/MageLionTech/admin)). From the Magento root, enable `MageLion_Admin` with `bin/magento module:enable MageLion_Admin` and run `bin/magento setup:upgrade`. Each module must be registered only once.
