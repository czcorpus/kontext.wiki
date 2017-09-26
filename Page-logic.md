KonText page logic
==================

In general, each page (e.g. *first_form* for entering a query)  has its own JavaScript module counterpart which runs a respective client-side application for the page. These modules are located in *public/files/js/pages*. A page itself contains typically only a short snippet of code which calls module's *init()* method passing some data to it:

```js
// this is how the first_form page is initialized
require(['tpl/firstForm', 'conf'], function (firstForm, conf) {
    conf.somePageSpecificConf = 'foo';
    conf.anotherConf = {...};
    firstForm.init(conf);
});
```

A page module may extend (or incorporate in some other way) the *document.PageModel* object which manages page layout operations (i.e. the operations we can expect on any page):

```js
define(['tpl/document'], function (layoutModule) {
  'use strict';

  var lib = {};
  lib.init = function (conf) {
     lib.layoutModel = new layoutModel.PageModel(conf);
     lib.layoutModel.showMessage('info', lib.layoutModel.translate('Hi, the page has been initialized.'));
  };
  return lib;
});
```

For React+Flux code, *PageModel* provides several global stores (e.g. *MessageStore*) and view components (e.g. *Messages*, *PopupBox*).

A typical page logic initializes all the required Flux stores (using page data dumped by server-side to the *conf* object) and renders all the top level React components. Many of these actions are
asynchronous which means that the initialization is typically performed as a chain of promises.