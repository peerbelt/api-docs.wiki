
Once initialized, the tracking library will collect and report user behavior statistics to Peerbelt every 10 seconds, unless explictily told otherwise.

To pause behavioral events collection call 
```JavaScript
$peerbelt.pause()
```

Pausing the behavioral events will likely reduce the overall content rank. The library handles considerable set of passive user behavior events, so it can auto-discover periods of active ```user <-> content``` interaction.

There is no need for the host page to manually identify periods of activity/inactivity. Instead, the pause method is available to aid special cases, like excluding interaction with dynamic HTML dialogs, full page popup ads, dynamic IFRAME, i.e. objects the host is aware of and is determined to handle gracefully.

To discard all the events and content stats collected so far call 
```JavaScript
$peerbelt.ignore()
```

To cancel the effect of ```pause``` or ```ignore```, losing only stats since the their invocation call
```JavaScript
$peerbelt.continue()
```

To resume behavioral events call
```JavaScript
$peerbelt.resume()
```

Calling resume with start collecting behavioral data and content stats. Think of ignore/resume as equivalent to a reset( document.location ) call.


####[Directives →](Tracking-‐-Directives) ####

####[← Adjusting content url](Tracking-‐-Adjusting-content-url) ####

####[↻ Home](Home) ####

