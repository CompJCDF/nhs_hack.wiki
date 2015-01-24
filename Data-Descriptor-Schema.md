JSON file to specify the datasets we can visualise, and .

Scheme should specify, per file:

* presentational info (user-readable): name, duration, source attribution
* data file fpath (CSV)
* mapping:
* * geom type: point / region
* * geography reference: health board, constituency, hospital, etc.
* * geography fieldname
* mappable attributes:
* * attribute name (user-readable)
* * attribute fieldname
* * type and scale: ordinal / continuous / categoric / etc
* timeseries / static