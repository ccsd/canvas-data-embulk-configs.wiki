This page will attempt to provide more context for managing and detailing configuration options.

### Deprecated fields
Canvas Data releases new versions with fields marked as deprecated.
> [Deprecated] No longer used in Canvas, will always be NULL.

Since this data will always be null, the config files can completely remove them.

This may cause breaking issues for users who currently import these fields, but the config files remove, and deprecate these fields using the column filter plugin, and ```# code comments```. see [submission_dim](https://github.com/ccsd/canvas-data-embulk-configs/blob/v4.3.2/mssql/submission_dim.yml.liquid#L45)
