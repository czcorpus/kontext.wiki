# General code and architecture guide [work in progress...]

## Client-side

### Used technologies

* core UI functionality and plug-ins for general use should be implemented as [React](https://facebook.github.io/react/) components along with the [Flux](https://facebook.github.io/flux/) architectural pattern
  * use functional components if possible; state should present in components representing some high level UI blocks (e.g. a form, result data list etc.).
  * generate state by fetching data from stores' getters
    * sometimes this is not necessary (e.g. simple flags like "hintVisible?")
* at least non-jsx code should be written in TypeScript avoiding *any* type as much as possible
* use Immutable.js for store collections


### Code

*Make dependencies between objects explicit and as concrete as possible*

```ts
class Foo {

  two:Two;
  
  constructor(one:One) {
    // unless you need "one" for other purposes here, 
    // this is not recommended:
    this.two = one.getTwo(); 
  }
}
```

```ts

class Foo {

  two:Two;

  constructor() {
    // This is not recommended as it
    // hides the dependency.
    this.two = new Two(); 
  }
}
```

```ts
class Foo {
  
  two:Two;
 
  // this is OK
  constructor(two:Two) {
    this.two = two;
  }
}
```

This should also apply for using page configuration (*pages.document.PageModel.getConf()*). It is always better to pass miscellaneous configuration values directly rather then passing whole layoutModel (unless you really need its API).


```ts

class AHandler {
  constructor(canonicalId:string) {
    // do stuff
  }
}

class MyPage {

  private layoutModel:Kontext.PageModel;

  private fooHandler:AHandler;

  constructor(layoutModel:Kontext.PageModel) {
    this.layoutModel = layoutModel;
    // we fetch a value from page config:  
    const cid = this.layoutModel.getConf<Kontext.FullCorpusIdent>('corpusIdent');
    // then we pass the value directly
    this.fooHandler = new AHandler(cid.canonicalId);
  }
}
```



