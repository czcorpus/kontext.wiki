React components & Flux pattern
===============================

Starting from KonText version 0.7, [React](http://facebook.github.io/react/) (along with the [Flux pattern](https://facebook.github.io/flux/)) is a preferred way how to build dynamic components. Please avoid  creating components using concatenated HTML strings and/or jQuery objects.

Let's say we have a page:

```html
<section class="status">
<div id="component-hook"></div>
</section>
```

We define a React component (myViews.jsx):

```jsx
define(['vendor/react'], function (React) {
    'use strict';

    var lib = {};
    lib.init = function (dispatcher, mixins, someStore) {       
       var MyComponent = React.createClass({
           _changeHandler : function () {
               this.setState(someStore.getData());
           },
           _handleClick : function () {
               dispatcher.dispatch({
                   actionType: 'RANDOM_CORPUS_REQUEST',
                   props: {}
               }
           },
           getInitialState : function () {
               return someStore.getData();
           },
           componentDidMount : function () {
               someStore.addChangeListener(this._changeHandler);
           },
           componentWillUnmount : function () {
               someStore.removeChangeListener(this._changeHandler);
           }
           render : function () {
             return (
               <div>
                 <h3>{this.props.title}</h3>
                 <p><a onClick={this._handleClick}>Get random corpus</a></p>
                 <p>{this.state.corpus}</p>
               </div>
             );
           }
       });
       return {
           MyComponent: MyComponent
       }
    });
});
```


Then we define a page logic:

```typescript
import doc = require('path/to/document');
import util = require('path/to/util');
import myViews = require('myViews');

export class StatusStore extends util.SimplePageStore {
  // ....
}

export class MyPage extends doc.PageModel {

    someStore:utilSimplePageStore;

    constructor(conf:Kontext.Conf) {
        super(conf);
        this.someStore = new StatusStore();
    }
     
    init():void {
        var components = myViews.init(
            this.dispatcher, this.exportMixins(), this.someStore);
        var properties = {title: 'My component'};
        this.renderReactComponent(
            components.MyComponent, 
            document.getElementById('component-hook'),
            properties
        );
    }
}
```
