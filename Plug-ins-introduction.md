Plug-ins introduction
=====================

* [Motivation](#motivation)
* [The fastest way to make the plug-ins work](#howto_make_plugins_work)
* [Server-side notes](#server_side_notes)
* [Client-side notes](#client_side_notes)

<a name="#motivation"></a>
Motivation
----------

Because it is practically impossible to implement KonText in such a way that it mets all the possible requirements in terms of integrability into existing information systems and servers, some parts of the application are implemented as replaceable components (plug-ins) with predefined interface.

For example, if you have an existing user database or if you do not want to bother with user authentication at all
you can easily implement your own version of the *auth* plug-in. If you want for example to store user session data to files instead of a database, all you have to do is to rewrite the *sessions* plug-in appropriately.

You can start by exploring prepackaged plug-ins located in the *lib/plugins* directory. To make clear which methods are required it is advisable to explore and inherit from abstract plug-in classes in *lib/plugins/abstract* directory.

<a name="howto_make_plugins_work"></a>
The fastest way to make the plug-ins work
-----------------------------------------

KonText comes with so called *default* plug-ins (located in *lib/plugins* directory), which provide a complete, working set of replaceable components needed to run KonText with all the features enabled. All the plug-ins use the same database interface defined in *plugins.abstract.general_storage.KeyValueStorage*. The interface has currently two implementations available in KonText:

* [sqlite3](http://www.sqlite.org/)-based (uses [pysqlite](https://pypi.python.org/pypi/pysqlite) library) for testing and small installations
* [Redis](http://redis.io/)-based (uses [redis](https://pypi.python.org/pypi/redis/) library) for production installations

Initial user data import is up to an administrator but KonText comes with a little helper script located in *scripts/plugins/default_query_storage*. See *userdb.sample.json* file to find out how to prepare initial user data for the import.

<a name="server_side_notes"></a>
Server-side notes
-----------------

In general, a plug-in is a Python object defined in a Python module which provides a factory function
*create_instance*

```python
def create_instance(settings, *args, **kwargs):
    return MyPluginImplementation()
```

Based on a configured plug-in name (see [plug-in configuration](#plugin_configuration)), KonText will make the plug-in available via the *plugins* package (e.g. *plugins.auth*).

### Plug-in lifecycle

The most important thing to consider is that plug-in's lifecycle is not driven by an HTTP request. Plug-ins are instantiated during KonText startup and will live as long as WSGI server runs. It means that any state they keep is shared between requests.

The best way to avoid problems is to keep plug-in object stateless. But sometimes it may be more convenient for a plug-in to have a state. In such case the *structures.ThreadLocalData* can be extended. This object, via its methods *setlocal*, *getlocal* and *haslocal* allows you to store and retrieve thread-local (= request-related in our case) data.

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

### Passing general data to the client-side

If your plug-in requires some data (besides the ones passed via defined interface methods) the plug-in may implement method *export*:

```python
def export(self, user_id, lang):
    """
    arguments:
    user_id -- a database ID of a user
    lang -- xx_YY (country and region)
    """
    return { '...JSON serializable data...'}
```

The optional *export* method is called by KonText after an action is processed. It is expected
to return a JSON-serializable data which are then passed to the current template's client-side
model:

```js
// within a page model
require(['tpl/document', 'plugins/foo'], function (LayoutModel, fooPlugin) {
    'use strict';

    var lib = {};

    lib.init = function (conf) {
        var layoutModel = new LayoutModel.LayoutModel(conf);
        fooPlugin.init(layoutModel.getConf('pluginData')['fooPlugin']);
    };
    return lib;
});
```

<a name="plugin_configuration"></a>
### Plug-in configuration

Plug-ins are configured in *config.xml* under */kontext/global/plugins*. Although three different names for different
contexts can be used for a single plug-in in theory:

1. a name of a module/file containing the plug-in implementation
2. a dynamically created module attached to the *plugins* package (see *app.py*)
3. a name of a tag in *config.xml*

it is a good practice to use a single name/id. E.g. if you implement a module
*corpus_enhancer* then:

1. your respective Python file should be *lib/plugins/corpus_enhancer.py*
2. plug-in configuration should look like this:
```xml
<kontext>
  <global>
    <plugins>
      <corpus_enhancer>
        <module>corpus_enhancer</module>
        ... additional configuration ...
      </corpus_enhancer>
      ...
    </plugins>
    ...
  </global>
</kontext>
```
3. And the registration (which defines a dynamically created module) in *app.py* will look like this:
```python
optional_plugins = (
    # ... existing KonText plug-ins ...
    ('corpus_enhancer', (dependency1, dependency2,...))
)
```

When implementing an optional plug-in, you can make it dependent on both default and optional plug-ins. These dependencies
are passed as arguments to your *factory function*. The only thing to be aware of is that optional plug-in dependencies
in *optional_plugins* (file *app.py*) must be specified using strings (i.e. you cannot directly use the package *plugins*)
because when Python interpreter executes the optional plug-ins configuration no optional plug-in is instantiated yet.

In the following example we define *my_plugin* with two dependencies:
 1. *settings* is a required plug-in (=> it is already instantiated and we can refer it as any other module)
 2. *some_optional_plugin* is an optional plug-in (=> it cannot be guaranteed to be loaded yet and must refer it via a string).

```python
optional_plugins = (
        # ...
        ('my_plugin', ('some_optional_plugin', settings)),
        # ...
)
```

It is also recommended to add at least following information to plug-in's module docstring:

* 3rd party libraries needed to run the plug-in
* required config.xml entries to properly configure the plug-in
* required database schema if any




<a name="client_side_notes"></a>
Client-side notes
-----------------

While most plug-ins are server-only (i.e. implemented in Python), there are exceptions where it is necessary to implement a client-side interfaces too. The client-side logic may just manipulate/analyze page's contents or it may generate most of the contents by itself (see e.g. the implementation of default corplist plugin - *defaultCorplist.ts* and *defaultCorplistView.jsx*). In an extreme case KonText just passes data between server-side and client-side of the plug-in. 


Client-side plug-in must be defined as an [AMD](https://github.com/amdjs/amdjs-api) compatible module. A sample implementation may look like this:

```js
define(['jquery'], function ($) {
var lib = {};

    lib.init = function () {
        var button = $(document.createElement('button'));

        button.text('say hello')
        	.on('click', function () {
            	console.log('hello');
        	 });
        $('#mainform').append(button);
    };

    return lib;
});
```

Because KonText is slowly moving towards [React](http://facebook.github.io/react/)-based components and [Flux](https://facebook.github.io/flux/)-based architecture we strongly recommend to implement any new functionality as React views with appropriate Flux Stores. Such plug-ins will be likely implemented as a view module:

```jsx
define(['vendor/react'], function (React) {
	'use strict';

	var lib = {};

	lib.init = function (dispatcher, mixins, storeProvider) {
		var ButtonComponent = React.createClass({
            changeListener : function () {
                console.log('well, things have changed...');
            },
            componentDidMount : function () {
				storeProvider.helloStore.addChangeListener(this.changeListener);
            },
            componentWillUnmount : function () {
                storeProvider.helloStore.removeChangeListener(this.changeListener); 
			},
            handleClick : function () {
                dispatcher.dispatch({
                    actionType: 'HELLO_BUTTON_CLICKED'
                });
            },
            render : function ()  {
                return <button onClick={this.handleClick}>say hello</button>;
            }
        });

        return {
            ButtonComponent: ButtonComponent
        }
    }
});
```

and a "model" module which is loaded by a page model (details depend on how the plug-in is integrated to KonText):

```typescript

class HelloStore extends util.SimplePageStore {
    // ... attributes ...

    constructor(pluginApi:Kontext.PluginApi) {
        super();
        var self = this;
        this.pluginApi = pluginApi;
        this.pluginApi.dispatcher().register(function (payload:Kontext.DispatcherPayload) {
			switch (payload.actionType) {
				case 'HELLO_BUTTON_CLICKED':
                // do something
                self.notifyChangeListeners();
				break;
		});

    }
    // ...
}

class MyPluginLogic {
    helloStore:HelloStore;
    // ... etc.
}

// exported initialization (name may differ) function is the only thing
// KonText actually knows about
export function init(...) {  thing 
 
}

```


### Additional notes for the client-side

* Available 3rd party libraries include:
	* [React](https://facebook.github.io/react/)
	* [RSVP](https://github.com/tildeio/rsvp.js/)
	* [jQuery](http://jquery.com/)
	* [jQuery-cookies](https://github.com/carhartl/jquery-cookie) (a jQuery plug-in)
	* [Soundmanager2](http://www.schillmania.com/projects/soundmanager2/)
	* [Typeahead + Bloodhound](http://twitter.github.io/typeahead.js/)
	* [virtual-keyboard](http://www.greywyvern.com/code/javascript/keyboard).
* JavaScript code related to a concrete page can be found in *public/files/js/tpl/page_name*.
* Plug-ins are located in *public/files/js/plugins/pluginNameCamelCase*
* New client-side libraries and plug-ins can be written in [TypeScript](http://www.typescriptlang.org/) - KonText's Gruntfile takes care of TypeScript compilation automatically
* Currently there is no solution how to add a CSS file to a plug-in but you can use your custom [theme](/czcorpus/kontext/wiki/Custom-themes) to configure plug-in's visuals.
