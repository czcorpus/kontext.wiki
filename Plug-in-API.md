Plug-ins specification
======================

* [Plug-in API](#plugin_api)
    * [set_shared()](#plugin_api_set_shared)
    * [get_shared()](#plugin_api_get_shared)
    * [redirect()](#plugin_api_redirect)
    * [cookies](#plugin_api_cookies)
    * [session](#plugin_api_session)
    * [refresh_session_id()](#plugin_api_refresh_session_id)
    * [user_lang](#plugin_api_user_lang)
    * [user_id](#plugin_api_user_id)
    * [user_is_anonymous](#plugin_api_user_is_anonymous)
    * [current_corpus](#plugin_api_current_corpus)
    * [text_types](#plugin_api_text_types)
* <a name="kontext_extensions_modifications"></a>KonText extensions/modifications (Plug-in objects interfaces)
    * [application_bar](Plug-in-API---Application-Bar)
    * [auth](Plug-in-API---Auth)
    * [conc_cache](Plug-in-API---Concordance-Cache)
    * [conc_persistence](Plug-in-API---Concordance-Persistence) 
    * [corparch](Plug-in-API---Corpora-Archive)
    * [db](Plug-in-API---DB)
    * [export](Plug-in-API---Export)
    * [footer_bar](Plug-in-API---Footer-Bar)
    * [getlang](Plug-in-API---Get-Language)
    * [live_attributes](Plug-in-API---Live-Attributes)
    * [locking](Plug-in-API---Locking)
    * [menu_items](Plug-in-API---Menu-Items)
    * [query_storage](#plugin_query_storage)
    * [sessions](Plug-in-API---Sessions)
    * [settings_storage](Plug-in-API---Settings-Storage)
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

<a name="plugin_api_set_shared">#</a> PluginApi.<b>set_shared(key, value)</b>

Puts a data item into a request-scope shared storage. This actually presents the only way how a plug-in can 
pass data to other plug-in within a request scope (remember - plug-ins' instances themselves are global).
Example: *ucnk_remote_auth3* loads a response from authentication service where the response contains not only user's credentials but also an HTML snippet to be displayed on pages. But the HTML handling task is actually performed by *ucnk_toolbar3* plug-in. To prevent it from calling the API for the second time, *auth* plugin stores the HTML into the shared space and makes it available for *application_bar* plug-in.

<a name="plugin_api_get_shared">#</a> PluginApi.<b>get_shared(key)</b>

Gets data from a request-scope shared storage. See *set_shared* for more details.

<a name="plugin_api_redirect">#</a> PluginApi.<b>redirect(url, code=303)</b>

Adds a request for redirect. Please note that calling this method will not make KonText
stop processing current action.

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


