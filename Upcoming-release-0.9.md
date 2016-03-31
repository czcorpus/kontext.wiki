Upcoming release 0.9
====================

Internals
---------

### Server-side

* get rid of concordance cache mapping files and replace them by application wide key-value storage (*db* plug-in)
* make KonText+Celery run in *json* mode (instead of *pickle*)
* implement a cache for frequency distribution pages to prevent repeated calculation of a (potentially large) dataset
* implement an asynchronous alternative for creating a sub-corpus (Celery/multiprocessing-based)
* allow creating a sub-corpus with respect to aligned languages for parallel corpora


### Client-side

* allow plug-ins to bring some custom CSS with them and make Grunt to pack all the stuff together