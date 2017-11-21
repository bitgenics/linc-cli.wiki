# Generic React - How to  start

### `config.root`

The simplest starting point for working with Linc is from a clean `create-react-app` application. Such an application has no knowledge of routing and state (yet), so configuring it for use with Linc is straightforward. All you need to do is change the configuration file `linc.config.js` in the directory `src/` so that it knows where to find the "root" of the application. Here is an example:

```
import App from './App';

//Have any top level css or images? Import them here
import './index.css';

const config = {
  polyfills: 'default,fetch,Symbol,Symbol.iterator,Array.prototype.find',
  root: <App/>
};

export default config
```

At the top of the file, we import the application (or `App`) that was created by `create-react-app`. You will also need to import any style sheets (CSS files) that are imported in `src/index.js`. In the configuration object, we mention a couple of polyfills we want to import, and the most important option `root`. The configuration file takes over the role of the file `src/index.js`, which is why you have to include the relevant style sheets too. 

Test your app locally by running `linc build` then `linc serve`. This will enable you to view and test your app locally before deploying.

Next: [Routing](React-Redux-Router-v3-Routing)
