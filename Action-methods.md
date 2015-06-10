Action methods
==============


Annotation
----------

Action methods can be annotated via **@controller.exposed** decorator which writes respective
information into method's **\_\_dict\_\_**. KonText checks for these data before it invokes a method
and makes proper settings and checks.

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