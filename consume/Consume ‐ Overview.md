
With the consume API, most suitable recommendations for content are obtained.

The suitability stems from content similarity determined by a collection of Natural Language Processing (NLP) techniques, overlayed with the observed collective viewer behavior on the pages. This means that even if NLP considers something a good recommendation candidate, the Human behavior may well override the cold hearted NLP algorithmic decision and expose something truly engaging instead. To the viewer it seems like the site is offering the exact content sought at the right time. This naturally increases the amount of time and page views, while also promoting loyalty.

Underneath the hood, the consume API interacts with a full text search engine with content ranks augmented with the passive user activities. The content indexed is also augmented with NLP results that amplify the most important content facts. For instance, entity references are being weighted and given priority. Other augmentation procedure deals with automatic content series detection and next series item being offered as top recommendation when in series context. While augmenting the content we put no rigid lookup boundaries. Everything is kept fluid, so the behavior being the most important content relevance predictor can do its work suggesting the best the site has to offer.

Depending on your preferences, the content recommendations are returned as ```JSON```, simple ```HTML``` fragment, or injected at the right spot on the page with zero lines written on your end. The latter option allows for complex rendering with the help of rendering template(s) on per domain basis. The templates are always pre-rendered on the Peerbelt servers, but allow for final adjustments on the client side, in the browser, in response to client invoked RESTful APIs. It may sound complicated, but the process is straight-forward. Typically, Peerbelt assists in preparing the rendering templates. This leaves a single ```SCRIPT``` tag line to be added on your web site on every page requiring content recommendations. This documentation section offers a comprehensive guide with real life samples. 

Peerbelt's consume API offers tracking mechanism, two in fact, so you can see the Peerbelt performance near real-time in the application console.

The consume API has been optimized for both response size and latency. On Peerbelt servers we measure consume response times in the 20-65ms range 97% of the time. It is a low enough latency to achieve seamless integration in the client browser, with unnoticeable to the site visitor delay even with transatlantic, to Europe latencies added.    

####[Simple usage →](Consume-‐-Simple-usage) ####

####[↻ Home](Home) ####
