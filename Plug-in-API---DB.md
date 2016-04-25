# [Plug-ins](Plug-in-API#kontext_extensions_modifications) / [db]


* type: **required**
* interface: **plugins.abstract.general_storage.KeyValueStorage**
* client-side code: **-**
* purpose: a common key-value data storage service


The "db" plug-in is kind of specific because it is not used directly by KonText core - only other plug-ins use it. Generally speaking, **db** is expected to provide an interface to access a data storage engine (SQL/NoSQL/whatever). It actually means that in an extreme case when you implement all the plug-ins yourself there is no need to conform this interface. But to keep things organized, KonText's default plug-ins (as well as Czech National Corpus' custom modifications) use following interface.

The important thing to consider is the fact that there can be only one *db* plug-in at a time running within KonText. This means that once you implement one or more plug-ins using other data storage you will have to import the adapter by youself.

KonText injects a *db* instance to factory functions of the following plug-ins:

* [auth](#plugin_auth)
* [conc_cache](#plugin_conc_cache)
* [conc_persistence](#plugin_conc_persistence)
* [locking](#plugin_locking)
* [query_storage](#plugin_query_storage)
* [sessions](#plugin_sessions)
* [settings_storage](#plugin_settings_storage)
* [user_items](#plugin_user_items)

Default plug-ins rely on the following *db* plug-in interface which is heavily inspired by the [Redis API](http://redis.io/commands). Redis is actually the default backend used by KonText.  


<a name="db.list_get" href="#db.list_get">#</a> KeyValueStorage.<b>list_get(self, key, from_idx=0, to_idx=-1)</b>

<a name="db.list_push" href="#db.list_push">#</a> KeyValueStorage.<b>list_push(self, key, value)</b>

<a name="db.list_len" href="#db.list_len">#</a> KeyValueStorage.<b>list_len(self, key)</b>

<a name="db.list_trim" href="#db.list_trim">#</a> KeyValueStorage.<b>list_trim(self, key, keep_left, keep_right)</b>

<a name="db.hash_get" href="#db.hash_get">#</a> KeyValueStorage.<b>hash_get(key, field)</b>

<a name="db.hash_set" href="#db.hash_set">#</a> KeyValueStorage.<b>hash_set(key, field, value)</b>

<a name="db.hash_del" href="#db.hash_del">#</a> KeyValueStorage.<b>hash_del(key, *fields)</b>

<a name="db.hash_get_all" href="#db.hash_get_all">#</a> KeyValueStorage.<b>hash_get_all(key)</b>

<a name="db.get" href="#db.get">#</a> KeyValueStorage.<b>get(key, default=None)</b>

<a name="db.set" href="#db.set">#</a> KeyValueStorage.<b>set(key, data)</b>

<a name="db.remove" href="#db.remove">#</a> KeyValueStorage.<b>remove(key)</b>

<a name="db.exists" href="#db.exists">#</a> KeyValueStorage.<b>exists(key)</b>

<a name="db.set_ttl" href="#db.set_ttl">#</a> KeyValueStorage.<b>set_ttl(key, ttl)</b> (optional)

