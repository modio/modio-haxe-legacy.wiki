The QueuedModDownload structure is returned by the [[Uploads]] functions. They represent mods to be uploaded to mod.io.

API schema: n/a

| Name | Type | Description |
| ---- | ---- | ----------- |
| state            | `u32` | See [[Mod State]] constants. |
| mod_id           | `u32` | Unique mod identifier. |
| current_progress | `double` | Number of bytes downloaded. |
| total_size       | `double` | Total number of bytes. |
| path             | `std::string` | Mod's local path. |
| modfile_creator  | `modio::ModfileCreator` | [[ModfileCreator]] object. |