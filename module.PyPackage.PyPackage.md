_class _`module.PyPackage.``PyPackage`(_manager_, _id_, _name_, _folder_, _site_, _password_, _queue_, _order_)

Represents a package object at runtime

`__init__`(_manager_, _id_, _name_, _folder_, _site_, _password_, _queue_, _order_)


The whole SourceCode can be found here: [(SourceCode)](https://github.com/pyload/pyload/wiki/module.PyPackage-(SourceCode))

***
Methods

| Name | Description |
| ----- | ----- |
| `__init__`(manager, id, name, folder, site, ...) |   |
| `delete`() |   |
| `getChildren`() |  get information about contained links |
| `notifyChange`() |   |
| `release`() |  sync and delete from cache |
| `sync`() |  sync with db |
| `toDict`() |  Returns a dictionary representation of the data. |

The whole SourceCode can be found here: [(SourceCode)](https://github.com/pyload/pyload/wiki/module.PyPackage-(SourceCode))


***
Attributes

folder
***

####`toDict`()

Returns a dictionary representation of the data.

**`Returns:`** |dict: {id: { attr: value }}

***
####`getChildren`()

get information about contained links

***
####`sync`()

sync with db

***
####`release`()

sync and delete from cache
