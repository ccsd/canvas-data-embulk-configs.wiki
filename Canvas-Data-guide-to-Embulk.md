Welcome to the canvas-data-embulk-configs wiki!

This page will attempt to provide more localized context for managing Canvas Data with Embulk

## Definitions and Defaults


### Deprecated fields
Canvas Data releases new versions with fields marked as deprecated.
> [Deprecated] No longer used in Canvas, will always be NULL.

Since this data will always be null, we use the config files to completely remove them.

This may cause breaking issues for users who currently import these fields, but the config files remove, and deprecate these fields using the column filter plugin, and ```# code comments```. see submission_dim