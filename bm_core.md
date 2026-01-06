# bm_core

Shared foundation library for the Blue Marloc enhancement suite.

- **What it does**: Provides common services (e.g., AJAX messaging base forms, utilities), base libraries, and shared UI assets used by other enhancement modules.
- **Dependencies/usage**: Required by several sibling modules; load it before others that declare it. Supplies the `AjaxMessageFormBase` pattern documented in `AjaxMessageFormBaseHowTo.md`.
- **Configuration**: None directly; it is a library module.
- **When to use**: Always keep enabled when using any of the bm_drupal_enhancement_modules to ensure shared services are available.
