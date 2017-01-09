Action methods
==============

* [Intro](#intro)
* [Annotations](#annotations)
  * [access_level](#annotation_access_level)
  * [apply_semi_persist_args](#annotation_apply_semi_persist_args)
  * [http_method](#annotation_http_method)
  * [json_add_deferred](#annotation_json_add_deferred)
  * [legacy](#annotation_legacy)     
  * [page_model](#annotation_page_model) 
  * [return_type](#annotation_return_type)
  * [skip_corpus_init](#annotation_skip_corpus_init)
  * [template](#annotation_template)

<a name="intro"></a>
Action methods are controller's (= classed derived from *kontext.Kontext*) methods mapped to HTTP requests. Currently there is no configurable/dynamic routing which means the mapping is partially hardcoded in **public/app.py**.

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

<a name="annotations"></a>
Annotations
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

<a name="annotation_apply_semi_persist_args" href="#annotation_apply_semi_persist_args">#</a> **apply_semi_persist_args**

* **values**: False (default), True
  * False = do not apply stored semi-persistent values
  * True = do apply the values

Some action arguments are marked as "semi-persistent" which means they are stored in user's session and reused if needed. Typically in case there is an undefined argument (e.g. missing *corpname*). But this must be done only on demand as in many cases a missing argument means we actually do not want it to be set to any value (e.g. when submitting values).

<a name="annotation_http_method" href="#annotation_http_method">#</a> **http_method**

* **values**: POST, GET

Makes KonText to test whether the action's respective HTTP request matches defined type. If methods
do not match then the request is refused.

<a name="annotation_json_add_deferred" href="#annotation_json_add_deferred">#</a> **json_add_deferred**

Normally, when using *json* output mode the layout template data (aka *globals*) is not included in the result (i.e. only the values returned by the called method are included). In case the client requires data generated during the final phase of request processing (when *globals* are constructed) a custom function can be attached
to the action method. A dictionary it returns is merged into the result right before it is returned to the client.

```python
def add_query_code(ctrl):
  return dict(new_query_code=getattr(ctrl, '_q_code', None))

# ...
class Actions(Querying):
  @exposed(template='view.tmpl', page_model='view', json_add_deferred=add_query_code)
  def first(self, request):
    # ...
    pass
```

<a name="annotation_legacy" href="#annotation_legacy">#</a> **legacy**

* **values**: False (default), True

This value marks old-style (bonito2 adopted) actions methods. While new style methods use *request* as their first argument, legacy methods use directly mapped (form/URL -> method args) arguments with types guessed from the default values of method args.

Please note that in both cases, *self.args* always contains mapped "core" attributes.

```python
class MyActionClass(Kontext):

  @exposed(self, legacy=True)
  def foo(my_arg1='', my_arg2=0):
    return dict(
      msg='Legacy action maps URL/form args to method args, my_arg1: %s' % (my_arg1,),
      msg2='*self.args* is ready. See the current corp: %s' % self.args.corpname)

  @exposed()
  def bar(self, request):
    return dict(
      msg='New style action uses *request* object to access form and URL args, my_arg1: %s' % request.args['my_arg1'],
      msg2='But *self.args* is available too. See the current corp: %s' % self.args.corpname)
```

<a name="annotation_page_model">#</a> **page_model**

* **values** (file names from *public/files/js/tpl* without prefix)

Specifies a custom client-side page model used along with the current page template.

Example:

```python
@exposed(page_model='view')
def my_conc_view(self, request):
  # do a special stuff here
  self.view()
```

<a name="annotation_return_type" href="#annotation_return_type">#</a> **return_type**

* **values**: html (default), json

Forces a defined return type for an action. By default, the return type can be switched by a URL argument **format**. But in some cases it makes sense to specify a forced return type (e.g. for most AJAX actions we expect JSON and not HTML).

<a name="annotation_skip_corpus_init" href="#annotation_skip_corpus_init">#</a> **skip_corpus_init**

* **values**: False (default), True

If *True* then KonText does not initialize corpus object which is typically expected to be initialized (*Bonito* hardcoded this behavior). Otherwise KonText will try to initialize the current corpus (based on URL args and stored semi-persistent arguments).


<a name="annotation_template" href="#annotation_template">#</a> **template**

* **values**: [a string value]

By default, an action *say_hi* stored in module *lib/actions/foo* is expected to have a *templates/foo/say_hi.tmpl* template defined. To attach a different template to the method use the 'template' key:

```python
@exposed(template='view.tmpl')
def sortx(request):
  pass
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