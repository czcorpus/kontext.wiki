KonText page logic
==================

In general, each page (e.g. *first_form* for entering a query)  has its own JavaScript module counterpart which runs a respective client-side application for the page. These modules are located in *public/files/js/pages*. A page itself (i.e. its inline JavaScript code within the *script* tag) contains typically only a set of dumped server data used by the client-side and a few lines of page model initialization:

```js
// this is how the first_form page is initialized
require(['tpl/firstForm', 'conf'], function (firstForm, conf) {
    conf.somePageSpecificConf = 'foo';
    conf.anotherConf = {...};
    firstForm.init(conf);
});
```

A page model may extend (or incorporate in some other way) the *document.PageModel* object which manages page layout operations (i.e. the operations we can expect on any page). The *document.PageModel* provides several global stores (e.g. *MessageStore*) and view components (e.g. *Messages*, *PopupBox*, *ModalOverlay*) used throughout the application. 

```ts

export class SomePageModel {

    private layoutModel:PageModel;

    constructor(layoutModel:PageModel) {
        this.layoutModel = layoutModel;
    }

    init():void {
       // e.g.:
       this.layoutModel.getStores().mainMenuStore.disableMenuItem('menu-view');
       // do the work here ...
    }
}

export function init(conf:Kontext.Conf):void {
    const layoutModel = new PageModel(conf);
    const pageModel = new SomePageModel(layoutModel);
    pageModel.init();
}
```

A typical page logic initializes all the required Flux stores (using page data dumped by server-side to the *conf* object) and renders all the top level React components. Many of these actions are
asynchronous which means that the initialization is typically performed as a chain of promises (see e.g. [firsForm.ts](https://github.com/czcorpus/kontext/blob/master/public/files/js/pages/firstForm.ts).