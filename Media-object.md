The Media object is contained by the [[modio::Mod]] object and lists links to videos, 3d models and images associated to a mod.

```c++
class Media
{
public:
  std::vector<std::string> youtube;
  std::vector<std::string> sketchfab;
  std::vector<Image> images;
};
```

API schema: [Mod Object](https://docs.mod.io/#mod-object)

C compatible base object: [[ModioMedia]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| youtube   | `Array<String>` | Youtube links vector |
| sketchfab | `Array<String>` | Sketchfab links vector |
| images    | `Array<Image>` | [[Image object]] object vector |