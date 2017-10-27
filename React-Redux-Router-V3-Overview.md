# Generic React - Overview

This sections describes the various configuration options available to you. The configuration is contained in the file `linc.config.js`, which usually resides in `src/` in a React application.

## `config`

The top-level object containing the configuration. It may contains the following options.

### - `config.head`
#### - `config.head.helmet`

Use this to configure headers. Supports `react-helmet` at this time using the option `config.head.helmet`. 

*Example:*

```
import Helmet from 'react-helmet'

const config = {
    // ...
    head: {
        helmet: Helmet
    },
    // ...
}
```

### - `config.polyfills`

Contains a list of polyfills that should be loaded. The list is a string of comma-separated polyfill names.

*Example:*

```
const config = {
    // ...
    polyfills: 'default,fetch,Symbol,Symbol.iterator,Array.prototype.find',
    // ...
}
```

### - `config.redux`
#### - `config.redux.middleware`
#### - `config.redux.reducer`

Configure state management when handled by Redux. Supports the options `config.redux.reducer` to configure the root reducer and `config.redux.middleware` to configure the list of middleware you want to include. The latter is an array. Use it, for instance, if you want to include `redux-thunk` (thunk) in your project.

*Example:*

```
import reducer from `./reducers'
import thunk from `redux-thunk`

const config = {
    // ...
    redux: {
        reducer: reducer,
        middleware: [thunk]
    },
    // ...
}
```

### - `config.requestExtendedUserInfo`

Request extended user information (based on IP address of request) with information about user's location (estimated). Set to `true` if you want this information. Set to `false` or omit if you don't need it. Please note that not all profiles support this option.

*Example:*

```
const config = {
    // ...
    requestExtendedUserInfo: true,
    // ...
}
```

### - `config.root`

Describes the root of the application. In a sense, it mirrors `index.js`. 

*Example:*

```
const config = {
    // ...
    root: <App />,
    // ...
}
```

### - `config.router`
#### - `config.router.routes`

Configure the router by virtue of the option `config.router.routes`. At this time, we only support `react-router` version 3, but version 4 will follow soon.

*Example:*

```
import routes from './routes'

const config = {
    // ...
    router: {
        routes: routes
    },
    // ...
}
```
