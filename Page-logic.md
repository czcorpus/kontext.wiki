KonText page logic
==================

In general, each page has its own JavaScript module counterpart which manages all the necessary operations. These modules are located in *public/files/js/tpl*. A page itself contains typically only a short snippet of code which calls module's *init()* method passing some data to it:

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