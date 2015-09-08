Action methods
==============

* [Annotation](#annotation)
  * [access_level](#annotation_access_level)
  * [skip_corpus_init](#annotation_skip_corpus_init)
  * [return_type](#annotation_return_type)
  * [http_method](#annotation_http_method)
  * [template](#annotation_template)
  * [legacy](#annotation_legacy)      
  * [argmappings](#annotation_argmappings)

Action methods are controller's (= **kontext.Kontext** class) methods mapped to HTTP requests. Currently there is no configurable/dynamic routing which means the mapping is partially hardcoded in **public/app.py**.

| URL pattern | controller package       | notes |
|-------------|--------------------------|-------|
| **/**[method_name] | **actions.concordance** | from historical reasons, concordance-related methods are mapped directly to the root URL |
| **/fcs/**[method_name] | **actions.fcs** | Federated Content Search |
| **/user/**[method_name] | **actions.user** | user-related actions (login, logout, profile,...) |
| **/subcorpus/**[method_name] | **actions.subcorpus** | subcorpus actions (create, list,...) |
| **/options/**[method_name] | **actions.options** | options (view attributes, data listing properties,...) |
| **/admin/**[method_name] | **actions.admin** | administration (currently not used much) | 
| **/corpora/**[method_name] | **actions.corpora** | corpus-related (list corpora, info about,...) |

In case your plug-in implementation requires a specific action KonText does not provide 
it is possible to [define custom action(s) within your plug-in module](Plug-ins-introduction#server_side_notes__exporting_custom_actions).

<a name="annotation"></a>
Annotation
----------

Action methods must be annotated via **@controller.exposed** decorator which writes respective
information into method's **\_\_dict\_\_**. Non-annotated methods are not considered to be action methods
and KonText's controller will refuse to run them via HTTP request. If the decorator contains arguments
KonText's controller checks whether their semantics matches with controller's state and and then decides
if and how to run the method.

<a name="annotation_access_level" href="#annotation_access_level">#</a> **access_level**

* **values**: 0 (default), 1
  * 0 = public access
  * 1 = user must be logged-in to access the method

<a name="annotation_skip_corpus_init" href="#annotation_skip_corpus_init">#</a> **skip_corpus_init**

* **values**: False (default), True

If *True* then KonText does not initialize corpus object which is typically expected to be initialized (*Bonito* hardcoded this behavior). Otherwise KonText will try to initialize the current corpus (based on URL args and session state), check for the access rights etc.

<a name="annotation_return_type" href="#annotation_return_type">#</a> **return_type**

* **values**: html (default), json

<a name="annotation_http_method" href="#annotation_http_method">#</a> **http_method**

* **values**: POST, GET

Makes KonText to test whether the action's respective HTTP request matches defined type. If methods
do not match then the request is refused.

<a name="annotation_template" href="#annotation_template">#</a> **template**

* **values**: [a string value]

By default, an action *lib/actions/foo#say_hi()* is expected to have a *templates/foo/say_hi.tmpl* template defined. To attach a different template to the method use the 'template' key:

```python
@exposed(template='view.tmpl')
def sortx(request):
  pass
```

<a name="annotation_legacy" href="#annotation_legacy">#</a> **legacy**

* **values**: False (default), True

This value marks old-style (bonito2 adopted) actions methods. While new style methods use *request* as their first argument with optional argument mapping helpers (see [argmappings](#annotation_argmappings)) legacy methods use directly mapped (form/URL -> method args) arguments and controller's *args* (bonito-open maps these directly to *self*) attribute as a source of passed parameters.

<a name="annotation_argmappings" href="#annotation_argmappings">#</a> **argmappings**

* **values**: [a tuple of classes]

This was motivated by an attempt to move global-like HTTP-mapped attributes from the controller to some separated namespace. In *bonito2*/*bonito-open* all these attributes (there are tens of them) are thrown into a single pile and nobody actually knows where and when they are actually needed.

On the other side, there are cases when several methods (this happens typically in the **actions.concordance** package) share same arguments, pass them around, export them to templates etc. In such case it is quite error-prone to handle them individually and manually.

KonText defines a package **argmappings** which contains several classes with reusable attributes sets. These sets match several typical repeated tasks (e.g. preserving a concordance, handling kwic detail,...). Argument mapping objects are not implicit - an action method must declare its interest in accessing (some of) them. KonText injects required mappings as arguments of the action:

```python
@exposed(argmappings=(ConcArgsMapping,))  # here we define argument mapping we want to work with
def foo(self, request, conc_args):  # and here we can expect a positional argument to be injected
  out = {}
  # do some stuff, update out
  # ...
  # pass current concordance keys and values to the template
  corpus_id = conc_args.corpname
  # ...
  aligned_corpora = conc_args.getlist('sel_aligned')
  # ...
  return out
```

*KonText* also automatically updates template data using all requested argument mappings:

```python
class MyArgMapping(object):
  foo = Parameter('default_value')
  bar = Parameter([])

# ... in action controller:
@exposed(argmappings=(MyArgMapping,))
def my_action(self, request, my_args):
  # do some stuff
```

```html
<p>Foo is $foo</p>
<p>Bar is $bar</p>
```

In fact, argument mapping object can be accessed even if a method does not declare its interest via the **argmapping** key. But in such case it recieves just a freshly created instance without values mapped from HTTP request (*argmapping.AttrMappingInfoProxy*):

```python
@exposed
def bar(self):
  # argmapping can be obtained even if the method does not register it
  # but the values will be empty/default ones
  argmapping = self.get_args_mapping(ConcArgsMapping)
  x = argmapping.attr_allpos # x is now 'kw' which is the default value
  # you can also fetch just keys:
  keys = self.get_args_mapping_keys(ConcArgsMapping)
```



### Examples

```python
from controller import exposed

@exposed(access_level=1, return_type='json', template='user/foobar.tmpl')
def foo(self, request):
  return {'message': 'Hi %s!' % self._session_get('user', 'fullname')}


@exposed(legacy=True, access_level=0)
def foo(self, some_arg='', another_arg=''):
  # Legacy method does not come with the *request* argument.
  # It instead uses arguments the controller maps HTTP request
  # parameters to and also controller's properties initialized
  # in the same way.
  pass
```