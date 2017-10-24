# Others 

```
import Helmet from 'react-helmet'

// Have any top level css or images? Import them here.
import 'bootstrap/dist/css/bootstrap.css'
import './index.css';

const config = {
    // ...
    polyfills: 'default,fetch,Symbol,Symbol.iterator,Array.prototype.find',
    requestExtendedUserInfo: true,
    head: {
        helmet: Helmet
    }
    // ...
};

export default config
```

There are a number of configuration options that we haven't discussed in any detail yet. As mentioned in the introduction, it's possible to use Helmet for the HTTP headers. Simply include the line `helmet: Helmet` in the `head` section. Don't forget to `import Helmet from 'react-helmet'` of course. 

It's possible to include CSS files inside the configuration file. These will become available to the application. In the example above, we include our own `index.css` and the stylesheet from Bootstrap. If you do this, make sure to install it in your project using `npm i bootstrap -S`. 

The configuration contains a section (basically a string) called `polyfills`. Polyfill is code that implements a feature in web browsers that do not support this feature. We've included a number of polyfills: `default`, `fetch`, `Symbol`, `Symbol.iterator`, `Array.prototype.find`. 

Some profiles support extended user information. This gives you an idea about the location of the user based on their IP address. This information is gathered on a "best guess" effort, and it may be somewhat inaccurate. Still, for some services this information can be useful. It can be turned on using `requestExtendedUserInfo: true`. The default is that no extended user information is provided.