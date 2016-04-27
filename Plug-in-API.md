Plug-ins specification
======================

<a name="plugin_api"></a>
Plug-in API
-----------

When talking about plug-ins, KonText documentation and source code uses two similar terms which must be clarified first:

* **Plug-in API** is a proxy object providing access to KonText's controller and related objects. This prevents too tight coupling between plug-ins and controller. I.e. it is a service plug-ins may use to access KonText general functions.
* **Plug-in interface** is an interface of a specific plug-in type (*sessions*, *db*, *taghelper*,...). This is important for developers of alternative solutions to existing KonText plug-ins.

![Plug-in vs. controller](https://github.com/czcorpus/kontext/wiki/images/plugin-struct.png)

### Plug-in API (kontext.PluginApi class)

  * [set_shared()](Plug-in-API-Object#plugin_api_set_shared)
  * [get_shared()](Plug-in-API-Object#plugin_api_get_shared)
  * [get_environ()](Plug-in-API-Object#plugin_api_get_environ)
  * [redirect()](Plug-in-API-Object#plugin_api_redirect)
  * [cookies](Plug-in-API-Object#plugin_api_cookies)
  * [session](Plug-in-API-Object#plugin_api_session)
  * [refresh_session_id()](Plug-in-API-Object#plugin_api_refresh_session_id)
  * [user_lang](Plug-in-API-Object#plugin_api_user_lang)
  * [user_id](Plug-in-API-Object#plugin_api_user_id)
  * [user_is_anonymous](Plug-in-API-Object#plugin_api_user_is_anonymous)
  * [current_corpus](Plug-in-API-Object#plugin_api_current_corpus)
  * [current_url](Plug-in-API-Object#plugin_api_current_url)
  * [text_types](Plug-in-API-Object#plugin_api_text_types)

<a name="kontext_extensions_modifications"></a>
### KonText extensions/modifications (Plug-in objects' interfaces)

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
  * [subc_restore](Plug-in-API---Subcorpus-Restore)
  * [taghelper](Plug-in-API---Tag-Helper)
  * [user_items](Plug-in-API---User-Items)
