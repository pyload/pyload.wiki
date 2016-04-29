### [What is a package?]()

A package is a collection of links (or a single link) to group files to be downloaded together e.g. for multi-file archive downloads. A package must be created in order to download files.

### [What are links?]()

Links are URLs that locate a file to be downloaded. Links can be added when creating a package or added to existing packages.

### [What is the collector tab?]()

The collector tab is where packages are gathered prior to being queued for download. From this tab, “push selected packages to queue” in order to start downloading them.

### [What is "Use Reconnect"?]()

This option will try to obtain new IP addresses to beat download limits. See [Reconnect](http://web.archive.org/web/20151015032527/http://pyload.org/reconnect).

### [How do I find out the meaning of an option?]()

See [Configuration](http://web.archive.org/web/20151015032527/http://pyload.org/configuration).

### [Are multiple connections supported?]()

Yes, of course.

### [Why do I have to manually type the security text for Hotfile?]()

See [is_recaptcha_supported](http://web.archive.org/web/20151015032527/http://pyload.org/faq#is_recaptcha_supported).

### [Is reCaptcha supported?]()

There is currently no captcha recognition for reCaptcha and it's very difficult to implement. But you can use one of the anti-captcha services which allow you to buy (and sometimes earn) credits to use for unassisted captcha solving. Currently supported are bypasscaptcha.com, deathbycaptcha.com, expertdecoders.com, imagetyperz.com (pay for credits), captchabrotherhood.com (earn credits by solving other captchas when you have time) and 9kw.eu (pay or earn).

### [What happens if you "pull out" a download in progress?]()

The download will continue but you will be able to make changes in the collector tab.

### [How do I run pyLoad in debug mode?]()

Enable the option in the settings or use the -d argument.

### [How do I make pyLoad detect OpenSSL on Windows?]()

Placing the libraries in the dist folder may help.