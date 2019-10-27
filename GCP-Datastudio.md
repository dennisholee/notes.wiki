

> To improve report performance, GDS cache data in two ways:
> 
> * Query cache: a query here means "data request". GDS remembers result of the previous query, and if the next query use the parameters (same dimensions, same metrics, same filters etc...) then the result will be displayed from cache.
> * Pre-fetch cache is the next layer where GDS look for data if the new query cannot be satisfied by query cache. GDS creates it by predicting what kind of data that a component (chart, filters...) in the report can request.

Src: [https://www.holistics.io/blog/google-data-studio-pricing-and-in-depth-reviews/](https://www.holistics.io/blog/google-data-studio-pricing-and-in-depth-reviews/)