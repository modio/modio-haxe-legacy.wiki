API schema: n/a

| Name | Type | Description |
| ---- | ---- | ----------- |
| state            | `Int` | See [[Mod State]] constants. |
| mod_id           | `Int` | Unique mod identifier. |
| current_progress | `Int` | Number of bytes downloaded. |
| total_size       | `Int` | Total number of bytes. |
| path             | `String` | Mod's local path. |
| modfile_creator  | `ModfileCreator` | [[ModfileCreator]] object. |