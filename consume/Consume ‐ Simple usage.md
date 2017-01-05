
Single ```SCRIPT``` tag is all needed to render Peerbelt's recommendations on a given page:

```HTML
<script src="//plus-sense.peerbelt.com/api/recommend/?
	q=Courage%20The%20Cowardly%20Dog%20-%20S01ep11%2C%20The%20Duck%20Brothers&amp;
	s=6&amp;
	app=<app id>&amp;
	t=,.clips-holder&amp;
	f=title&amp;
	m=0&amp;
	d=vbox7.com">
</script>
```

This script invocation renders 6 recommendations (```(s)ize``` param) from ```vbox7.com``` domain (```(d)omain``` param) using the default rendering template (missing ```(c)ustom```) for the current page url. The recommendations are rendered at position 0 (```(m)odifier``` param) within an element defined by CSS selector ```.clips-holder``` (```(t)arget``` param).

The query to be executed is defined by the already collected by Peerbelt tracking current page meta. In case Peerbelt has no information available for the page, the recommendation lookup will be based on "Courage The Cowardly Dog - S01ep11, The Duck Brothers" (```(q)uery``` param).

The ```(q)uery``` param deserves some discussion. Peerbelt's backend should serve many requests in short period of time. On large sites we noticed CDN covering about 30% of the request daily. The remaining 70% request were unique, always served by Peerbelt's backend. As result we can only perform lightweight and quick NLP on anything passed as ```(q)uery```. While the quick NLP covers a log of ground, it is not identical to the NLP performed on meta collected with the tracking API. While behavioral ranking compensates for deficiencies in the quick NLP, the relative performance of these recommendations, compared to the performance of items extracted after comprehensive NLP does not improve. For best results, we strongly advice running Peerbelt tracking on each and every page recommendations are served. The ```(q)ery``` is just temporary fallback or patch for until Peerbelt indexing processes the page for the first time, i.e. temp patch for the first few page visits.

In case of ```json``` or ```html``` return type, you'd of course use ```XMLHttpRequest``` or ```JSONP```. The inconvenience, you'd also have to render the results and would not be able to benefit from the automatic performance statistics, unless special care was taken.

####[Recommendation params →](Consume-‐-Recommendation-params) ####

####[← Overview](Consume-‐-Overview) ####

####[↻ Home](Home) ####
