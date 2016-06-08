
`class module.Api.Api(core)`

**pyLoads API**

This is accessible either internal via core.api or via thrift backend.

see Thrift specification file remote/thriftbackend/pyload.thrift for information about data structures and what methods are usuable with rpc.

Most methods requires specific permissions, please look at the source code if you need to know. These can be configured via webinterface. Admin user have all permissions, and are the only ones who can access the methods with no specific permission.

`__init__(core)`

You can find the whole Sourcecode here: [(source)](https://github.com/pyload/pyload/wiki/module.Api-(SourceCode)) 

| Name | Discription |
| ----- | ---- |
| `__init__`(core) |   |
| `addFiles`(pid,&nbsp;links) |  Adds files to specific package. |
| `addPackage`(name,&nbsp;links[,&nbsp;dest]) |  Adds a package, with links to desired destination. |
| `call`(info) |  Calls a service (a method in hook plugin). |
| `changePassword`(user,&nbsp;oldpw,&nbsp;newpw) |  changes password for specific user |
| `checkAndAddPackages`(links[,&nbsp;dest]) |  Checks online status, retrieves names, and will add packages. |
| `checkAuth`(username,&nbsp;password[,&nbsp;remoteip]) |  Check authentication and returns details |
| `checkOnlineStatus`(urls) |  initiates online status check |
| `checkOnlineStatusContainer`(urls,&nbsp;container,&nbsp;data) |  checks online status of urls and a submited container file |
| `checkURLs`(urls) |  Gets urls and returns pluginname mapped to list of matches urls. |
| `deleteFiles`(fids) |  Deletes several file entries from pyload. |
| `deleteFinished`() |  Deletes all finished files and completly finished packages. |
| `deletePackages`(pids) |  Deletes packages and containing links. |
| `freeSpace`() |  Available free space at download directory in bytes |
| `generateAndAddPackages`(links[,&nbsp;dest]) |  Generates and add packages |
| `generatePackages`(links) |  Parses links, generates packages names from urls |
| `getAccountTypes`() |  All available account types. |
| `getAccounts`(refresh) |  Get information about all entered accounts. |
| `getAllInfo`() |  Returns all information stored by hook plugins. |
| `getAllUserData`() |  returns all known user and info |
| `getCaptchaTask`([exclusive]) |  Returns a captcha task |
| `getCaptchaTaskStatus`(tid) |  Get information about captcha task |
| `getCollector`() |  same as getQueue for collector. |
| `getCollectorData`() |  same as getQueueData for collector. |
| `getConfig`() |  Retrieves complete config of core. |
| `getConfigDict`() |  Retrieves complete config in dict format, not for RPC. |
| `getConfigValue`(category,&nbsp;option[,&nbsp;section]) |  Retrieve config value. |
| `getEvents`(uuid) |  Lists occured events, may be affected to changes in future. |
| `getFileData`(fid) |  Get complete information about a specific file. |
| `getFileOrder`(pid) |  Information about file order within package. |
| `getInfoByPlugin`(plugin) |  Returns information stored by a specific plugin. |
| `getLog`([offset]) |  Returns most recent log entries. |
| `getPackageData`(pid) |  Returns complete information about package, and included files. |
| `getPackageInfo`(pid) |  Returns information about package, without detailed information about containing files |
| `getPackageOrder`(destination) |  Returns information about package order. |
| `getPluginConfig`() |  Retrieves complete config for all plugins. |
| `getPluginConfigDict`() |  Plugin config as dict, not for RPC. |
| `getQueue`() |  Returns info about queue and packages, **not** about files, see getQueueData or getPackageData instead. |
| `getQueueData`() |  Return complete data about everything in queue, this is very expensive use it sparely. |
| `getServerVersion`() |  pyLoad Core version |
| `getServices`() |  A dict of available services, these can be defined by hook plugins. |
| `getUserData`(username,&nbsp;password) |  similar to checkAuth but returns UserData thrift type |
| `hasService`(plugin,&nbsp;func) |  Checks wether a service is available. |
| `isAuthorized`(func,&nbsp;userdata) |  checks if the user is authorized for specific method |
| `isCaptchaWaiting`() |  Indicates wether a captcha task is available |
| `isTimeDownload`() |  Checks if pyload will start new downloads according to time in config. |
| `isTimeReconnect`() |  Checks if pyload will try to make a reconnect |
| `kill`() |  Clean way to quit pyLoad |
| `login`(username,&nbsp;password[,&nbsp;remoteip]) |  Login into pyLoad, this **must** be called when using rpc before any methods can be used. |
| `moveFiles`(fids,&nbsp;pid) |  Move multiple files to another package |
| `movePackage`(destination,&nbsp;pid) |  Set a new package location. |
| `orderFile`(fid,&nbsp;position) |  Gives a new position to a file within its package. |
| `orderPackage`(pid,&nbsp;position) |  Gives a package a new position. |
| `parseURLs`([html,&nbsp;url]) |  Parses html content or any arbitaty text for links and returns result of checkURLs |
| `pauseServer`() |  Pause server: Tt wont start any new downloads, but nothing gets aborted. |
| `pollResults`(rid) |  Polls the result available for ResultID |
| `pullFromQueue`(pid) |  Moves package from Queue to Collector. |
| `pushToQueue`(pid) |  Moves package from Collector to Queue. |
| `recheckPackage`(pid) |  Proofes online status of all files in a package, also a default action when package is added. |
| `removeAccount`(plugin,&nbsp;account) |  Remove account from pyload. |
| `restart`() |  Restart pyload core |
| `restartFailed`() |  Restarts all failed failes. |
| `restartFile`(fid) |  Resets file status, so it will be downloaded again. |
| `restartPackage`(pid) |  Restarts a package, resets every containing files. |
| `setCaptchaResult`(tid,&nbsp;result) |  Set result for a captcha task |
| `setConfigValue`(category,&nbsp;option,&nbsp;value[,&nbsp;...]) |  Set new config value. |
| `setPackageData`(pid,&nbsp;data) |  Allows to modify several package attributes. |
| `setPackageName`(pid,&nbsp;name) |  Renames a package. |
| `setUserPermission`(user,&nbsp;permission,&nbsp;role) |   |
| `statusDownloads`() |  Status off all currently running downloads. |
| `statusServer`() |  Some general information about the current status of pyLoad. |
| `stopAllDownloads`() |  Aborts all running downloads. |
| `stopDownloads`(fids) |  Aborts specific downloads. |
| `togglePause`() |  Toggle pause state. |
| `toggleReconnect`() |  Toggle reconnect activation. |
| `unpauseServer`() |  Unpause server: New Downloads will be started. |
| `updateAccount`(plugin,&nbsp;account[,&nbsp;password,&nbsp;...]) |  Changes pw/options for specific account. |
| `uploadContainer`(filename,&nbsp;data) |  Uploads and adds a container file to pyLoad. |  

You can find the whole Sourcecode here: [(source)](https://github.com/pyload/pyload/wiki/module.Api-(SourceCode)) 


***
####`getConfigValue`(_category_, _option_, _section='core'_)

Retrieve config value.

**`Parameters:`** 
* **category** – name of category, or plugin
* **option** – config option
* **section** – ‘plugin’ or ‘core’

**`Returns:`** config value as string

 
***
####`setConfigValue`(_category_, _option_, _value_, _section='core'_)

Set new config value.

**`Parameters:`** 
* **category** –
* **option** –
* **value** – new config value
* **section** – ‘plugin’ or ‘core
 
***
####`getConfig`()

Retrieves complete config of core.

**Returns:**
  list of ConfigSection 
***
####`getConfigDict`()

Retrieves complete config in dict format, not for RPC.

**Returns:**
  dict 
***
####`getPluginConfig`()

Retrieves complete config for all plugins.

**Returns:**
  list of ConfigSection 
***
####`getPluginConfigDict`()

Plugin config as dict, not for RPC.

**Returns:**
  dict 
***
####`pauseServer`()

Pause server: Tt wont start any new downloads, but nothing gets aborted.
***
####`unpauseServer`()

Unpause server: New Downloads will be started.
***
####`togglePause`()

Toggle pause state.

**Returns:**
  new pause state 
***
####`toggleReconnect`()

Toggle reconnect activation.

**Returns:**
  new reconnect state 
***
####`statusServer`()

Some general information about the current status of pyLoad.

**Returns:**
  ServerStatus 
***
####`freeSpace`()

Available free space at download directory in bytes
***
####`getServerVersion`()

pyLoad Core version
***
####`kill`()

Clean way to quit pyLoad
***
####`restart`()

Restart pyload core
***
####`getLog`(_offset=0_)

Returns most recent log entries.

**Parameters:**  **offset** – line offset
**`Returns:`** List of log entries 
***
####`isTimeDownload`()

Checks if pyload will start new downloads according to time in config.

**Returns:**
  bool 
***
####`isTimeReconnect`()

Checks if pyload will try to make a reconnect

**Returns:**
  bool 
***
####`statusDownloads`()

Status off all currently running downloads.

**Returns:**
  list of DownloadStatus 
***
####`addPackage`(_name_, _links_, _dest=1_)

Adds a package, with links to desired destination.

**`Parameters:`** 
* **name** – name of the new package
* **links** – list of urls
* **dest** – Destination
**Returns:**
 
package id of the new package

 
***
####`parseURLs`(_html=None_, _url=None_)

Parses html content or any arbitaty text for links and returns result of checkURLs

**Parameters:**  **html** – html source
**`Returns:`**  
***
####`checkURLs`(_urls_)

Gets urls and returns pluginname mapped to list of matches urls.

**Parameters:**  **urls** – 
**`Returns:`** {plugin: urls} 
***
####`checkOnlineStatus`(_urls_)

initiates online status check

**Parameters:**  **urls** – 
**`Returns:`** initial set of data as OnlineCheck instance containing the result id 
***
####`checkOnlineStatusContainer`(_urls_, _container_, _data_)

checks online status of urls and a submited container file

**`Parameters:`** 
* **urls** – list of urls
* **container** – container file name
* **data** – file content
**Returns:**
 
online check

 
***
####`pollResults`(_rid_)

Polls the result available for ResultID

**Parameters:**  **rid** – ResultID
**`Returns:`** OnlineCheck, if rid is -1 then no more data available 
***
####`generatePackages`(_links_)

Parses links, generates packages names from urls

**Parameters:**  **links** – list of urls
**`Returns:`** package names mapped to urls 
***
####`generateAndAddPackages`(_links_, _dest=1_)

Generates and add packages

**`Parameters:`** 
* **links** – list of urls
* **dest** – Destination
**Returns:**
 
list of package ids

 
***
####`checkAndAddPackages`(_links_, _dest=1_)

Checks online status, retrieves names, and will add packages. Because of this packages are not added immediatly, only for internal use.

**`Parameters:`** 
* **links** – list of urls
* **dest** – Destination
**Returns:**
 
None

 
***
####`getPackageData`(_pid_)

Returns complete information about package, and included files.

**Parameters:**  **pid** – package id
**`Returns:`** PackageData with .links attribute 
***
####`getPackageInfo`(_pid_)

Returns information about package, without detailed information about containing files

**Parameters:**  **pid** – package id
**`Returns:`** PackageData with .fid attribute 
***
####`getFileData`(_fid_)

Get complete information about a specific file.

**Parameters:**  **fid** – file id
**`Returns:`** FileData 
***
####`deleteFiles`(_fids_)

Deletes several file entries from pyload.

**Parameters:**  **fids** – list of file ids 
***
####`deletePackages`(_pids_)

Deletes packages and containing links.

**Parameters:**  **pids** – list of package ids 
***
####`getQueue`()

Returns info about queue and packages, **not** about files, see getQueueData or getPackageData instead.

**Returns:**
  list of PackageInfo 
***
####`getQueueData`()

Return complete data about everything in queue, this is very expensive use it sparely. See getQueue for alternative.

**Returns:**
  list of PackageData 
***
####`getCollector`()

same as getQueue for collector.

**Returns:**
  list of PackageInfo 
***
####`getCollectorData`()

same as getQueueData for collector.

**Returns:**
  list of PackageInfo 
***
####`addFiles`(_pid_, _links_)

Adds files to specific package.

**`Parameters:`** 
* **pid** – package id
* **links** – list of urls
 
***
####`pushToQueue`(_pid_)

Moves package from Collector to Queue.

**Parameters:**  **pid** – package id 
***
####`pullFromQueue`(_pid_)

Moves package from Queue to Collector.

**Parameters:**  **pid** – package id 
***
####`restartPackage`(_pid_)

Restarts a package, resets every containing files.

**Parameters:**  **pid** – package id 
***
####`restartFile`(_fid_)

Resets file status, so it will be downloaded again.

**Parameters:**  **fid** – file id 
***
####`recheckPackage`(_pid_)

Proofes online status of all files in a package, also a default action when package is added.

**Parameters:**  **pid** – 
**`Returns:`**  
***
####`stopAllDownloads`()

Aborts all running downloads.
***
####`stopDownloads`(_fids_)

Aborts specific downloads.

**Parameters:**  **fids** – list of file ids
**`Returns:`**  
***
####`setPackageName`(_pid_, _name_)

Renames a package.

**`Parameters:`** 
* **pid** – package id
* **name** – new package name
 
***
####`movePackage`(_destination_, _pid_)

Set a new package location.

**`Parameters:`** 
* **destination** – Destination
* **pid** – package id
 
***
####`moveFiles`(_fids_, _pid_)

Move multiple files to another package

**`Parameters:`** 
* **fids** – list of file ids
* **pid** – destination package
**Returns:**
 
 
***
####`uploadContainer`(_filename_, _data_)

Uploads and adds a container file to pyLoad.

**`Parameters:`** 
* **filename** – filename, extension is important so it can correctly decrypted
* **data** – file content
 
***
####`orderPackage`(_pid_, _position_)

Gives a package a new position.

**`Parameters:`** 
* **pid** – package id
* **position** –
 
***
####`orderFile`(_fid_, _position_)

Gives a new position to a file within its package.

**`Parameters:`** 
* **fid** – file id
* **position** –
 
***
####`setPackageData`(_pid_, _data_)

Allows to modify several package attributes.

**`Parameters:`** 
* **pid** – package id
* **data** – dict that maps attribute to desired value
 
***
####`deleteFinished`()

Deletes all finished files and completly finished packages.

**Returns:**
  list of deleted package ids 
***
####`restartFailed`()

Restarts all failed failes.
***
####`getPackageOrder`(_destination_)

Returns information about package order.

**Parameters:**  **destination** – Destination
**`Returns:`** dict mapping order to package id 
***
####`getFileOrder`(_pid_)

Information about file order within package.

**Parameters:**  **pid** – 
**`Returns:`** dict mapping order to file id 
***
####`isCaptchaWaiting`()

Indicates wether a captcha task is available

**Returns:**
  bool 
***
####`getCaptchaTask`(_exclusive=False_)

Returns a captcha task

**Parameters:**  **exclusive** – unused
**`Returns:`** CaptchaTask 
***
####`getCaptchaTaskStatus`(_tid_)

Get information about captcha task

**Parameters:**  **tid** – task id
**`Returns:`** string 
***
####`setCaptchaResult`(_tid_, _result_)

Set result for a captcha task

**`Parameters:`** 
* **tid** – task id
* **result** – captcha result
 
***
####`getEvents`(_uuid_)

Lists occured events, may be affected to changes in future.

**Parameters:**  **uuid** – 
**`Returns:`** list of Events 
***
####`getAccounts`(_refresh_)

Get information about all entered accounts.

**Parameters:**  **refresh** – reload account info
**`Returns:`** list of AccountInfo 
***
####`getAccountTypes`()

All available account types.

**Returns:**
  list 
***
####`updateAccount`(_plugin_, _account_, _password=None_, _options={}_)

Changes pw/options for specific account.
***
####`removeAccount`(_plugin_, _account_)

Remove account from pyload.

**`Parameters:`** 
* **plugin** – pluginname
* **account** – accountname
 
***
####`login`(_username_, _password_, _remoteip=None_)

Login into pyLoad, this **must** be called when using rpc before any methods can be used.

**`Parameters:`** 
* **username** –
* **password** –
* **remoteip** – Omit this argument, its only used internal
**Returns:**
 
bool indicating login was successful

 
***
####`checkAuth`(_username_, _password_, _remoteip=None_)

Check authentication and returns details

**`Parameters:`** 
* **username** –
* **password** –
* **remoteip** –
**Returns:**
 
dict with info, empty when login is incorrect

 
***
####`isAuthorized`(_func_, _userdata_)

checks if the user is authorized for specific method

**`Parameters:`** 
* **func** – function name
* **userdata** – dictionary of user data
**Returns:**
 
boolean

 
***
####`getUserData`(_username_, _password_)

similar to checkAuth but returns UserData thrift type
***
####`getAllUserData`()

returns all known user and info
***
####`getServices`()

A dict of available services, these can be defined by hook plugins.

**Returns:**
  dict with this style: {“plugin”: {“method”: “description”}} 
***
####`hasService`(_plugin_, _func_)

Checks wether a service is available.

**`Parameters:`** 
* **plugin** –
* **func** –
**Returns:**
 
bool

 
***
####`call`(_info_)

Calls a service (a method in hook plugin).

**Parameters:**  **info** – ServiceCall
**`Returns:`** result |
| Raises : | ServiceDoesNotExists, when its not available |
| Raises : | ServiceException, when a exception was raised 
***
####`getAllInfo`()

Returns all information stored by hook plugins. Values are always strings

**Returns:**
  {“plugin”: {“name”: value } } 
***
####`getInfoByPlugin`(_plugin_)

Returns information stored by a specific plugin.

**Parameters:**  **plugin** – pluginname
**`Returns:`** dict of attr names mapped to value {“name”: value} 
***
####`changePassword`(_user_, _oldpw_, _newpw_)

changes password for specific user