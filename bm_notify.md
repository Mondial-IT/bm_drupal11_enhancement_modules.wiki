# bm_notify

Lightweight notification system to display inline or dialog messages on AJAX-driven forms.

- **What it does**: Adds a NotifyCommand and JS/CSS to render styled status/warning/error/info toasts. Integrates with Blue Marloc AJAX forms (see `AjaxMessageFormBaseHowTo.md`).
- **Configuration**: None; include the library or use the provided services to add messages to an AjaxResponse.
- **When to use**: Prefer bm_notify for richer AJAX feedback instead of core messages when using Blue Marloc’s AJAX form patterns.
