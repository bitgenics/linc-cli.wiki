[Home](Generic-React)

# Generic React - Others 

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

There are a number of configuration options that we haven't discussed in any detail yet. 

### `config.head`
#### - `config.head.helmet` : `Helmet`

As mentioned in the introduction, it's possible to use Helmet for the HTTP headers. Simply include the line `helmet: Helmet` in the `head` section. Don't forget to `import Helmet from 'react-helmet'` of course. 

### Include stylesheets

It's possible to include CSS files inside the configuration file. These will become available to the application. In the example above, we include our own `index.css` and the stylesheet from Bootstrap. If you do this, make sure to install it in your project using `npm i bootstrap -S`. 

### Including polyfills

### `config.polyfills` : `string`

The configuration contains a section (basically a string) called `polyfills`. Polyfill is code that implements a feature in web browsers that do not support this feature. We've included a number of polyfills: `default`, `fetch`, `Symbol`, `Symbol.iterator`, `Array.prototype.find`. You can pass in the required polyfills in the form of a comma-separated list. The polyfill features are retrieved from the `polyfill.io` Content Delivery Network (CDN).

### Extended user information

### `config.requestExtendedUserInfo` : `boolean`

Some profiles support extended user information. This gives you an idea about the location of the user based on their IP address. This information is gathered on a "best guess" effort, and it may be somewhat inaccurate. Still, for some services this information can be useful. It can be turned on using `requestExtendedUserInfo: true`. The default is that no extended user information is provided. It is absolutely safe to turn on this feature, even if the profile doesn't support it. In that case, however, you won't get any extended user info.

If you do get extended user info, it will be passed in the HTML as a script tag (just like the state). It will look something like this (the actual information in this example is bogus): 

```<script>window.__USER_INFO__ = {"ip":"10.0.0.1","country_code":"","country_name":"","region_code":"","region_name":"","city":"","zip_code":"","time_zone":"","latitude":0,"longitude":0,"metro_code":0};</script>```

Next: [Overview](React-Redux-Router-V3-Overview)
