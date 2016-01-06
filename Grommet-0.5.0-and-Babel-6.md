Babel is the JavaScript compiler used by Grommet applications to transform your JSX code into JavaScript code the browser understands. Recently, we also started using Babel to take advantage of ES2015 features.  In the previous version of Babel, version 5, React and ES2015 were included in the default package. Starting with the latest release of Babel, version 6, the core library has been modularized and enhanced to allow users to augment it with your specific configuration. Grommet 0.5.0 introduces the upgrade from Babel 5 to 6. You can read more about Babel changes here: http://babeljs.io/blog/2015/10/29/6.0.0/. 

The migration for existing Grommet applications requires changes, but thankfully the changes are easy. All you need to do is to create a new `.babelrc` file in the root of your project with the following content:

```json
{
  "presets": [ "es2015", "react" ],
  "plugins": [
    "transform-object-rest-spread"
  ]
}
```

`es2015` preset is only required if you are using ES2015 features. `transform-object-rest-spread` is only required if you are using the spread (`...`) operator.

If your `package.json` is making references to Babel 5, please make sure to update all your dependencies to Babel 6.