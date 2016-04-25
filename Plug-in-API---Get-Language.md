# [Plug-ins](Plug-in-API#kontext_extensions_modifications) / [getlang]


interface: **plugins.abstract.getlang.AbstractGetLang**
type: **optional**
client-side: **-**

This optional plug-in allows you to implement your own way how to detect user's language settings. By default,
KonText tries to detect the language from browser settings (*Accept-Language*) and offers also a UI element to switch languages manually. But you may require a different way how to to this (e.g. by detecting the language from IP address or from an API of some information system KonText will be part of).


<a name="getlang.fetch_current_language" href="#getlang.fetch_current_language">#</a> AbstractGetLang.<b>fetch_current_language(source)</b>

**arguments:**

* *source* -- a *Cookie.BaseCookie* compatible object


<a name="getlang.get_fallback_language" href="#getlang.get_fallback_language">#</a> AbstractGetLang.<b>get_fallback_language()</b>

Optionally, a method to get a fallback language can be implemented. It is used in case your "other application" (or central authority via *application_bar*) sets some language your version of KonText does not support.