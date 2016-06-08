class _`module.plugins.Plugin.` Base(core)

A Base class with log/config/db methods _all_ plugin types can use
`__init__`(_core_)

The whole SourceCode can be found here: [(SourceCode)](https://github.com/pyload/pyload/wiki/module.plugins.Plugin-(SourceCode))

Methods

| Name | Description |
| ----- |----- |
| `__init__`(core) |   |
| `delStorage`(key) |  Delete entry in db |
| `getConf`(option) |  see getConfig |
| `getConfig`(option) |  Returns config value for current plugin |
| `getStorage`([key, default]) |  Retrieves saved value or dict of all saved entries if key is None |
| `logDebug`(*args) |   |
| `logError`(*args) |   |
| `logInfo`(*args) |   |
| `logWarning`(*args) |   |
| `retrieve`(*args, **kwargs) |  same as getStorage |
| `setConf`(option, value) |  see setConfig |
| `setConfig`(option, value) |  Set config value for current plugin |
| `setStorage`(key, value) |  Saves a value persistently to the database |
| `store`(key, value) |  same as setStorage |

The whole SourceCode can be found here: [(SourceCode)](https://github.com/pyload/pyload/wiki/module.plugins.Plugin-(SourceCode))

***
####` core `= None 

Core instance
***
####` log `= None 
logging instance
***
####`config `= None

core config
***
####`setConf`(_option_, _value_)

see setConfig
***
####`setConfig`(_option_, _value_)

Set config value for current plugin

Parameters: 

* **option** –
* **value** –

Returns:  
***
####`getConf`(_option_)

see getConfig
***
####`getConfig`(_option_)

Returns config value for current plugin

Parameters:  **option** – 
Returns:
***
####`setStorage`(_key_, _value_)

Saves a value persistently to the database
***
####`store`(_key_, _value_)

same as setStorage
***
####`getStorage`(_key=None_, _default=None_)

Retrieves saved value or dict of all saved entries if key is None
***
####`retrieve`(_*args_, _**kwargs_)

same as getStorage
***
####`delStorage`(_key_)

Delete entry in db