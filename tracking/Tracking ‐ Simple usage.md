
To initialize the library, add this to the html page preferably before the body closing tag:

```HTML
<script src="http://plus-track.peerbelt.com/all/connect.js?app=<your application id>">
</script>
```

> <sub>Valid application id is needed. To obtain one, <https://saas.peerbelt.com/#apply-for-beta>. Note, one application id can cover multiple sites, allowing for cross site promotions within a media group scope.</sub>

```connect.js?app=<app id>``` is a static combo with script typically loaded from the browser's cache. If still concerned about performance, you may want to add ```defer``` or ```async``` attribute.

> <sub>Further, you may decide to host the library on your own servers. In this case, provide the Peerbelt server location via the ```@pb_base``` directive.</sub>

The script needs to fetch a session cookie, which can be also be done asynchronously with the use of ```@pb_async``` directive.

As mentioned, the tracking library is autonomous and capable of figuring browser type, environment, elements to extract the page title and short synopsis from. On dynamic and personalized pages, it may still use guidance what to include in or exclude from the textual context and stats. This is done with CSS markers and / or use of ```@pb_*``` directives.

The tracking does work with single page applications, automatically reinitializing the session cookie on context switch. The site developer has fine grained control over the process, though no custom code is typically needed.

####[Initialization handlers →](Tracking-‐-Initialization-handlers) ####

####[← Overview](Tracking-‐-Overview) ####

####[↻ Home](Home) ####



