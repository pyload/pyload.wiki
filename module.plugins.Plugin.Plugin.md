class `module.plugins.Plugin.` Plugin(_pyfile_)

Base plugin for hoster/crypter. Overwrite process / decrypt in your subclassed plugin.
`__init__`(_pyfile_)


The whole SourceCode can be found here: [(SourceCode)](https://github.com/pyload/pyload/wiki/module.plugins.Plugin-(SourceCode))

Methods

| Name | Description |
| ----- |----- |
| `__init__`(pyfile) |   |
| `checkDownload`(rules[, api_size, max_size, ...]) |  checks the content of the last downloaded file, re match is saved to lastCheck |
| `checkForSameFiles`([starting]) |  checks if same file was/is downloaded within same package |
| `checksum`([local_file]) |  return codes: |
| `clean`() |  clean everything and remove references |
| `correctCaptcha`() |   |
| `decryptCaptcha`(url[, get, post, cookies, ...]) |  Loads a captcha and decrypts it with ocr, plugin, user input |
| `delStorage`(key) |  Delete entry in db |
| `download`(url[, get, post, ref, cookies, ...]) |  Downloads the content at url to download folder |
| `fail`(reason) |  fail and give reason |
| `getChunkCount`() |   |
| `getConf`(option) |  see getConfig |
| `getConfig`(option) |  Returns config value for current plugin |
| `getPassword`() |  get the password the user provided in the package |
| `getStorage`([key, default]) |  Retrieves saved value or dict of all saved entries if key is None |
| `init`() |  initialize the plugin (in addition to __init__) |
| `invalidCaptcha`() |   |
| `load`(url[, get, post, ref, cookies, ...]) |  Load content at url and returns it |
| `logDebug`(*args) |   |
| `logError`(*args) |   |
| `logInfo`(*args) |   |
| `logWarning`(*args) |   |
| `offline`() |  fail and indicate file is offline |
| `preprocessing`(thread) |  handles important things to do before starting |
| `process`(pyfile) |  the ‘main’ method of every plugin, you **have to** overwrite it |
| `resetAccount`() |  dont use account and retry download |
| `retrieve`(*args, **kwargs) |  same as getStorage |
| `retry`([max_tries, wait_time, reason]) |  Retries and begin again from the beginning |
| `setConf`(option, value) |  see setConfig |
| `setConfig`(option, value) |  Set config value for current plugin |
| `setStorage`(key, value) |  Saves a value persistently to the database |
| `setWait`(seconds[, reconnect]) |  Set a specific wait time later used with wait |
| `setup`() |  setup for enviroment and other things, called before downloading (possibly more than one time) |
| `store`(key, value) |  same as setStorage |
| `tempOffline`() |  fail and indicates file ist temporary offline, the core may take consequences |
| `wait`() |  waits the time previously set

The whole SourceCode can be found here: [(SourceCode)](https://github.com/pyload/pyload/wiki/module.plugins.Plugin-(SourceCode))



***
####`waitUntil` = None

time() + wait in seconds


***
####`user` = None

username/login


***
####`account` = None

account handler instance, see `Account`


***
####`chunkLimit` = None

chunk limit


***
####`resumeDownload` = None

enables resume (will be ignored if server dont accept chunks)


***
####`multiDL` = None

enables simultaneous processing of multiple downloads


***
####`premium` = None

premium status


***
####`req` = None

Browser instance, see network.Browser


***
####`pyfile` = None

associated pyfile instance, see PyFile


***
####`lastDownload` = None

location where the last call to download was saved


***
####`lastCheck` = None

re match of the last call to checkDownload


***
####`js` = None

js engine, see JsEngine


***
####`init`()

initialize the plugin (in addition to __init__)


***
####`setup`()

setup for enviroment and other things, called before downloading (possibly more than one time)


***
####`preprocessing`(_thread_)

handles important things to do before starting


***
####`process`(_pyfile_)

the ‘main’ method of every plugin, you **have to** overwrite it


***
####`resetAccount`()

dont use account and retry download


***
####`checksum`(_local_file=None_)

return codes: 0 - checksum ok 1 - checksum wrong 5 - can’t get checksum 10 - not implemented 20 - unknown error


***
####`setWait`(_seconds_, _reconnect=False_)

Set a specific wait time later used with wait

Parameters: 

* **seconds** – wait time in seconds
* **reconnect** – True if a reconnect would avoid wait time


***
####`wait`()

waits the time previously set


***
####`fail`(_reason_)

fail and give reason


***
####`offline`()

fail and indicate file is offline


***
####`tempOffline`()

fail and indicates file ist temporary offline, the core may take consequences


***
####`retry`(_max_tries=3_, _wait_time=1_, _reason=''_)

Retries and begin again from the beginning

Parameters: 

* **max_tries** – number of maximum retries
* **wait_time** – time to wait in seconds
* **reason** – reason for retrying, will be passed to fail if max_tries reached


***
####`decryptCaptcha`(_url_, _get={}_, _post={}_, _cookies=False_, _forceUser=False_, _imgtype='jpg'_, _result_type='textual'_)

Loads a captcha and decrypts it with ocr, plugin, user input

Parameters: 

* **url** – url of captcha image
* **get** – get part for request
* **post** – post part for request
* **cookies** – True if cookies should be enabled
* **forceUser** – if True, ocr is not used
* **imgtype** – Type of the Image
* **result_type** – ‘textual’ if text is written on the captcha or ‘positional’ for captcha where the user have to click on a specific region on the captcha

Returns: 

result of decrypting



***
####`load`(_url_, _get={}_, _post={}_, _ref=True_, _cookies=True_, _just_header=False_, _decode=False_)

Load content at url and returns it

Parameters: 

* **url** –
* **get** –
* **post** –
* **ref** –
* **cookies** –
* **just_header** – if True only the header will be retrieved and returned as dict
* **decode** – Wether to decode the output according to http header, should be True in most cases

Returns: 

Loaded content



***
####`download`(_url_, _get={}_, _post={}_, _ref=True_, _cookies=True_, _disposition=False_)

Downloads the content at url to download folder

Parameters: 

* **url** –
* **get** –
* **post** –
* **ref** –
* **cookies** –
* **disposition** – if True and server provides content-disposition header the filename will be changed if needed

Returns: 

The location where the file was saved



***
####`checkDownload`(_rules_, _api_size=0_, _max_size=50000_, _delete=True_, _read_size=0_)

checks the content of the last downloaded file, re match is saved to lastCheck

Parameters: 

* **rules** – dict with names and rules to match (compiled regexp or strings)
* **api_size** – expected file size
* **max_size** – if the file is larger then it wont be checked
* **delete** – delete if matched
* **read_size** – amount of bytes to read from files larger then max_size

Returns: 

dictionary key of the first rule that matched



***
####`getPassword`()

get the password the user provided in the package


***
####`checkForSameFiles`(_starting=False_)

checks if same file was/is downloaded within same package

Parameters:  **starting** – indicates that the current download is going to start |
`Raises SkipDownload: `



***
####`clean`()

clean everything and remove references