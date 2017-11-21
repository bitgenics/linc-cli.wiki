[Home](Generic-React)

# Generic React - Getting State

### `config.redux`
####   - `config.redux.reducer` : `Reducer`
####   - `config.redux.middleware` : `[Middleware]`

```
import thunk from 'redux-thunk'
import reducer from './reducers';

const config = {
    // ...
    redux: {
        reducer: reducer,
        middleware: [ thunk ]
    },
    // ...
};

export default config;
```

As explained in the introduction, this page assumed we will handle state using Redux and Thunk (the latter for handling asynchronous actions). In order to make this work, we need to include `thunk` (from `redux-thunk`) and our own reducers, which we will put in the directory `reducers/`. You can define the root reducer in `config.redux.reducer`, as shown in the example. You can define the middleware, which is an array, in `config.redux.middleware`. 

We will also have actions, which we will put in the directory `actions`/, which will be explicitly imported into the reducers.

Since we're using Redux, we will need to add a provider and a store to the app. Also, since we're adding middleware (`thunk`) to Redux, we're going to have to deal with this too. Here is the updated `index.js`:

```
import React from 'react';
import { render } from 'react-dom';
import { Router, browserHistory } from 'react-router'
import { Provider } from 'react-redux'
import { createStore, applyMiddleware, compose } from 'redux'

// The Linc configuration file
import config from './linc.config.js'

// This describes the middleware that will be added to Redux (if any).
const configMiddleware = config.redux.middleware || [];

// This describes the initial state for the application. It is either 
// the initial state from the server side rendering, the configure 
// initial state, or an empty state.
const initialState = (window && window.__INITIALSTATE__) || config.redux.initialState || {};

// This is for inspection in the browser
const composeEnhancers = window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__ || compose;

// Create the store based on the root reducer, the initial state
// and the composed middleware.
const store = createStore(
    config.redux.reducer,
    initialState,
    composeEnhancers(applyMiddleware(...configMiddleware))
);

render(
    <Provider store={store}>
        <Router
            routes={config.router.routes}
            history={browserHistory} />
    </Provider>,
    document.getElementById('root')
);
```

At the top, we import a few new items: a `Provider` from `react-redux`, and `createStore`, `applyMiddleware`, `compose` from 'redux'. Further down we initialise the middleware that we will be using, the initial state, and compose the middleware. The (root) reducer is taken from the Linc configuration as shown at the top of this page. The `index.js` in that directory could look something like this: 

```
import { combineReducers } from 'redux'
import repoByName from './repository'
import profileName from './profileName'
import profileByName from './profile'

const rootReducer = combineReducers({
    repoByName,
    profileName,
    profileByName
});

export default rootReducer
```

It imports various specific reducers, and combines them into a root reducer using `combineReducers`. If you're familiar with Redux, this pattern should be clear.

### Server side rendering and initial state

As a result of our Server Side Rendering, a new state must passed into the web page. This is done inside a script tag. It looks something like this:

```<script>window.__INITIALSTATE__ = {state:{foo:"bar"}}</script>```

where the state can be anything that's appropriate for your site.

The initial state is loaded inside `index.js` as shown above. Here is a reminder: 

```const initialState = (window && window.__INITIALSTATE__) || config.redux.initialState || {};```

The initial state is then passed into the `createStore` function as the second parameter:

```
const store = createStore(
    config.redux.reducer,
    initialState,
    composeEnhancers(applyMiddleware(...configMiddleware))
);
```

The process of loading the state received from a server is called 'hydration'.

Next: [Others](React-Redux-Router-v3-Others)
