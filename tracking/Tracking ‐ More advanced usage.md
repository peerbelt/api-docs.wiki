
The page shows some of the more advanced Peerbelt tracking API usage with examples.

### To link the content on the screen to a particular bin (category) call

```JavaScript
$peerbelt.bins.set(
	<single bin as string>
);
$peerbelt.bins.set(
	[ <bin as string>,
	  <bin2 as string>,
	  <bin3 as string>,
	  ...
	],
	<optional path separator, if the items in the array represent path segments>
);
```

The bin support requires some discussion. First, bin definitions are non-searchable, i.e. the text passed as a bin label is not indexed and not available for search.

For instance, if there was a bin ```shoe store```, a query for either ```shoe``` or ```store``` will not fetch all the urls in the ```shoe store``` bin. Instead, a filter that limits the query scope to the ```shoe store``` bin needs to be applied at content recommendation time. With this filter, in the trivial case of an empty query, all the urls put into the ```shoe store``` bin will be returned. They will be ordered by popularity as per Peerbelt's behavior based ranking.

The bins restrict the recommendation scope. The user (or your application) is able to lookup content falling into a particular bin. The ranking of content in the lookup case is a combination of pure text stats lookup mixed with prioritization via behavioral content curation. 

Frequently, items are being classified in a hierarchical structure. For instance the set of shoe stores may be partitioned by geography and the stores may be bundled into stores root category. Let's assume geography takes priority and ```Century 21 Shoes store``` under ```http://locations.c21stores.com/en/downtown``` location has been categorized with the path:

```bash
lower manhattan \ stores \ shoes 
```

It is likely that the ```Century 21``` store content is needed in all of the

```bash
lower manhattan
lower manhattan \ stores
lower manhattan \ stores \ shoes
```

bins. Peerbelt tracking makes these three associations easy in the first 5 sec post library initialization by calling

```JavaScript
// notice the second param
$peerbelt.bins.set(
	[ "lower manhattan", 
	  "stores",
	  "shoes"
	],
	"\\" );
```

If you need more control and want ```Century 21``` content excluded from the ```lower manhattan``` bin, simply call

```JavaScript
// notice the missing second param
$peerbelt.bins.set(
	[ "lower manhattan\stores",
	  "lower manhattan\stores\shoes"
	]
);
```

or

```JavaScript
$peerbelt.bins.set(
	[ "lower manhattan\stores",
	  "shoes"
	],
	"\\"
);
```

During each page visit, you have the freedom of specifying different collection of bins for the url. On the server, the url gets associated with a union of all the bins your application has ever assigned to the particular url. Once classified in a certain way, the url stays classified this way until a ```bins.clear``` call is used to remove some of the classifications.

Since the bin labels are non-searchable, you may use category identifiers in form of universally unique identifiers (uuid), database number qidentifiers instead of a plain text. Peerbelt has no special bin identification preferences. All the bin labels are being hashed and used in hashed form on the server side. The important thing about the bins is passing the exact same identifier at recommendation as at indexing time.

Setting the bins must happen in the first 2 seconds after the Peerbelt tracking library initialization. This restriction will likely be lifted.

Consequent calls to bins.set in the context of a single url visit overwrite the previously set bin values for this particular visit. Whatever values made it to Peerbelt are being added to the set of all the bins passed in during prior page visits.

The bins you put your application content in live within your application scope. If you associated ```http://locations.c21stores.com/en/downtown``` with ```lower manhattan \ stores \ shoes```, no other application will be able to see the bin or use the scopes defined by the your bins.


### To remove url from a bin (category) call

```JavaScript
$peerbelt.bins.clear( 
	<single bin as string>
);
$peerbelt.bins.clear(
	[ <bin as string>, 
	  <bin2 as string>, 
	  <bin3 as string>, 
	  ... 
	], 
	<optional path separator, if the items in the array represent path segments>
);
```

### To enhance url context with searchable text call

```JavaScript
$peerbelt.tags.set( 
	<single tag as string>
);
$peerbelt.tags.set(
	[ <tag as string>,
	  <tag2 as string>,
	  <tag3 as string>,
	 ...
	]
);
```

All the applications defined in Peerbelt get these content enhancements. Because of this, we consider removing the tags API.


### To strip url context of manually introduced enhancements call

```JavaScript
$peerbelt.tags.clear(
	<single tag as string>
);
$peerbelt.tags.clear(
	[ <tag as string>, 
	  <tag2 as string>,
	  <tag3 as string>,
	  ...
	]
);
```

####[← Directives](Tracking-‐-Directives) ####

####[↻ Home](Home) ####
