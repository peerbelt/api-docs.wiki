
Directives define context parameters for the tracking library. They are optional, provided as library fine-tinning mechanism. At the same time the directives disable or replace the internal, built in tracking library discovery mechanisms. Something to keep in mind.

> <sub>While originally, the directives could be specified both as META tags and window object variables, the META tag support had been deprecated. Now, one writes: </sub>
```JavaScript
window[ "@pb_debug" ] = true;
```
<sub>to have the statistics collected printed in the browser console, prior to sending them to Peerbelt</sub>



### @pb_content_base

Allows overriding the current document url with clean, no tracking or other frequently changing and entropy increasing info, durable url.

It is imperative to keep the urls clean and in one-to-one relationship with the content being prioritized and recommended. The url is a primary key in Peerbelt, and "dirty" urls may result in content recommendations duplicates, or in difficult to rediscover content.

There are certain restrictions to the degree the original url can be overwritten. For instance, the domain name can never be overridden. Attempt to override it results in immediate, silent, and automatic behavior and meta data discard on the server side.



### @pb_async

Setting to true forces asynchronous statistics reporting and page session cookie initialization. 

In async mode, the tracking library reports the statistics utilizing asynchronous XmlHTTPRequest. In blocking mode, SCRIPT tag (JSONP) is being used. While asynchronous mode brings the chance of Peerbelt request response await on the client to zero, it may lead to incomplete behavioral stats being reported to Peerbelt lowering the overall content score.

Before setting async to true consider that the response times from the tracking API endpoint are below 1 ms for 99% of the calls. Still, if concerned about performance, you have the option of decoupling the HTTP API endpoint while keeping the site pages responsive, always.



### @pb_base

Whenever ```connect.js``` is hosted on your website and served from there, the directive tells the tracking script what the Peerbelt tracking API Web end-point location is. The correct value for the directive is the fully qualified ```connect.js``` location on Peerbelt as provided in the integration instructions.



### @pb_debug

Set to true to trace the statistics reported to Peerbelt in the browser console.



### @pb_uid

Set to a custom unique identifier (uid), if you want to trace particular page view session. Otherwise, Peerbelt will generate and use its own uid. The uid should not be unique outside of the particular browser scope.



### @pb_media

Tells Peerbelt the overall duration of the audio and / or video hosted on the page in seconds.

Normally, the tracking script will inspect the content looking for AUDIO and VIDEO tags and associated with their content duration. However, if the page uses non HTML5 player, providing duration of the main and significant media clip ensures correct and balanced behavioral score.

This is how the media duration should be reported

```JavaScript
window[ "@pb_media" ] =  { 
	
	"video": {
		"duration": 314.5 },
	
	"audio": {
		"duration": 20 }

};
```


### @pb_title


pbsel = "@pb_article"
pbexcl = "@pb_exclude"
pbimage = "@pb_image"

pbbins = "@pb_bins"
pbtags = "@pb_tags"



####[← Behavior collection control](Tracking-‐-Behavior-collection-control) ####

####[↻ Home](Home) ####

