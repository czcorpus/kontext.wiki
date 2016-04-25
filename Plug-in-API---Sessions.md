# [Plug-ins](Plug-in-API#kontext_extensions_modifications) / [sessions]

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
