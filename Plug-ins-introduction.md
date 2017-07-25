# Plug-ins introduction

* [Motivation](#motivation)
* [The fastest way to make the plug-ins work](#howto_make_plugins_work)
* [Server-side notes](#server_side_notes)
  * [Plug-in lifecycle](#server_side_notes__plugin_lifecycle)
  * [Passing general data to the client-side](#server_side_notes__passing_general_data_to_the_client_side)
  * [Plug-in configuration](#server_side_notes__plugin_configuration)
  * [Exporting custom actions](#server_side_notes__exporting_custom_actions)
  * [Exporting custom periodic tasks](#server_side_notes__exporting_custom_periodic_tasks)
* [Client-side notes](#client_side_notes)
  * [Mixing internal and external dependencies](#client_side_notes__mixing_external_and_internal_deps)
  * [Additional notes for the client-side](#client_side_notes__additional_notes_for_the_client_side)
* [Code guidelines](#code_guidelines)

<a name="#motivation"></a>
Motivation
----------

Because it is practically impossible to implement KonText in such a way that it meets all the possible requirements in terms of integrability into existing information systems and servers, some parts of the application are implemented as replaceable components (plug-ins) with predefined interface.

For example, if you have an existing user database or if you do not want to bother with user authentication at all
you can easily implement your own version of the *auth* plug-in. If you want for example to store user session data to files instead of a database, all you have to do is to rewrite the *sessions* plug-in appropriately.

You can start by exploring prepackaged plug-ins located in the *lib/plugins* directory. Please note that when writing your custom plug-in you should always inherit from predefined abstract plug-in classes (located in *lib/plugins/abstract*) because KonText may test which class the plug-in belongs to.

<a name="howto_make_plugins_work"></a>
The fastest way to make the plug-ins work
-----------------------------------------

KonText comes with so called *default* plug-ins (located in *lib/plugins* directory), which provide a complete, working set of replaceable components needed to run KonText with all the features enabled. All the plug-ins use the same database interface defined in *plugins.abstract.general_storage.KeyValueStorage*. The interface has currently two implementations available in KonText:

* [sqlite3](http://www.sqlite.org/)-based (uses [pysqlite](https://pypi.python.org/pypi/pysqlite) library) for testing and small installations
* [Redis](http://redis.io/)-based (uses [redis](https://pypi.python.org/pypi/redis/) library) for production installations

Initial user data import is up to an administrator but KonText comes with a little helper script located in *scripts/plugins/default_auth/managedb.py*. See *userdb.sample.json* file to find out how to prepare initial user data for the import.

<a name="server_side_notes"></a>
Server-side notes
-----------------

From a programming point of view, a KonText plug-in is a Python object returned from a Python module via a factory function *create_instance()*. Plug-in object is expected to implement proper abstract specification. In some cases (e.g. sessions) the abstract specification may be 3rd party.

```python
from abstract.query_storage import AbstractQueryStorage

class MyQueryStorage(AbstractQueryStorage):
    # implement all the methods
    pass

def create_instance(settings):
    return MyQueryStorage()
```

All the defined plug-ins can be accessed via *plugins.get([general_name])* function. This is used in KonText core code on many places. To access other plug-ins a plug-in code may declare its dependencies in a more convenient way - via *@plugins.inject* decorator. KonText will automatically inject them to the *create_instance()* function as positional arguments. Please note that the *settings* object will be always injected as the first argument:

```python
from plugins import inject

@inject('db', 'sessions')
def create_instance(settings, db, sessions):
   return MyPlugin(db, sessions)
```

<a name="server_side_notes__plugin_lifecycle"></a>
### Plug-in lifecycle

An important thing to consider is that plug-ins are *singleton-like* objects instantiated during KonText startup and existing as long as WSGI server runs. It means that any state they keep is shared between requests.

The best way to avoid problems is to **keep plug-in object stateless**. But sometimes it may be more convenient for a plug-in to have a state. In such case the *structures.ThreadLocalData* can be extended. This object, via its methods *setlocal*, *getlocal* and *haslocal* allows you to store and retrieve thread-local (= request-related in our case) data.

To set request-local data a plug-in must implement a method *setup*:

```python
def setup(self, controller_obj):
    # ask Controller something as it is already initialized
    pass
```

A simple example using thread-local data and the *setup* method may look like this:

```python
class ExtendedTutorialPlugin(structures.ThreadLocalData):
  def __init__(self):
    super(MyPlugin, self).__init__(('prefetch_job',))  # we have to specify thread-local value(s) explicitly here

  def setup(self, controller_obj):
    self.setlocal('prefetch_job', self.preload_user_tutorial(controller_obj.session_get('user', 'id')))

  def get_tutorial_info(self, chapter_id):
    job = self.getlocal('prefetch_job')
    job.join()
    return job.value
```

It should be noted that in case of KonText core plug-ins, a stateless solution (i.e. the one without need for calling plugin.setup()) can be usually found.

<a name="server_side_notes__passing_general_data_to_the_client_side"></a>
### Passing general data to the client-side

If your plug-in requires some data (besides the ones passed via defined interface methods) the plug-in may implement method *export*:

```python
def export(self, plugin_api):
    """
    arguments:
    plugin_api -- a controller.PluginApi instance
    """
    return { '...JSON serializable data...'}
```

The optional *export* method is called by KonText after an action is processed. It is expected
to return a JSON-serializable data which are then passed to the current template's client-side
model:

```ts
// within a page model

import LayoutModel = require('tpl/document');
import fooPlugin = require('plugins/foo/init');

export class MyPageModel {
    private layoutModel:LayoutModel.PageModel;

    constructor(layoutModel:LayoutModel.PageModel) {
        this.layoutModel = layoutModel;
    }

    init(conf):void {
        fooPlugin.init(this.layoutModel.getConf<any>('pluginData')['fooPlugin']);
    }
}
```

<a name="server_side_notes__plugin_configuration"></a>
### Plug-in configuration

Plug-ins are configured in *config.xml* under */kontext/global/plugins*. KonText uses a set of predefined names for the plug-ins throughout the application (see function *setup_plugins()* in *public/app.py*).

A concrete implementation of a plug-in can have any name but it is better to follow these rules:

1. A name should be composed of a custom prefix followed by the general plug-in name (e.g. *acme_sessions*)
  * KonText's default plug-ins use prefix *default_*
2. Client-side code (JavaScript, TypeScript) plug-in directory should have the same name only using camel case (e.g. *acmeSessions*)

Example:

```xml
<kontext>
  <global>
    <plugins>
      <live_attributes>
        <module>acme_live_attributes</module>
        <js_module>acmeLiveAttributes</js_module>
        ... additional configuration ...
      </live_attributes>
      ...
    </plugins>
    ...
  </global>
</kontext>
```

<a name="server_side_notes__exporting_custom_actions"></a>
### Exporting custom actions

A plug-in can export custom actions to different controller objects to allow specific functionality
to be implemented without affecting the core code. The following requirements must be met:

  1. Plug-in cannot overwrite existing actions
  2. action cannot be defined as an instance method (i.e. either a function or a *@classmethod* should be used)
  3. Plug-in object provides a method *export_actions* which returns a dictionary where keys are controller classes (not names) and values are lists of functions (not names) to be exported

Custom action names have no restrictions (as long as they do not conflict with the first rule mentioned above) but to prevent future name collisions, KonText guarantees that it will not be using actions with prefix *plugin_*.

```python
"""
my plug-in module
"""
from controller import exposed
import actions.user

@exposed(return_type='json')
def my_custom_action(ctrl, request):
   """
   'ctrl' argument refers to a controller instance
   """
   return do_stuff()


class MyPlugin(SomeKonTextAbstractPlugin):
    def export_actions(self):
        return {actions.user.User: [my_custom_action]}

```        

<a name="server_side_notes__exporting_custom_periodic_tasks"></a>
### Exporting custom periodic tasks

A typical KonText installation uses a lot of caching (concordance, frequency distribution, collocations) and archiving (subcorpora queries, shortened queries,...) which requires some regular maintenance. Although you can define a bunch of cron scripts, KonText offers a way how to register such tasks via [Celery Beat](http://docs.celeryproject.org/en/latest/userguide/periodic-tasks.html). In case your plug-in requires some
specific maintenance, you can export tasks which will be registered automatically and performed according to *beat* settings (see code example in the *conf/beatconfig.sample.py*).

```python
class MyPlugin(SomeAbstractPlugin):
    def export_tasks(self):
        def foo():
            return "foo"
        def sum(a, b):
            return a + b

    return (foo, sum)
```

:construction_worker: TODO


<a name="client_side_notes"></a>
Client-side notes
-----------------

Although some plug-ins are server-only (i.e. implemented in Python and running on server), there are many cases where it is necessary to implement a client-side functionality too. The client-side logic may just manipulate/analyze page's contents or it may generate most of the content by itself (see e.g. the implementation of default *corparch* plugin - *public/files/js/plugins/defaultCorparch/**). In an extreme case, KonText just passes data between server-side and client-side of the plug-in having no clue about details.

### Plug-in structure and initialization

Source code must reside in its own directory within the *plugins* directory. A name of the directory must be specified in config.xml as *js_module* element. Plugin's entry point module must be always named *init* (i.e. the file must be *init.js* or *init.ts*)

In case of optional plug-ins the *init.ts* module should provide a default export of its initialization function:

```ts

export class MyPluginClass {
// some implementation
}

export default function initMyPlugin(pluginApi:Kontext.PluginApi):RSVP.Promise<MyPluginClass> {
    return new RSVP.Promise<MyPluginClass>((resolve:(v)=>void, reject:(err)=>void) => {
        resolve(new MyPluginClass());
    });
}
```

Please note that a *Promise* is expected to be returned. This ensures that all the initialization is done properly even if there are some asynchronous actions involved. While possible, it is not recommended to include a time consuming initialization actions in the function above as plug-ins may wait one for another. It is always a better way to e.g. load server data as late as possible (e.g. once user opens a widget).

Some plug-in objects are required to implement an interface. For more details see *js/types/plugins.d.ts*.

Due to the architecture used by KonText (React+Flux), most of the communication is performed via actions send by components to stores.



### Plug-in name remapping

:exclamation: Please note that no matter how you name your plug-in directory, modules will be always referred via plugin general name. E.g. if you implement your own implementation of the *corparch* plugin and install it in *public/files/js/plugins/mySuperCoolPlugIn* KonText will still be expecting you to use *corparch* identifier:

```typescript
import * as plugin from 'plugins/corparch/init';

// plugin variable will actually point to your 
// public/files/js/plugins/mySuperCoolPlugIn/init.js module
```

<a name="client_side_notes__mixing_external_and_internal_deps"></a>
### Mixing external and internal dependencies

In case you have a local JS/TS file depending on one or more external files loaded by browser
on the fly, Grunt (the build tool) must be informed that these dependencies should be excluded
from the *production* build process (in the *devel* build process, this is not an issue since there 
is no JS optimization/merging involved). To achieve that, create a file called *build.json* within
your plug-in directory (*public/files/js/plugins/your-plugin*) and create an *ignoreModules* entry:

```json
{
    "ignoreModules": ["external-vendor/auth", "visit-counter"]
}
```

Please note that this expects you to export proper URLs and module identifiers via 
*get_scripts(self, plugin_api)* method. This currently works only for the *application_bar* plug-in.


To use custom modules with specific import paths (e.g. typical production *JQuery* file defines a *jquery* import), you can use *remapModules* entry in *build.json*:

```json
{
    "remapModules": {
        "jquery": "plugins/myTagBuilderPlugin/jquery-3.2.1.min"
    }
}
```

Please note that the path is relative to *public/files/js* and there is no suffix (*js*) in the module path.



<a name="client_side_notes__additional_notes_for_the_client_side"></a>
### Additional notes for the client-side

* Available 3rd party libraries include:
  * [D3.js](https://d3js.org/)
  * [Immutable.js](https://facebook.github.io/immutable-js/)
  * [jQuery](http://jquery.com/) - **this will be removed in KonText 1.0**
  * [jQuery-cookies](https://github.com/carhartl/jquery-cookie) (a jQuery plug-in)  - **this will be removed in KonText 1.0**
  * [React](https://facebook.github.io/react/)
  * [RSVP](https://github.com/tildeio/rsvp.js/)
  * [Soundmanager2](http://www.schillmania.com/projects/soundmanager2/)this)

* JavaScript code related to a concrete page can be found in *public/files/js/tpl/page_name*.
* Plug-ins are located in *public/files/js/plugins/pluginNameCamelCase*
* New client-side libraries and plug-ins can be written in [TypeScript](http://www.typescriptlang.org/) - KonText's Gruntfile takes care of TypeScript compilation automatically
* User interface components should be implemented in React using [Flux pattern](https://facebook.github.io/flux/)
* Plug-in's custom CSS should be located inside plug-in's directory; Grunt script will merge it automatically to the main CSS file
* Any custom static 3rd party JavaScript files should be also in plug-in's directory
  * Some plug-ins (application_bar, footer_bar) support linking of an external JavaScript/CSS files (KonText generates respective *link* elements for them). Always link only resources you know well as this function may cause tricky security issues


<a name="code_guidelines"></a>
Code guidelines
---------------

It is recommended to add at least the following information to plug-in's module docstring:

* 3rd party libraries needed to run the plug-in
* required config.xml entries to properly configure the plug-in (ideally using [RelaxNG compact syntax])(http://www.relaxng.org/compact-tutorial-20030326.html)
* required data model (custom database schema, change in existing records etc.)

Because KonText is slowly moving towards [React](http://facebook.github.io/react/)-based components and [Flux](https://facebook.github.io/flux/)-based architecture we strongly recommend to implement any new functionality as React views with appropriate Flux Stores. Please see [React-components](React-components) for more information.