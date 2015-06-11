Action methods
==============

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

Annotation
----------

Action methods must be annotated via **@controller.exposed** decorator which writes respective
information into method's **\_\_dict\_\_**. Non-annotated methods are not considered to be action methods
and KonText's controller will refuse to run them via HTTP request. If the decorator contains arguments
KonText's controller checks whether their semantics matches with controller's state and and then decides
if and how to run the method.

<a name="annotation_access_level" href=#annotation_access_level">#</a> **access_level**

* **values**: 0 (default), 1

<a name="annotation_skip_corpus_init" href=#annotation_skip_corpus_init">#</a> **skip_corpus_init**

* **values**: False (default), True

If *True* then KonText does not initialize corpus object (which is typically expected to be initialized).

<a name="annotation_return_type" href=#annotation_return_type">#</a> **return_type**

* **values**: html (default), json

<a name="annotation_template" href=#annotation_template">#</a> **template**

* **values**: [a string value]

<a name="annotation_legacy" href=#annotation_legacy">#</a> **legacy**

* **values**: False (default), True

This value marks old-style (bonito2 adopted) actions methods.

### Example

```python
from controller import exposed

@exposed(access_level=1, return_type='json', template='user/foobar.tmpl')
def foo(self, request):
  return {'message': 'Hi %s!' % self._session_get('user', 'fullname')}