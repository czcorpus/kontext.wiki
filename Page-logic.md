KonText page logic
==================

In general, each page (e.g. *first_form* for entering a query)  has its own JavaScript module counterpart which runs a respective client-side application for the page. These modules are located in *public/files/js/pages*. A respective HTML page contains typically server generated data for the client-side stored in a global variable `__conf` and a page JS module as another global variable `[action name camel case]Page` (e.g. `firstFormPage`).

A JS page module creates a page logic object (unhappily called "model") containing one or more application logic models and a root React component providing page's user interface. Generally, a page model includes an instance to the `PageModel` type which represents logic provided by page layout for any page. The `PageModel` class provides many useful  operations for URL generating, Ajax, configuration access, message translation etc. The *document.PageModel* initializes several global models (e.g. *MessageModel*) and view components (e.g. *Messages*, *PopupBox*, *ModalOverlay*) used throughout the application. The models should be always manipulated only via `Actions`.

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