# [Plug-ins](Plug-in-API#kontext_extensions_modifications) / [locking]

* type: **required**
* interface: **plugins.abstract.locking.AbstractLock**
* client-side code: **-**
* purpose: a global resource locking mechanism

This plug-in is used to access resources exclusively - currently only as a service for [conc_cache](#plugin_conc_cache). Please note that the implementation of a correct locking mechanism can be quite tricky. If you are not sure about locking issues and plan to use KonText in a high load environment we recommend you to stick with the *redis_locking* implementation.

:exclamation: Please note that the only plug-in using *locking* is *default_conc_cache*. Starting from the version *0.9*, KonText offers an alternative caching solution *redis_conc_cache* which does NOT need *locking* plug-in. In such cache you can make the plug-in configuration empty:

```xml
<plugins>
  ...
  <conc_cache>
    <module>redis_conc_cache</module>
    <cache_dir extension-by="default">/var/local/corpora/cache</cache_dir>
  </conc_cache>
  <locking /> <!-- with redis_conc_cache there is no need for active locking plug-in -->
...
</plugins>
```

<a name="locking.enter" href="#locking.enter">#</a> AbstractLock.<b>\_\_enter\_\_()</b>

Enters a critical section.

<a name="locking.exit" href="#locking.exit">#</a> AbstractLock.<b>\_\_exit\_\_(exc_type, exc_val, exc_tb)</b>

Exits a critical section.