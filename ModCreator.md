Object needed to create a [[modio::Mod]] using the [[addMod|Mods#addmod]] method.

# ModCreator

```c++
ModCreator::ModCreator()
```

ModCreator constructor.

# setVisible

```c++
Void ModCreator::setVisible(visible:Int)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| visible | `Int` | [[Mod visibility]] value. |

# setMaturityOption

```c++
Void setMaturityOption(maturity_option:Int)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| maturity_option | `Int` | [[Maturity option]] value. |

# setLogoPath

```c++
Void ModCreator::setLogoPath(logo_path:String)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| logo_path | `String` | Logo local path. |

# setName

```c++
Void ModCreator::setName(name:String)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | `String` | Name of the mod. |

# setNameid

```c++
Void ModCreator::setNameid(nameid:String)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| nameid | `String` | Unique SEO-friendly mod uri. |

# setSummary

```c++
Void ModCreator::setSummary(summary:String)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| summary | `const std::string&` | Brief summary of the mod. |

# setDescription

```c++
Void ModCreator::setDescription(description:String)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| description | `String` | Description of the mod. |

# setHomepage

```c++
Void ModCreator::setHomepage(homepage:String)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| homepage | `String` | Mod homepage URL. |

# setMetadata

```c++
Void ModCreator::setMetadataBlob(metadata_blob:String)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| metadata_blob | `String` | Metadata for the mod. |

# addTag

```c++
Void ModCreator::addTag(tag:String)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | `String` | Add a tag to the mod. |