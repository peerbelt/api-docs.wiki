
The page url is the primary key in Perebelt. Within the tracking library context, it is extremely important to provide durable urls with no tracking or other insignificant, breaking the one to one content url relationship, information in the url.

Peerbelt allows for url sanitation or transformation at two places:

* In the application configuration, per domain, one can register RegEx based url normalizer
* On the client side via the tracking API, one can adjust the url directly with code

To adjust the content url that registers with Peerbelt 

prior to library initialization set:
```JavaScript
window["@pb_content_base"] = <new content url here>
```

after library initialization call:
```JavaScript
$peerbelt.reset( <new content url> )
```

> <sub>Though the library does gracefully handle haschange event, the replaceState, pushState, popstate support is relatively new. We do need your help reporting and resolving outstanding problems, if any encountered.</sub>


####[Behavior collection control →](Tracking-‐-Behavior-collection-control) ####

####[← Initialization handlers](./Tracking-‐-Initialization-handlers) ####

####[↻ Home](Home) ####


