React components & Flux pattern
===============================

Starting from KonText version 0.11, [React](http://facebook.github.io/react/) (along with the [Flux pattern](https://facebook.github.io/flux/)) is the only way (except for D3.js generated charts) how to build dynamic components.

Let's say the page 'view.tmpl' contains a mounting point for some widget produced by "foo" plugin:

```html
<section class="status">
<div id="component-hook"></div>
</section>
```

We implement our version of "foo" plug-in which is used by some page logic (*js/pages/[something].ts*) to 
insert a specific component. Our plugin is expected to return an initialized React
component.

```ts

import {init as viewInit} from './view'; 

export class MyStore extends SimplePageStore {
   // ....
}

export class MyFooPlugin implements PluginInterfaces.IFoo {

    getView():React.Component {
        return this.view;
    }
}

export function init(pluginApi:Kontext.PluginApi):RSVP.Promise<ISomeKontextWidget> {
    return new RSVP.Promise((resolve:(d)=>void, reject:(err)=>void) => {
      const store = new MyStore();
      const views = viewInit(pluginApi.dispatcher(), pluginApi.getComponentHelper(), store);
      resolve(new MyFooPlugin(pluginApi, store, views.MyComponent));
    });
}

```

 
We define a React component (myViews.jsx):

```jsx

import * as React from 'vendor/react';

export function init(dispatcher, helpers, someStore) {       

  class MyComponent extends React.Component {
    constructor(props) {
      super(props);
      this._changeHandler = this._changeHandler.bind(this);
      this._handleClick = this._handleClick.bind(this);
      this.state = {
        someItem = someStore.getSomeItem()
      };
    }

    _changeHandler() {
      this.setState(someStore.getData());
    }
    
    _handleClick() {
      dispatcher.dispatch({
        actionType: 'RANDOM_CORPUS_REQUEST',
        props: {}
      }
    }
     
    componentDidMount() {
      someStore.addChangeListener(this._changeHandler);
    }
    
    componentWillUnmount() {
      someStore.removeChangeListener(this._changeHandler);
    }
    
    render() {
      return (
        <div>
          <h3>{this.props.title}</h3>
          <p><a onClick={this._handleClick}>Get random corpus</a></p>
          <p>{this.state.corpus}</p>
        </div>
      );
    }
  }

  return {
    MyComponent: MyComponent
  };
}   
```

Then we must define *myViews.d.ts* to be able to import our JSX file to TypeScript plug-in file.

```ts
export function init(dispatcher, helpers, someStore):{MyComponent:React.Component}
```

Now the core page logic (which is out of our control as plug-in developers) knows that it can do 
something like this:

```ts

import initSomePlugin from 'plugins/foo/init';

class ViewPageLogic {
    init():void {
        doSomeStuffBefore().then(
            () => {
                return initSomePlugin(this.layoutModel.pluginApi());
            }
        ).then(
            (somePlugin) => {
                this.layoutModel.renderReactComponent(
                    somePlugin.getView(),
                    document.getElementById('component-hook'),
                    { /* some properties */ }
                );    
            }
        ).then(
            () => { /* do stuff after */ }
        ).catch(
            (err) => {
                this.layoutModel.showMessage('error', err);
            }
        );
    }
}
```