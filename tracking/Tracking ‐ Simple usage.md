
To initialize the library, add this to the html page preferably before the body closing tag:

```HTML
<script src="http://plus-track.peerbelt.com/all/connect.js?app=<your application id>">
</script>
```

> Valid application id is needed. To obtain one, <https://saas.peerbelt.com/#apply-for-beta>. One application id can cover multiple sites, in case one is looking for cross site promotions within the media group scope.

```connect.js?app=<app id>``` is a static combo with script typically loaded from the browser's cache. If still concerned about performance, you may want to add ```defer``` or ```async``` attribute. The script needs to fetch a session cookie, which can be also be done asynchronously with the ```@pb_async``` directive help.

As mentioned, the tracking library is autonomous and capable of figuring browser type, environment, elements to extract the page title and short synopsis from. On dynamic and personalized pages, it may still use guidance what to include in or exclude from the textual context and stats. This is done with CSS markers or use of ```@pb_*``` directives.

The tracking does work with single page applications, automatically reinitializing the session cookie on context switch. The site developer has fine grained control over the process, though no custom code is typically needed.

####[Initialization handlers→](Tracking-‐-Initialization-handlers) ####

####[←Overview](Tracking-‐-Overview) ####

####[↩Home](Home) ####



