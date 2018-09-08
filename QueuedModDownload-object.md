The QueuedModDownload structure is returned by the [[Downloads]] functions. They represent mods to be installed locally.

API schema: n/a

| Name | Type | Description |
| ---- | ---- | ----------- |
| state            | `u32` | See [[Mod State]] constants. |
| mod_id           | `u32` | Unique mod identifier. |
| current_progress | `double` | Number of bytes downloaded. |
| total_size       | `double` | Total number of bytes. |
| url              | `std::string` | Mod's binary URL. |
| path             | `std::string` | Local path where the mod will be installed. |
| mod              | `modio::Mod` | [[Mod object]]. |