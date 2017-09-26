# # [Plug-ins](Plug-in-API#kontext_extensions_modifications) / Plug-in API object (kontext.PluginApi)

Please note that the **PluginApi object lifetime is delimited by a single request**. It means that there can be no permanent 1:1 relationship between plug-in object and *PluginApi* object. *PluginApi* objects are typically injected via plug-in's exposed methods used by the controller.

<a name="plugin_api_set_shared">#</a> PluginApi.<b>set_shared(key, value)</b>

Put a data item into a request-scope shared storage. This is the only way how plug-ins can exchange data between
themselves (remember - plug-in attributes/state cannot be used for this).

**Example:** *ucnk_remote_auth3* loads a response from authentication service where the response contains not only user's credentials but also an HTML snippet to be displayed on pages. But the HTML handling task is actually performed by *ucnk_toolbar3* plug-in. To prevent it from calling the API for the second time, *auth* plugin stores the HTML into the shared space and makes it available for *application_bar* plug-in.

<a name="plugin_api_get_shared">#</a> PluginApi.<b>get_shared(key)</b>

Get data from a request-scope shared storage. See *set_shared* for more details.

<a name="plugin_api_get_environ">#</a> PluginApi.<b>get_from_environ(key, default=None)</b>

Return a WSGI environment variable.

<a name="plugin_api_redirect">#</a> PluginApi.<b>redirect(url, code=303)</b>

Set an HTTP redirect. Calling this method does not interrupt current action
processing - it just defines an additional HTTP response header.

<a name="plugin_api_cookies">#</a> PluginApi.<b>cookies</b> (@property)

Refers to the controller's KonTextCookie instance.

<a name="plugin_api_session">#</a> PluginApi.<b>session</b> (@property)

Refers to the "session" object (see [Werkzeug sessions](http://werkzeug.pocoo.org/docs/0.10/contrib/sessions/)).

<a name="plugin_api_refresh_session_id">#</a> PluginApi.<b>refresh_session_id()</b>

Registers a request to change session_id. This is typically done once a user changes status (logged-in/logged-out) 
etc. The actual change is done after an action is processed.

<a name="plugin_api_user_lang">#</a> PluginApi.<b>user_lang</b> (@property)

Contains current user's language (languge + region form - e.g. en_US, cs_CZ)

<a name="plugin_api_user_id">#</a> PluginApi.<b>user_id</b> (@property)

Contains a database ID of the current user

<a name="plugin_api_user_is_anonymous">#</a> PluginApi.<b>user_is_anonymous</b> (@property)

A *bool* attribute telling whether the current user is anonymous or not.

<a name="plugin_api_current_corpus">#</a> PluginApi.<b>current_corpus</b> (@property)

Contains a current corpus (= *manatee.Corpus*) instance

<a name="plugin_api_get_canonical_corpname">#</a> PluginApi.<b>get_canonical_corpname(c)</b>

Transform a general corpus name into a canonical one (e.g. *public/europarl* to *europarl*).

<a name="plugin_api_text_types">#</a> PluginApi.<b>text_types</b> (@property)

Contains all the text types (= structural attributes and their respective values) for
the current corpus.

<a name="plugin_api_current_url">#</a> PluginApi.<b>current_url</b> (@property)

Contains current URL (including correct protocol and application path prefix).

<a name="plugin_api_root_url">#</a> PluginApi.<b>root_url</b> (@property)

Contains application's root URL (including correct protocol and application path prefix).

