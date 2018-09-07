The InstalledMod structure is returned by the [[Downloads]] functions. They represent mods locally installed by the mod.io users.

API schema: n/a

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id     | `u32` | Unique mod identifier. |
| modfile_id | `u32` | Unique modfile identifier. |
| updated_at | `u32` | Unix timestamp of date mod was updated. |
| path       | `std::string` | Local directory installation path. |
| mod        | `modio::Mod` | [[modio::Mod]] object stored on cache. |