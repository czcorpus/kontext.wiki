Upcoming release 0.9
====================

Internals
---------

### Concordance calculation

* get rid of cache mapping files and replace them by application wide key-value storage (*db* plug-in)
* get rid of *jquery-periodic* plug-in and make some *WebSockets*-based solution (this will require also some server-side work)


### General server-side issues

* make KonText+Celery run in *json* mode (instead of *pickle*)
* decide what to do with the 'legacy' vs. 'new' action methods in terms of argument mappings


### General client-side issues

* rewrite query form (including all the related widgets ...) as a React component
* allow plug-ins to bring some custom CSS with them and make Grunt to pack all the stuff together