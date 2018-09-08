API schema: n/a

| Name | Type | Description |
| ---- | ---- | ----------- |
| state            | `Int` | See [[Mod State]] constants. |
| mod_id           | `Int` | Unique mod identifier. |
| current_progress | `Int` | Number of bytes downloaded. |
| total_size       | `Int` | Total number of bytes. |
| url              | `String` | Mod's binary URL. |
| path             | `String` | Local path where the mod will be installed. |
| mod              | `Mod` | [[Mod object]]. |