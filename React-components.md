React components
================

Starting from KonText version 0.7, React is a preferred way how to build dynamic components. Please avoid  creating components using concatenated HTML strings and/or jQuery objects.


```jsx

define(['vendor/react'], function (React) {
    'use strict';

    var lib = {};
    lib.init = function (dispatcher, mixins, layoutViews, someStore, anotherStore) {       
       var MyComponent = React.createClass({
           render : function () {
             return <p>hi!</p>;
           }
       });
       return {
           MyComponent: MyComponent
       }
    });
});
```
