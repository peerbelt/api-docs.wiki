
To rank and later recommend content, Peerbelt needs two pieces of information on each and every site page:
* general visitor's experience info on each visit
* textual, metadata context and content statistics

We've built autonomous JavaScript library to collects these. The library is designed to have negligible impact on the user experience and site performance.

Implicit, anonymous<sup><a href="#1">1</a></sup>, non-identifying usage statistics are gathered and preaggregated. While behavioral statistics collection is in progress, the code collects general information about the content on the screeen. This allows us to crawl the site at the same time as visitors are consuming content. Preaggregated behavioral stats are sent to Peerbelt on 10 second intervals.

The metadata gathered contains textual info like title, short page synopsis, text and video statistics, images and fragmentation. This information is later used to pool similar content together, with recommendations emerging from the pool only after behavioral scores are applied. The metadata described is embedded and sent to Peerbelt as part of the first stats packet on each page visit.

The tracking library is designed as autonomous and is built with no dependencies. It extracts enough contextual information from the content page for the recommendation solution to work. The loading and "computationally heavy" operations like synopsis and text stats gathering are either asynchronous or happen few seconds after load/initialization. This way the effect on user experience and site is negligible.

The library handles variety of behavioral events. It is designed to work on desktop and mobile devices. For instance, to make a call on whether the user interacts with the content, on a mobile device the library utilizes low pass filter and accelerometer events, while on the desktop pointer events are used. The library does integrate with Facebook and Twitter APIs (if present on the page) allowing for zero code, out of box interception of content sharing/content liking events.

- - - - 
> <sub>1<a name="1"></a>. While Peerbelt is not interested in associating the behavior on a page to a particular browser or device, the site owners may ask for personalization feature. In this case, browser identifying session or persistent cookies may be issued.</sub>

####[Simple usage →](Tracking-‐-Simple-usage) ####

####[↻ Home](Home) ####
