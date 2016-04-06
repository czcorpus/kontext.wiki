Plug-ins specification
======================

* [Plug-in API](#plugin_api)
    * [cookies](#plugin_api_cookies)
    * [session](#plugin_api_session)
    * [refresh_session_id](#plugin_api_refresh_session_id)
    * [user_lang](#plugin_api_user_lang)
    * [user_id](#plugin_api_user_id)
    * [user_is_anonymous](#plugin_api_user_is_anonymous)
    * [current_corpus](#plugin_api_current_corpus)
    * [text_types](#plugin_api_text_types)
* Plug-in objects interfaces
    * [application_bar](Plug-in-API---Application-Bar)
    * [auth](#plugin_auth)
    * [conc_cache](#plugin_conc_cache)
    * [conc_persistence](#plugin_conc_persistence) 
    * [corparch](#plugin_corparch)
      * [hierarchical_archive](#plugin_hierarchical_archive)
    * [db](Plug-in-API---DB)
    * [export](#plugin_export)
    * [footer_bar](Plug-in-API---Footer-Bar)
    * [getlang](#plugin_getlang)
    * [live_attributes](#plugin_live_attributes)
    * [locking](#plugin_locking)
    * [menu_items](#plugin_menu_items)
    * [query_storage](#plugin_query_storage)
    * [sessions](#plugin_sessions)
    * [settings_storage](#plugin_settings_storage)
    * [subc_restore](#plugin_subc_restore)
    * [taghelper](#plugin_taghelper)
    * [user_items](#plugin_user_items)


<a name="plugin_api"></a>
Plug-in API
-----------

![Plug-in vs. controller](https://github.com/czcorpus/kontext/wiki/images/plugin-struct.png)

By the term "Plug-in API" we understand a proxy object providing access to KonText's controller and
related objects. This should prevent too tight coupling between plug-ins and controller.

Please note that the **PluginApi object lifetime is delimited by a single request**. It means that there can be no permanent 1:1 relationship between plug-in object and *PluginApi* object. *PluginApi* objects are typically injected via plug-in's exposed methods used by the controller.

<a name="plugin_api_cookies">#</a> PluginApi.<b>cookies</b> (property)

Refers to the controller's KonTextCookie instance.

<a name="plugin_api_session">#</a> PluginApi.<b>session</b> (property)

Refers to the "session" object (see [Werkzeug sessions](http://werkzeug.pocoo.org/docs/0.10/contrib/sessions/)).

<a name="plugin_api_refresh_session_id">#</a> PluginApi.<b>refresh_session_id()</b>

Registers a request to change session_id. This is typically done once a user changes status (logged-in/logged-out) 
etc. The actual change is done after an action is processed.

<a name="plugin_api_user_lang">#</a> PluginApi.<b>user_lang</b> (property)

Contains current user's language (languge + region form - e.g. en_US, cs_CZ)

<a name="plugin_api_user_id">#</a>PluginApi.<b>user_id</b> (property)

Contains a database ID of the current user

<a name="plugin_api_user_is_anonymous">#</a>PluginApi.<b>user_is_anonymous</b> (property)

A *bool* attribute telling whether the current user is anonymous or not.

<a name="plugin_api_current_corpus">#</a>PluginApi.<b>current_corpus</b> (property)

Contains the current corpus (= *manatee.Corpus*) instance

<a name="plugin_api_text_types">#</a>PluginApi.<b>text_types</b> (property)

Contains all the text types (= structural attributes and their respective values) for
the current corpus.


<a name="plugin_objects_interfaces"></a>
Plug-in objects interfaces
--------------------------


<a name="plugin_sessions"></a>
### [sessions]


* type: **required**
* interfaces: 
  * **werkzeug.contrib.sessions.Session**
  * **plugins.abstract.sessions.AbstractSessions**
* client-side code: **-**
* purpose: HTTP session management

The *sessions* plug-in is expected to handle web sessions where users are identified by a cookie. It is defined to be compatible with [Werkzeug's sessions](http://werkzeug.pocoo.org/docs/0.10/contrib/sessions/). It means you can take *Werkzeug's* *werkzeug.contrib.sessions.FilesystemSessionStore* (see [documentation](http://werkzeug.pocoo.org/docs/0.10/contrib/sessions/)) and it will work with KonText.

<a name="sessions.generate_key" href="#sessions.generate_key">#</a> Session.<b>generate_key(salt=None)</b>

Generates a new session key.

<a name="sessions.delete" href="#sessions.delete">#</a> Session.<b>delete(session_id)</b>

Deletes session identified by *session_id*.

<a name="sessions.get" href="#sessions.get">#</a> Session.get(sid)<b></b>
    
Loads an existing session from a storage.
Returns *werkzeug.contrib.Session*.
    
<a name="sessions.is_valid_key" href="#sessions.is_valid_key">#</a> Session.<b>is_valid_key(key)</b>
    
Returns True if the key is valid else False

<a name="sessions.new" href="#sessions.new">#</a> Session.<b>new()</b>

Creates a new session. Returns *werkzeug.contrib.Session*
    
<a name="sessions.save" href="#sessions.save">#</a> Session.<b>save(session)</b>
    
**arguments**:
 
 * session -- *werkzeug.contrib.Session*

<a name="sessions.save_if_modified" href="#sessions.save_if_modified">#</a> Session.<b>save_if_modified(session)</b>

**arguments:**

  * session -- *werkzeug.contrib.Session*


<a name="plugin_settings_storage"></a>
### [settings_storage]


* type: **required**
* interface: **plugins.abstract.settings_storage.AbstractSettingsStorage**
* client-side code: **-**
* purpose: user settings persistence

This plug-in allows users to store their application settings (e.g. concordance view options).

<a name="settings_storage.save" href="#settings_storage.save">#</a> AbstractSettingsStorage.<b>save(user_id, data)</b>

Saves user settings.

**arguments:**

* user_id -- database user id
* data -- a JSON-serializable *dict*

<a name="settings_storage.load" href="#settings_storage.load">#</a> AbstractSettingsStorage.<b>load(user_id, current_settings=None)</b>

Loads user data from storage.
    

<a name="plugin_locking"></a>
### [locking]


* type: **required**
* interface: **plugins.abstract.locking.AbstractLock**
* client-side code: **-**
* purpose: a global resource locking mechanism

This plug-in is used to access resources exclusively - currently only as a service for [conc_cache](#plugin_conc_cache). Please note that the implementation of a correct locking mechanism can be quite tricky. If you are not sure about locking issues and plan to use KonText in a high load environment we recommend you to stick with the *redis_locking* implementation.

<a name="locking.enter" href="#locking.enter">#</a> AbstractLock.<b>\_\_enter\_\_()</b>

Enters a critical section.

<a name="locking.exit" href="#locking.exit">#</a> AbstractLock.<b>\_\_exit\_\_(exc_type, exc_val, exc_tb)</b>

Exits a critical section.

<a name="plugin_conc_cache"></a>
### [conc_cache]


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

<a name="plugin_export"></a>
### [export]


* type: **required**
* interface: **plugins.abstract.export.AbstractExport**
* client-side code: **-**
* purpose: export of a concordance to a file

This is kind of a special plug-in in terms of its structure and configuration. The plug-in module itself is just a loader which loads and imports modules providing export to concrete formats (see *default_csv.py*, *default_xlsx.py* and *default_xml.py*).

The configuration also differs from other plug-ins. There is no *module* element (because the *module* is in fact
the mentioned loader located in the *exports* package) and custom export modules are specified within tags named
by exported formats:

```xml
<export>
  <csv>default_csv</csv>
  <xml>default_xml</xml>
  <xlsx>default_xlsx</xlsx>
  <ods>my_custom_oo_export</ods>
</export>
```

Currently we recommend to use default configuration and modules. But in case you want to implement a custom format please note that KonText currently does not offer automatic menu and respective page forms update based on the *export* element. In other words, current export formats are hardcoded in main menu and page forms.

<a name="export.set_corpnames" href="#export.set_corpnames">#</a> AbstractExport.<b>set_corpnames(corpnames)</b>

<a name="export.content_type" href="#export.content_type">#</a> AbstractExport.<b>content_type()</b>

<a name="export.raw_content" href="#export.raw_content">#</a> AbstractExport.<b>raw_content()</b>

<a name="export.writerow" href="#export.writerow">#</a> AbstractExport.<b>writerow(line_num, *lang_rows)</b> 

<a name="export.set_col_types" href="#export.set_col_types">#</a> AbstractExport.<b>set_col_types(*types)</b>

<a name="export.writeheading" href="#export.writeheading">#</a> AbstractExport.<b>writeheading(data)</b>

<a name="plugin_corparch"></a>
### [corparch]


interface: **plugins.abstract.corpora.AbstractSearchableCorporaArchive**
type: **required**
client-side: **yes**

The *corparch* plug-in provides a way how to search and select corpora.

:warning: Please note that currently there are some hidden dependencies between this plug-in and other plug-ins (taghelper, live_attributes). We are working to resolve this.

<a name="corparch.get_corpus_info" href="#corparch.get_corpus_info">#</a> AbstractSearchableCorporaArchive.<b>get_corpus_info(corp_id, language=None)</b>

**Returns:**

  * *plugins.abstract.corpora.CorpusInfo*

<a name="corparch.get_list" href="#corparch.get_list">#</a> AbstractSearchableCorporaArchive.<b>get_list(user_allowed_corpora)</b>


<a name="corparch.search" href="#corparch.search">#</a> AbstractSearchableCorporaArchive.<b>search(plugin_api, user_id, query, offset=0, limit=None, filter_dict=None)</b>

Returns a subset of corplist matching provided query.

**arguments:**

* plugin_api -- a controller.PluginApi instance
* user_id -- a database ID of the user who triggered the search
* query -- any search query the concrete plug-in implementation can understand
                 (KonText itself just passes it around).
* offset -- return a list starting from this index (zero-based; default is 0)
* limit -- a maximum number of items to return (default is None; interpretation of None
                 is up to the plug-in, i.e. it can be "no limit" or "default limit" etc.)
*filter_dict -- a dict or werkzeug.datastructures.MultiDict containing additional
                       arguments of the search request; KonText just passes Request.args here

**returns:**

  * a JSON-serializable dictionary a concrete plug-in implementation understands


<a name="corparch.initial_search_params" href="#corparch.initial_search_params">#</a> AbstractSearchableCorporaArchive.<b>initial_search_params(user_id, lang)</b>



<a name="plugin_hierarchical_archive"></a>
### hierarchical_archive (a corparch variant)


:warning: Latest KonText version (0.7.x - currently in development) does not support this variant yet (we are working on it). 

This plug-in reads a hierarchical list of corpora from an XML file (it can be part of *config.xml* but not necessarily). A corpus is described and placed in a hierarchy in the following way:

```xml
<corplist title="">
  <corplist title="Synchronic Corpora">
     <corplist title="SYN corpora">
       <corpus id="SYN2010" web="http://www.korpus.cz/syn.php" sentence_struct="s" tagset="czech_tagset" />
       ... etc...
     </corplist>
     <corplist title="Diachronic Corpora">
        <corpus id="DIA" />
     </corplist>
  </corplist>
</corplist>
```

Attributes for the **corplist** element:


| attr. name   | description         |
|--------------|---------------------|
| title        | name of the group   |

Attributes for the **corpus** element:


| attr. name      | description                                                        |
|-----------------|--------------------------------------------------------------------|
| ident           | name of the corpus (as used within registry files)                 |
| sentence_struct | structure delimiting sentences                                     |
| tagset          | (optional) tagset used by this corpus                              |
| web             | (optional) external link containing information about the corpus   |

Please note that you do not have to put the *corplist* subtree into the *config.xml* file. *corparch* can be configured to load any XML file and search for the tree node anywhere you want.


<a name="plugin_getlang"></a>
### [getlang]


interface: **plugins.abstract.getlang.AbstractGetLang**
type: **optional**
client-side: **-**



This optional plug-in allows you to obtain language settings set by some other application (i.e. you want to have a shared toolbar with centralized authentication and user interface settings).

<a name="getlang.fetch_current_language" href="#getlang.fetch_current_language">#</a> AbstractGetLang.<b>fetch_current_language(source)</b>

**arguments:**

* source -- a *Cookie.BaseCookie* compatible object


<a name="getlang.get_fallback_language" href="#getlang.get_fallback_language">#</a> AbstractGetLang.<b>get_fallback_language()</b>

Optionally, a method to get a fallback language can be implemented. It is used in case your "other application" (or central authority via *application_bar*) sets some language your version of KonText does not support.


<a name="plugin_live_attributes"></a>
### [live_attributes]


interface: **plugins.abstract.live_attributes.AbstractLiveAttributes**
type: **optional**
client-side code: **yes**

:exclamation: currently in development :exclamation:

This is an optional plug-in allowing to obtain all the attribute values according to some attribute subset selection.

Let's say you have the following structural element defined in your corpus::

```xml
<doc translated="[true|false]" author="[name of the author]" type="[poetry|fiction]">
```

Let's also assume you have no translated fiction works in your corpus and you pass a query:

```json
{"doc.type": "fiction"}
```

The plug-in should return valid values of all other attributes as found in structural elements
where *doc.type == 'fiction'* (your passed values should be included too). Your answer may look like the
following example:

```json
{
    "doc.type": ["fiction"],
    "doc.translated": ["false"],
    "doc.author": ["Isaac Asimov", ..., "Émile Zola"]
}
```

This allows user to select desired attributes when creating a query or a subcorpus in a more convenient way.

<a name="plugin_conc_persistence"></a>
### [conc_persistence]


interface: **plugins.abstract.conc_persistence.AbstractConcPersistence**
type: **required**

Original Bonito 2 and older KonText versions keep all the parameters specifying a concordance (i.e. original
query, filters, samples etc.) in URL of a page. Although it is in general a good idea (links can be copied and accessed
by anyone, HTTP method types are not misused), the problem arises with the limited length of URL (starting circa from
2KB one cannot be sure that the application will work properly).

The *conc_persistence* plugin allows storing these parameters into a database and return a placeholder code which is
then passed via URL.


<a name="conc_persistence.is_valid_id" href="#conc_persistence.is_valid_id">#</a> AbstractConcPersistence.<b>is_valid_id(data_id)</b>

Returns True if data_id is a valid data identifier else False is returned

**arguments:**

* data_id -- identifier to be tested

<a name="conc_persistence.open" href="#conc_persistence.open">#</a> <b>AbstractConcPersistence.open(data_id)</b>

Loads operation data according to the passed data_id argument. The data are assumed to be public (as are URL parameters of a query).

**arguments:**

* data_id -- an unique ID of operation data

**returns:**

* a dictionary containing operation data or None if nothing is found

<a name="conc_persistence.store" href="#conc_persistence.store">#</a> AbstractConcPersistence.<b>store(user_id, curr_data, prev_data=None)</b>

Stores current operation (defined in curr_data) into the database. If also prev_date argument is provided then a comparison is performed and based on the result, new record is created and new ID is returned on nothing is done and current ID is returned.

**arguments:**

* user_id -- database ID of the current user
* curr_data -- a dictionary containing operation data to be stored; currently at least 'q' entry must be present
* prev_data -- optional dictionary with previous operation data; again, 'q' entry must be there

**returns:**

* new operation ID if a new record is created or current ID if no new operation is defined


<a name="plugin_subc_restore"></a>
### [subc_restore]


interface: **plugins.abstract.subc_restore.AbstractSubcRestore**
type: **optional**

This plug-in is hooked up to subcorpus creation and deletion actions and archives all the necessary arguments to
provide additional information in the subcorpus list page or to regenerate subcorpora outside current installation (which
is CNC's specific need).


<a name="subc_restore.store_query" href="#subc_restore.store_query">#</a> AbstractSubcRestore.<b>store_query(user_id, corpname, subcname, structname, condition)</b>

Stores user's subcorpus query. Please note that the method should also:

1. store a current UNIX timestamp
2. generate and store unique (on its own, i.e. even without user_id) string ID for the record

**arguments:**

* user_id -- int, ID of a user
* corpname -- a name of a corpus
* subcname -- a name of a subcorpus
* structname -- name of a structure used to define a subcorpus
* condition -- a CQL-compatible conjunctive normal form describing required attribute values e.g.: *srclang="en" & (txtype="FAC" | txtype="IMA") & txtype_group="fiction"*


<a name="subc_restore.delete_query" href="#subc_restore.delete_query">#</a> AbstractSubcRestore.<b>delete_query(user_id, corpname, subcname)</b>

Removes a query from archive

**arguments:**

* user_id -- int, ID of a user
* corpname -- a name of a corpus
* subcname -- a name of a subcorpus



<a name="subc_restore.list_queries" href="#subc_restore.list_queries">#</a> AbstractSubcRestore.<b>list_queries(user_id, from_idx, to_idx)</b>

Lists all user subcorpus-creation queries from index from_idx to index to_idx (including both ends). The method is not expected to support negative indices (like Python does).

**arguments:**

* user_id -- int, ID of a user
* from_idx -- values from 0 to num_of_user_queries - 1
* to_idx -- values from 0 to num_of_user_queries - 1

**returns:** 

a list/tuple of dicts with following structure:

```python
{
  'id': str,
  'user_id': int,
  'corpname': str,
  'subcname': str,
  'struct_name': str,
  'condition': str,
  'timestamp': int
}
```

If nothing is found then an empty list/tuple is returned.


<a name="subc_restore.get_query" href="#subc_restore.get_query">#</a> AbstractSubcRestore.<b>get_query(query_id)</b>

Returns a query with ID == query_id

**returns:**

a dict with the following structure:

```python
{
    'id': str,
    'user_id': int,
    'corpname': str,
    'subcname': str,
    'struct_name': str,
    'condition': str,
    'timestamp': int
}
```

If nothing is found then None is returned.



<a name="plugin_user_items"></a>
### [user_items]


:warning: the API is fresh and is likely to change

interface: **plugins.abstract.user_items.AbstractUserItems**
type: **required**

This plug-in allows users to "bookmark" items (e.g. current corpus+subcorpus, aligned corpora etc.).

In general this can be omitted as some *corparch* plug-in implementations may provide sufficient functionality to select any corpus/subcorpus. The current implementation is not finished yet.


<a name="user_items.from_dict" href="#user_items.from_dict">#</a> AbstractUserItems.<b>from_dict(data)</b>

According to provided data it returns a proper implementation of **plugins.abstract.user_items.GeneralItem**.

**arguments:**

* data -- a dict

<a name="user_items.to_json" href="#user_items.to_json">#</a> AbstractUserItems.<b>to_json(obj)</b>

Exports a GeneralItem instance or a list of GeneralItem instances (both variants must be supported) to JSON

<a name="user_items.get_user_items" href="#user_items.get_user_items">#</a> AbstractUserItems.<b>get_user_items(user_id)</b>

Returns a list of user items (GeneralItem implementations)

**arguments:**

* user_id -- a database ID of a user

**returns:**

* a list or a compatible structure containing GeneralItem objects


<a name="user_items.add_user_item" href="#user_items.add_user_item">#</a> AbstractUserItems.<b>add_user_item(user_id, item)</b>

Adds (persistently) an item to user's list.

**arguments:**

* user_id -- a database ID of a user
* item -- an instance of GeneralItem implementation

<a name="user_items.delete_user_item" href="#user_items.delete_user_item">#</a> AbstractUserItems.<b>delete_user_item(user_id, item_id)</b>

Removes (in a persistent way) an item from user's list.

**arguments:**

* user_id -- a databse ID of a user
* item_id -- an ID of GeneralItem instance

<a name="user_items.infer_item_key" href="#user_items.infer_item_key">#</a> AbstractUserItems.<b>infer_item_key(corpname, usesubcorp, aligned_corpora)</b>

Infers a user_item key (~ id) from provided parameters (e.g. if usesubcorp is empty and so is aligned_corpora we know
for sure that the unknown item is 'corpus' and the respective key will consist only from corpname.

This is used to extract information about currently used (sub)corpus/aligned corpus.

**arguments:**

* corpname -- a canonical corpus name
* usesubcorp -- a subcorpus name
* aligned_corpora -- a list of canonical corpora names

**returns:**

* a string identifier of guessed object type


<a name="plugin_taghelper"><a/>
### [taghelper]


The *taghelper* plug-in provides a data-driven, interactive way how to create a PoS tag query. Please note that this works only with tag formats with fixed positions for defined categories (e.g.: part of speech = character 0, gender = character 1, case = character 2,...).

:warning:

This plug-in is not currently stable in terms of its API. The current implementation is customized to fit needs of Czech National Corpus.


<a name="plugin_menu_items"></a>
### [menu_items]


interface: **plugins.abstract.menu_items.AbstractMenuItems**
type: **required**

<a name="menu_items.get_items" href="#menu_items.get_items">#</a> AbstractMenuItems.<b>get_items(menu_section, lang)</b>
 

Returns custom menu items which will be appended to the existing ones. The method should never raise an exception when asked for non-existing undefined sections.

**arguments:**

* menu_section -- an identifier of a section (see main_menu module in lib)
* lang -- a language+country (e.g. 'en_US') or language (eng. 'cs') code

**returns:**

* a list/tuple of  *plugin.abstract.menu_items.MenuItem*  instances