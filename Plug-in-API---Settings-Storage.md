# [Plug-ins](Plug-in-API#kontext_extensions_modifications) / [settings_storage]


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
    
