# [Plug-ins](Plug-in-API#kontext_extensions_modifications) / [conc_cache]

* type: **required**
* interface: **plugins.abstract.conc_cache.AbstractConcCache**
* client-side code: **-**
* purpose: concordance caching

The "conc_cache" plug-in provides functions needed by the *conclib* module when calculating and caching concordances. Currently it is not recommended to implement customized versions unless you know well what is going on during concordance calculation and caching.

The safest way here is to stick with the *default_conc_cache*.


<a name="conc_cache.refresh_map" href="#conc_cache.refresh_map">#</a> AbstractConcCache.<b>refresh_map()</b>

<a name="conc_cache.cache_file_path" href="#conc_cache.cache_file_path">#</a> AbstractConcCache.<b>cache_file_path(subchash, q)</b>

<a name="conc_cache.add_to_map" href="#conc_cache.add_to_map">#</a> AbstractConcCache.<b>add_to_map(subchash, query, size, pid_file=None)</b>

<a name="conc_cache.del_full_entry" href="#conc_cache.del_full_entry">#</a> AbstractConcCache.<b>del_full_entry(entry_key)</b>


<a name="conc_cache.get_mapping" href="#conc_cache.get_mapping">#</a> AbstractCacheMappingFactory.<b>get_mapping(corpus)</b>

(**plugins.abstract.conc_cache.AbstractCacheMappingFactory**)

Returns an instance of **AbstractConcCache**
