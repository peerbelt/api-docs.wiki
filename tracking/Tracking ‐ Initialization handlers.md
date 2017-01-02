
Though the tracking library is designed to work with no external help, it does play nice with the existing page scripts providing notifications and offering rich API.

To register a handler for the Peerbelt's library initialization event use either:

```JavaScript
document.addEventListener( "$peerbelt_init", function( e ) {
			with ( e.detail.target ) { // Peerbelt's API object
				// ... do some work ... 
			} } );
```

or

```JavaScript
$peerbelt.addEventListener( "init", function( e ) {
			with ( e.target ) { // Peerbelt's API object
				// ... do some work ... 
			} } );
```

assuming $peerbelt is not null, i.e. the code runs after ```connect.js``` in the second example.

You do not necessarily need to cache the Peerbelt library object, since it is always available post init via the ```$peerbelt``` variable. However, the initialization event may turn handy fine-tuning the page context, for instance providing a durable url in a one page web application.

####[Adjusting content url →](Tracking-‐-Adjusting-content-url) ####

####[← Simple usage](Tracking-‐-Simple-usage) ####

####[↻ Home](Home) ####


