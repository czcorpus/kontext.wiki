Plug-ins specification
======================

<a name="plugin_api"></a>
Plug-in API
-----------

When talking about plug-ins, both KonText documentation and source code use two similar terms which must be clarified first:

* **PluginApi** is a proxy object providing access to functions related to a currently processed request/action. It is typically passed as the first argument of plug-in interface methods.
* **Plug-in interface** is an interface of a specific plug-in type (*sessions*, *db*, *taghelper*,...).

![Plug-in vs. controller](https://github.com/czcorpus/kontext/wiki/images/plugin-struct.png)

### Plug-in API (kontext.PluginApi class)

The *PluginApi* is instantiated "per request".

  * [set_shared(key, value)](Plug-in-API-Object#plugin_api_set_shared)
  * [get_shared(key, default=None)](Plug-in-API-Object#plugin_api_get_shared)
  * [get_from_environ(key, default=None)](Plug-in-API-Object#plugin_api_get_environ)
  * [redirect(url, code=303)](Plug-in-API-Object#plugin_api_redirect)
  * [cookies](Plug-in-API-Object#plugin_api_cookies)
  * [session](Plug-in-API-Object#plugin_api_session)
  * [refresh_session_id()](Plug-in-API-Object#plugin_api_refresh_session_id)
  * [user_lang](Plug-in-API-Object#plugin_api_user_lang)
  * [user_id](Plug-in-API-Object#plugin_api_user_id)
  * [user_is_anonymous](Plug-in-API-Object#plugin_api_user_is_anonymous)
  * [current_corpus](Plug-in-API-Object#plugin_api_current_corpus)
  * [get_canonical_corpname(c)](Plug-in-API-Object#plugin_api_get_canonical_corpname)
  * [current_url](Plug-in-API-Object#plugin_api_current_url)
  * [root_url](Plug-in-API-Object#plugin_api_root_url)
  * [text_types](Plug-in-API-Object#plugin_api_text_types)

<a name="kontext_extensions_modifications"></a>
### KonText plug-ins interfaces

  * [application_bar](Plug-in-API---Application-Bar)
  * [auth](Plug-in-API---Auth)
  * [chart_export](Plug-in-API---Chart-Export)
  * [conc_cache](Plug-in-API---Concordance-Cache)
  * [conc_persistence](Plug-in-API---Concordance-Persistence) 
  * [corparch](Plug-in-API---Corpora-Archive)
  * [db](Plug-in-API---DB)
  * [export](Plug-in-API---Export)
  * [footer_bar](Plug-in-API---Footer-Bar)
  * [getlang](Plug-in-API---Get-Language)
  * [issue_reporting](Plug-in-API---Issue-Reporting) :new: 
  * [live_attributes](Plug-in-API---Live-Attributes)
  * [<del>locking</del>](Plug-in-API---Locking)
  * [menu_items](Plug-in-API---Menu-Items)
  * [query_storage](#plugin_query_storage)
  * [sessions](Plug-in-API---Sessions)
  * [settings_storage](Plug-in-API---Settings-Storage)
  * [subcmixer](Plug-in-API---Subcmixer)
  * [subc_restore](Plug-in-API---Subcorpus-Restore)
  * [syntax_viewer](Plug-in-API---Syntax-Viewer)
  * [taghelper](Plug-in-API---Tag-Helper)
  * [token_detail](Plug-in-API---Token-Detail) :new:
  * [user_items](Plug-in-API---User-Items)

