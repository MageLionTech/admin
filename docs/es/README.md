<!--
Copyright (c) 2026-present Rubén García Rodela
Licensed under the Open Software License version 3.0
SPDX-License-Identifier: OSL-3.0
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="../header-light.svg">
  <img src="../header-light.svg" alt="MageLion Admin" width="324">
</picture>

**Idiomas:** [English](../../README.md) | Español

Base de administración para los módulos MageLion. Registra el menú `MageLion::magelion_main` y la pestaña `magelion_tab` de **Tiendas → Configuración**. Los módulos que los usan declaran `MageLion_Admin` en su secuencia y definen sus propias entradas, secciones y permisos.

El logo `view/adminhtml/web/images/menu-logo.svg` se usa en la barra lateral (22 px), junto al título del menú desplegado (34 px) y junto al título `MAGELION EXTENSIONS` de la barra lateral de Configuración (22 px).

La pestaña de configuración `magelion_tab` incluye un buscador (renderizado por `view/adminhtml/templates/section/search.phtml`) que filtra sus secciones por nombre, sin distinguir mayúsculas ni acentos. Está activado por defecto mediante `magelion_admin/general/show_search` (`1`); ponlo a `0` para ocultar el buscador.

El paquete Composer es `magelion/admin` ([repositorio VCS](https://github.com/MageLionTech/admin)). Desde la raíz de Magento, habilita `MageLion_Admin` con `bin/magento module:enable MageLion_Admin` y ejecuta `bin/magento setup:upgrade`. Cada módulo debe registrarse una sola vez.
