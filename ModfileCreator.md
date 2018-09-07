Object needed to create a [[modio::Modfile]] using the [[addModfile|Modfiles#addmodfile]] method.

# ModfileCreator

```c++
ModfileCreator::ModfileCreator()
```

ModfileCreator constructor.

# setPath

```c++
Void ModfileCreator::setPath(path:String)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | `const std::string& path` | Local mod directory path. |

# setVersion

```c++
Void ModfileCreator::setVersion(version:String)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| version | `const std::string& path` | The release version this file represents. |

# setChangelog

```c++
Void ModfileCreator::setChangelog(changelog:String)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| changelog | `const std::string& path` | List of all changes in this file release. |

# setActive

```c++
Void ModfileCreator::setActive(active:Bool)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| active | `bool` | Indicates if the file is accessible to public. |

# setFilehash

```c++
Void ModfileCreator::setFilehash(filehash:String)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filehash | `const std::string&` | MD5 hash of the modfile. |