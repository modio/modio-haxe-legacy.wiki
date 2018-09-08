The Mod structure is returned by the [[Mods]] functions. They represent mods created by the mod.io users.

API schema: [Mod Object](https://docs.mod.io/#mod-object)

| Name | Type | Description |
| ---- | ---- | ----------- |
| id                    | `u32` | Unique mod identifier |
| game_id               | `u32` | Unique game identifier |
| status                | `u32` | Status of the mod. See [[Status]] |
| visible               | `u32` | [[Mod visibility]] |
| status                | `u32` | Mod [[Status]] |
| date_added            | `long` | Unix timestamp of date registered |
| date_updated          | `long` | Unix timestamp of date last updated |
| date_live             | `long` | Unix timestamp of date when set live |
| homepage_url          | `std::string` | Mod homepage URL |
| name                  | `std::string` | Name of the mod |
| nameid                | `std::string` | Unique SEO-friendly mod uri |
| summary               | `std::string` | Brief summary of the mod |
| description           | `std::string` | Description of the mod |
| description_plaintext | `std::string` | Description of the mod converted into plaintext |
| metadata_blob         | `std::string` | Metadata for the mod |
| profile_url           | `std::string` | Official website url for the mod |
| logo                  | `modio::Logo` | [[modio::Logo]] object containing logo data |
| submitted_by          | `modio::User` | [[modio::User]] object containing user data |
| modfile               | `modio::Modfile` | [[modio::Modfile]] object containing file data |
| media                 | `modio::Media` | [[modio::Media]] object containing media data |
| stats                 | `modio::Stats` | [[modio::Stats]] object containing stats data. |
| tags                  | `std::vector<modio::Tag>` | [[modio::Tag]] vector containing tags data |
| metadata_kvps         | `std::vector<MetadataKVP>` | [[modio::MetadataKVP]] vector containing metadata key value pairs |