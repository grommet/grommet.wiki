A big part of Grommet v2 is its theming framework. There are a lot of things you can customize. This page aims to explain it all.

## Basics

To start creating a new theme, the recommended path is to pass it to the Grommet component.

```
import { Grommet } from 'grommet';

const myTheme = {
  global: {
    font: {
      family: 'Roboto',
    },
  },
};

<Grommet theme={myTheme}>
  ...
</Grommet>
```

This is just an example of using the theme to replace the app font family. There are couple of things you should know:

1) There is a [base](https://github.com/grommet/grommet/blob/NEXT/src/js/themes/base.js) theme and the customizations you add will merge with it. As a result, you only need to pass what you need to change, not the entire theme object.
2) These changes will only affect the `children` of that Grommet component.

## More to come ....