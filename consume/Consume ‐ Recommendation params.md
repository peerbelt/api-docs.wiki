#### app
###### {String}

The application making the call.

Discrepancy between app id and caller domain (identified by referrer HTTP header on Peerbelt side), results in a failed call

    /**
    * demo - Allows for url remapping in case new version of the site changes the url templates.
    * {Boolean}
    */

    /**
    * bins - Tells Peerbelt to only return items from certain categories/bins.
    * {Array,String}
    */
    
    // remap fields as needed
    var d, v, k, mappings = { 

        /**
        * The user full text lookup, if any.
        * <p>
        *   During relate request identified by the presence of url parameter, end point, or query parameter 
        *   containing a HTTP URL, the query is only used as a backup and only in case no reference url exists 
        *   in the index.
        * </p>
        * {String}
        */
        "query": "q", 

        /**
        * Whether full feature result page is displayed.
        * <p>
        *   If true, i.e. non-empty string, only bare results are returned. The (content) type of the returned data
        *   is determined by Accept request header on target parameter. It also depends on the entry point hit.
        *   The preference flows this way:
        *       target parameter
        *       entry point + Accept
        * </p>
        * {Boolean}
        */
        "bare": "b", 

        /**
        * Allows for pagination, by skipping offset count of records. 
        * <p>
        *   Note, the existence of group parameter may bundle records together, scrolling down the resultset until
        *   the size condition is fully satisfied. This means more records have been effectively fetched on the 
        *   previous call. Assuming offset === sum( size of the prior pages ) is always wrong in the grouping case.
        *   Use the server provided next page url instead.
        * </p>
        * {Numer}
        */
        "offset": "o", 

        /**
        * Determines how many items to return back, i.e up to scroll size items beginning at offset are returned. 
        * <p>
        *   Note, in case of similar results grouping, single page may have been composed by more than size results.
        *   In the grouping case, always use the next scroll url as returned by the last call or 0.
        * </p>
        * {Numer}
        */
        "size": "s",

        /**
        * Instructs Peerbelt to perform related items lookup, instead of full text search on the query parameter. 
        * <p>
        *   The url parameter is mainly for request routing. Calling the relate endpoint does not expect or need
        *   a url parameter. The referer request header is informative enough. Still, if you want to override the http
        *   header value, you can do so.
        *   When calling the index endpoint, passing url param forces the request to be routed and processed by 
        *   the relate endpoint instead.
        * </p>
        * {String}
        */
        "url": "u", 

        /**
        * The fields to return in the response. 
        * <p>
        *   Available fields are title, url, synopsis, image, aux, in case of a CMS feed item.
        * </p>
        * {Array,String}
        */
        "fields": "f",

        /**
        * Pretty JSON returned whenever true ( non empty string ). 
        * {Boolean}
        */
        "pretty": "p",

        /**
        * Two instructions what to render and where to render results in case of a javascript output. 
        * <p>
        *   Comma separated. The first element, optional but with no comma omitted, defines the output type:
        *       js - for JavaScript
        *       html - for Html output
        *       json - for JSON results
        *   JS/HTML output is also controlled by the modifier and custom parameters.
        *
        *   The second element contains a CSS selector telling Peerbelt where to render the results. Works
        *   in conjunction with the position modifier.
        * </p>
        * {Array[2],String}
        */
        "target": "t",

        /**
        * CSS selector telling Peerbelt where to render the results in case of a javascript output. 
        * {Number}
        */
        "modifier": "m",

        /**
        * Determines whether to apply a domain filter, not just the implied filter by application id. 
        * {String}
        */
        "domain": "d",

        /**
        * Allows for invoking custom rendering templates persisted as part of the application definition.
        * Further, client side parameters can be passed to the custom template.
        * <p>
        *   The custom rendering template to use on the server is determined by the _ (underscore) String field. In case of
        *   a missing _ fields, the default custom rendering template is invoked. Not being able to find or use a jade custom
        *   rendering template is always an error, since the client side rendering will likely fail because of HTML/CSS layout.
        *
        *   Everything else contained in the object is treated as rendering template parameter. For instance, good food passes
        *   array of the last pages the user has added as favorites in order to render links differently.
        * </p>
        * {Object}
        */
        "custom": "c",

        /**
        * Controls whether similar result items are to be grouped together, listing only unique recommendations.
        * <p>
        *   Peerbelt relies heavily on url normalization for a tidy index. Url normalization not done right may allow for
        *   duplicates in both index and results.
        *
        *   Yet another source of duplicates in a crowd-sourced systems is same or similar items being uploaded multiple times.
        *   LSH filter at the entry point may deal with these duplicates, but we focus on keeping tidy the results first.
        *
        *   Whenever the group param value is "include" (or any ^substring), the similar items under the top item in the 
        *   current page are returned to the caller.
        *
        * </p>
        * {String}
        */
        "group": "g",

        /**
        * Defines the number of items retrieved via series lookup
        * <p>
        *   Peerbelt has understanding of series and tries to deliver the next 2 items in the series by default.
        *
        *   Use this parameter to override the default behavior. When set to zero, no series lookup is performed.
        *
        * <p>
        *   Only used in a relate lookup,
        * </p>
        *
        * </p>
        * {Number}
        */
        "series-items": "r",

####[← Simple usage](Consume-‐-Simple-usage) ####

####[↻ Home](Home) ####
