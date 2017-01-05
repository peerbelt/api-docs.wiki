### app
###### {String}, required
The application making the call.
> Discrepancy between app id and caller domain (identified by referrer HTTP header on Peerbelt side) results in a failed call.


### demo
###### {Boolean}, optional, defaults to false
Allows for url remapping in case new version of the site changes the url templates.


### bins
###### {Array,String}, optional, defaults to empty
Tells Peerbelt to only return items from certain categories / bins.


### query <sub>or</sub> q 
###### {String}, optional though highly desirable
The full text lookup defining the pool of recommendation candidates the visitor behavior selects actual recommendation from.

> During relate request identified by the presence of url parameter, end point, or query parameter containing a HTTP URL, the query is only used as a backup and only in case no meta for the url exists in Peerbelt's index.


### bare <sub>or</sub> b
###### {Boolean}, optional, defaults to false

Controls whether full feature result page is displayed. Deprecated and may be removed soon.

> If true, i.e. non-empty string, only bare results are returned. The (content) type of the returned data is determined by Accept request header on target parameter. The behavior also depends on the entry point the parameter has been applied to.
    What to render, i.e. return to caller follows this cascade:
       	* target parameter
       	* entry point + Accept

### offset <sub>or</sub> o 
###### {Numer}, optional, defaults to 0

Allows for pagination, by skipping offset count of records. 

> Note, the presence of group parameter may bundle records together, scrolling down the resultset until the size condition is fully satisfied. This means more records than the ones returned have been likely fetched on the previous call in case of grouping. Assuming offset === sum( size of the prior pages ) is always wrong in the grouping case.

> Use the server provided next page url instead of calculating offsets

### size <sub>or</sub> s
###### {Numer}, optional, defaults to 20

Determines how many items to return back, i.e up to scroll size items beginning at offset are returned. 

> Note, in case of similar results grouping, single page may have been composed by more than size results.
> In the grouping case, always use the next scroll url as returned by the last call or simply fetch all the items needed.

### url <sub>or</sub> u
###### {String}, optional, defaults to empty

Instructs Peerbelt to perform related to this url items lookup, instead of full text search on the query parameter. 

> The url parameter is mainly for request routing. Calling the relate endpoint does not expect or need a url parameter. The ```referer``` request header is informative enough. Still, if you want to override the http ```referer``` header value, use the this url param.

> When calling the index endpoint, passing url param forces the request to be routed and processed by the relate endpoint instead.

### fields <sub>or</sub> f
###### {Array,String}, optional, defaults to all

The fields to return in the response. Some fields are implied. From performance perspective, it is good to keep ```(f)ields``` and rendering template needs aligned, so we avoid passing data, only to be discarded.

> Available fields are title, url, synopsis, image, aux, in case of a CMS feed item.

### pretty <sub>or</sub> p
###### {Boolean}, optional, defaults to false

Pretty JSON returned whenever true (non empty string). Has effect if the Accept type header is ```application/json``` or ```target``` says ```json```. Discarded otherwise.

### target <sub>or</sub> t
###### {Array[2],String}, optional

Contains two instructions: 
	0. what to render in terms of results type
	1. where to render results in case of a ```javascript``` output. 

Comma separated. The first element, optional but with no comma omitted, defines the output type:
	* ```js``` - for ```JavaScript``` automatically rendering results as per the rendering template
	* ```html``` - for Html output
	* ```json``` - for JSON results

The case of ```js/html``` output is controlled by the modifier and other custom parameters.

The second element contains a CSS selector telling Peerbelt where to render the results. Works in conjunction with the position modifier. The second element is ignored of not rendering ```js``` or ```html``` types.

### modifier <sub>or</sub> m,
###### {Number}, optional, defaults to replacing inner content

Selector telling Peerbelt where to render the results in case of a ```javascript``` output. It has the meaning of ```HTMLNodeList``` index where the Peerbelt results begin post rendering. This modifier allows for fine rendering control, especially in a originally complex HTML page structure with interleaving by type HTML elements.

### domain <sub>or</sub> d,
###### {String}, optional, defaults to empty, i.e. no filter

Determines whether to apply results filter by domain, in addition to the implied filter by application id. Used in case one application covers multiple domains and cross domain recommendations are not desired or follow some complex rules.

### custom <sub>or</sub> c,
###### {Object}, optional, defaults to empty

Allows invoking custom rendering templates. The templates are persisted as part of the application definition on the Peerbelt back end.

Further, client side parameters can be passed to the custom template.

The custom rendering template to use is determined by the content of an ```_``` (underscore) String type field. In case of missing ```_``` fields, the default custom rendering template is invoked. Not being able to find or use jade custom rendering template by the name specified is always an error. The client side rendering will likely fail or look awkward because of incompatible HTML/CSS layout, hence the error.

Everything, but the ```_``` contained in the object is treated as rendering template parameter. For instance, good food passes array of the last pages the user has added as favorites in order to render favored content links differently.

### group <sub>or</sub> g
###### {String or Boolean}, optional, defaults to false

Controls whether similar result items are grouped together, listing only unique recommendations.

Peerbelt relies heavily on url normalization for a tidy index. Url normalization not done right may allow for
duplicates in both index and results.

Yet another source of duplicates in a crowd-sourced systems is same or similar items being uploaded multiple times. We've got a filter to deal with near identical content, but in case duplicates appear nevertheless, ```(g)roup``` keep the recommendations tidy.

Whenever the group param value is "include" (or any ^substring), the similar items under the top item are returned to the caller.

### series-items <sub>or</sub> r
###### {Number}, optional, defaults to 2

Defines the number of items to return via series detection and lookup

Peerbelt has understanding of series and tries to deliver the next 2 items in the series by default.

Use this parameter to override the default behavior. When set to zero, no series lookup is performed.

Only used in a relate type lookups

### uh
###### {Array,Murmur3 Hashes}, optional, defaults to empty

Hides specified urls (by Murmur3 hash) from the resultset.

####[Recommendation param samples →](Consume-‐-Recommendation-param-samples) ####

####[← Simple usage](Consume-‐-Simple-usage) ####

####[↻ Home](Home) ####
