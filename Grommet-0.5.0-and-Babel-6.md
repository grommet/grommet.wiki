Babel is a Javascript compiler and we are using it to transform our JSX code into something the browser will understand. Recently, we are also using Babel to take advantage of ES2015 features. In Babel 5, React and ES2015 were included in the default package. Starting from Babel 6, the core library has been reduced and you can augment it with your specific configuration (modularization). Grommet 0.5.0 will introduce an upgrade from Babel 5 to 6. You can read more about Babel changes here: http://babeljs.io/blog/2015/10/29/6.0.0/. 

Luckily, the migration for existing Grommet applications is easy. All you need to do is to create a new `.babelrc` file in the root of your project with the following content:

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