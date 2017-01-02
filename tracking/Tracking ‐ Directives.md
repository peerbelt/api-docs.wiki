
Directives define context parameters for the tracking library. They are optional, provided as library fine-tinning mechanism. At the same time the directives disable or replace the internal, built in tracking library discovery mechanisms. Something to keep in mind.

> <sub> The directives should ideally be specified prior to Peerbelt tracking library initialization. However, some of them, like the content CSS selectors are not needed until some 5 seconds post library init. If the directive values should be changed at later times, ensure the new values are in effect with</sub>
```JavaScript
$peerbelt.reset()
```


> <sub>While originally the directives could be specified both as META tags and window object variables, the META tag support had been deprecated. Today, to have the statistics collected printed in the browser console prior to sending them to Peerbelt, one writes: </sub>
```JavaScript
window[ "@pb_debug" ] = true;
```


### @pb_content_base

Allows overriding the current document url with clean, no tracking or other frequently changing and entropy increasing info, durable url.

It is imperative to keep the urls clean and in one-to-one relationship with the content being prioritized and recommended. The url is a primary key in Peerbelt, and "dirty" urls may result in content recommendations duplicates, or in difficult to rediscover content.

There are certain restrictions to the degree the original url can be overwritten. For instance, the domain name can never be overridden. Attempt to override it results in immediate, silent, and automatic behavior and meta data discard on the server side.



### @pb_async

Setting to true forces asynchronous statistics reporting and page session cookie initialization. 

In async mode, the tracking library reports the statistics utilizing asynchronous ```XMLHttpRequest```. In blocking mode, ```SCRIPT``` tag (JSONP) is being used. While asynchronous mode brings the chance of Peerbelt request response await on the client to zero, it may lead to incomplete behavioral stats being reported to Peerbelt lowering the overall content score.

Before setting async to true consider that the response times from the tracking API endpoint are below 1 ms for 99% of the calls. Still, if concerned about performance, you have the option of decoupling the HTTP API endpoint while keeping the site pages responsive, always.



### @pb_base

Whenever ```connect.js``` is hosted on your website and served from there, the directive tells the tracking script what the Peerbelt tracking API Web end-point location is. The correct value for the directive is the fully qualified ```connect.js``` location on Peerbelt as provided in the integration instructions.



### @pb_debug

Set to true to trace the statistics reported to Peerbelt in the browser console.



### @pb_uid

Set to a custom unique identifier (uid), if you want to trace particular page view session. Otherwise, Peerbelt will generate and use its own uid. The uid should not be unique outside of the particular browser scope.



### @pb_media

Tells Peerbelt the overall duration of the audio and / or video hosted on the page in seconds.

Normally, the tracking script will inspect the content looking for ```AUDIO``` and ```VIDEO``` tags and associated with their content duration. However, if the page uses non HTML5 player, providing duration of the main and significant media clip ensures correct and balanced behavioral score.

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

Tells Peerbelt what element contains the page title, a CSS selector.

If not provided, the tracking library attempts resolving the CSS selector as in the app domain configuration, if not provided assuming ```.pb_title```, falling back to ```TITLE```, then ```H1```, ```H2```, ```H3```, finally the first text paragraph trimming it to the first 256 characters.



### @pb_article

Tells Peerbelt what element contains the major page text, one or more CSS selectors.

Regardless of whether provided or not, the tracking library looks the page hash, if any, scoping the article extraction to the text immediately following the anchor (```A```) with matching name attribute. 

If not hash and corresponding anchor exist, the scope is limited to after the first occurrence of ```H1```, or ```H2```, or ```H3```.

Within the scope, the tracking library attempts resolving the article selector as per the directive, falling back to the CSS selector from the app domain configuration, resolving ```.pb_article``` if the no directive nor configuration has been specified.

The directive may specify more than one CSS selectors. The union of the selected nodes defines the HTML fragment the article text is extracted from.

The text found in the scope is trimmed to 1K up to 6K, if the app domain configuration allows for it.

> <sub>Different service levels allow for different in size articles.</sub>



### @pb_image

Tells Peerbelt what the most significant image on the page is, a CSS selector.

If not specified or not in the app domain configuration, ```.pb_image``` is attempted. From there, the discovery applies heuristics, involving ```IMG```, ```VIDEO``` still image, ```LINK```, ```META``` with open graph content, etc. Size and anisotropy filter typically provide great result, filtering out ad and irrelevant images, leaving the truly most significant image in.

> <sub> Depending on how recommendations are rendered, having good image may prove imperative. Though results observed to this date are great, the consume Peerbelt API allows for even more up to date images via REST client side calls, unrelated to the tracking API results.



### @pb_exclude

Tells Peerbelt to exclude certain elements from the HTML fragment text is extracted from, one or more CSS selectors.

Use these to exclude uninteresting from lookup perspective data, or something frequently changing like number page likes, view counters, etc. If nothing is specified and there is no CSS selector in the app domain configuration, the tracking library will exclude everything marked with ```.pb_exclude```.

The directive affects all the text, image, media extraction.



### @pb_bins

Tells Peerbelt tracking to put the content in particular category, i.e bin. Later, the content recommendation scope may be limited to the earlier defined bin.

String or Array of strings are the acceptable values.

[Separate article explains the directive](Tracking-‐-More-advanced-usage) use with samples.



### @pb_tags

Tells the tracking library to broaden the page context, associating it with certain tags. Later, the content recommendations may pick the content by the tags attached to it.

This is different than bins, considering the tags are kept in their original textual form and searchable as the rest of the url text.

String or Array of strings are the acceptable values.

[Separate article explains the directive](Tracking-‐-More-advanced-usage) use with samples.



####[More advanced usage →](Tracking-‐-More-advanced-usage) ####

####[← Behavior collection control](Tracking-‐-Behavior-collection-control) ####

####[↻ Home](Home) ####

