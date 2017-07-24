As you may know, Grommet core team is already working on the next major release, we are calling it `NEXT`. So you might be asking questions like: Why the change? What is going to break? When is it going to be released?

Well this wiki page aims to answer all these questions 😄 

## Motivation

The main goal of Grommet 2.0 is to **improve the Developer Experience** (DX). Grommet 1.X is around since October 2016 and we have received a lot of good feedback during these 9 months. We heard things like ["grommet looks like it will be such a great UI framework… just not there yet…"](https://twitter.com/mattapperson/status/878397909393436674) and ["grommet is difficult to customize"](https://blog.prototypr.io/grommet-12f0c5c1cfa7). So, based on the community feedback and our experience developing apps using Grommet, here is a compiled list of things that are painful today using Grommet:

### 1. Need special config to include style

One of the most common requests we receive is to help folks that are having a hard time including the SASS config for Webpack, specially because we currently use [inuitcss](https://github.com/inuitcss) and you need to configure webpack SASS loader to look inside `node_modules` for our style dependencies. This also make it harder to integrate with existing dev environments for React applications, to mention: [react-boilerplate](https://github.com/react-boilerplate/react-boilerplate), [create-react-app](https://github.com/facebookincubator/create-react-app). They often don't come with SASS support and you need to customize it to make Grommet work. We have created separate repos with reference implementation which helped but did not actually solve the problem (e.g. [grommet-react-app](https://github.com/grommet/grommet-react-app), [grommet-react-boilerplate](https://github.com/grommet/grommet-react-boilerplate)).

Given that, developers usually end up using the minified CSS which is difficult to customize. Not to mention the developers that gave up on even trying Grommet because they couldn't get it to work with their favorite dev environment 🙊.

### 2. Customizing styles for existing components requires SASS knowledge

After spending some time figuring out how to create a basic Grommet app, developers now need to know SASS in order to customize Grommet to match their brand. All the SASS variables are global and can be used pretty much anywhere in any component. This makes it really difficult to even add documentation for it. Another common request from the community is reference on ["How to customize Grommet?"](https://github.com/grommet/grommet/issues/704).

### 3. Styles for existing components are global

Currently all styles are imported in Grommet even if you are just using a handful set of components. There is a way that you can only import what you need but the Global nature of SASS makes really difficult to keep things self-contained.

### 4. Theming is done during build time

Customizing Grommet often means that you want to create a theme where you would replace the SASS variables to match your brand. If you want to run an application that has two themes running concurrently, you would have to basically create two different react apps. This limitation exists because the styles need to be compiled to CSS before it is used in the browser. Although uncommon, it is a possible use case that we don't easily support.

### 5. Some components have too much abstraction (e.g. Card, LoginForm) which makes customization even harder

LoginForm, for example, is definitely a useful component, but it has a lot of opinion inside it. This leads to the desire to customize things. Currently, the way we can customize it is through props, but doing so can lead to an overly complicated propTypes which will be hard to maintain and use.

### 6. Click handlers don't use Button or Anchor

Distribution, for example, has the `onClick` prop where the click handler is added directly to the DOM node. This means that we need custom code to make the container accessible. This custom code is added inside each component that supports onClick, which makes the code base unnecessarily bigger and complex.

### 7. Lack of tree-shaking support

Grommet 1.X does not provide the ability to easily remove components that are not being used. Our current recommendation is to import components using its full path `import Button from 'grommet/components/Button';`. Our community wants to import components using member styled imports `import { Anchor, Button} from 'grommet';`. Although this is supported today, it is not recommended since it will include everything inside `grommet` in your final build. The bundle size will be significantly bigger with this styled import.

### 8. Need for more sample applications and reference on how to properly use the components

[grommet.io](https://grommet.github.io) already has a lot of good documentation and reference implementation. But, we still believe we need a better approach to not only document the component properties, but, more importantly, show valid combinations of both properties within a component and component nesting.

## What is coming next?

We are excited to replace SASS with [styled-components](https://www.styled-components.com). Just by using it we are solving items 1 to 4. Styled-components are local by default, you can easily customize it with a `theme` object in the React context, or even as a prop in your component. Styled-components does not require any build tools like Webpack or RollUp. For basic theming capabilities you don't even need to know or use Styled-components. Here is how the code for a Button will look like in Grommet 2.0:

```javascript
import { Button, Grommet } from 'grommet';
<Grommet>
  <Button label='Add' onClick={() => {}} />
</Grommet>
```

The only requirement here is to import the components and have your module bundler process JS files with babel.

Compare that with:

```javascript
import 'grommet/vanilla/index.scss';
import App from 'grommet/components/App';
import Button from 'grommet/components/Button';

<App>
  <Button label='Add' onClick={() => {}} />
</App>
```

Here you need an additional loader to process `SASS` files.

Customizing themes is as easy as providing a JavaScript object.

```javascript
const hpeTheme = {
   button: {
    border: {
      radius: '0px',
    },
    colors: {
      accent: '#ff8d6d',
      secondary: 'rgba(51,51,51,0.6)',
    },
    extend: 'letter-spacing: 0.04167em;',
  },
};

import { Button, Grommet } from 'grommet';

<Grommet theme={hpeTheme}>
  <Button label='Add' onClick={() => {}} />
</Grommet>
```

Notice the `extend` property inside button object that allows you to augment the button with additional styling for your theme.

Compare that with:

**index.js**
```javascript
import 'index.scss';
import App from 'grommet/components/App';
import Button from 'grommet/components/Button';

<App>
  <Button label='Add' onClick={() => {}} />
</App>
```

**index.scss**

```scss
$button-accent-color: #ff8d6d;
$button-secondary-color: rgba(51,51,51,0.6);
$control-brand-color: #049371;
$border-radius: 0px;

.#{$grommet-namespace}button {
  letter-spacing: 0.04167em;
}
@import 'grommet/scss/grommet-core/index.scss';
```

You can see that there are a lot of conventions here to work around the global aspects of SASS. For example, we add `grommetux-` as a prefix to all our components. Similarly `$button` prefix for all the variables that are used inside Button styles.

Using styled-component just felt right.

You can actually see this code in action inside the `NEXT` [branch](https://github.com/grommet/grommet/tree/NEXT). Also, [next-sample](http://github.com/grommet/next-sample) is a sample app using this new architecture. We don't have a lot of components but it helps you to see what is coming.

## What is going to break?

We will be removing components that have too much abstraction, the list currently includes: Article, Card, Columns, Hero, LoginForm, Quote, Section, SocialShare, and Timestamp.

These components will either move to [grommet-addons](https://github.com/grommet/grommet-addons) or be available as a codepen template. This will fix the pain point number 5.

We will also remove all deprecated props, if you are already using 1.5.0 and you don't see any deprecated warning you are in good shape. There will be more deprecated props coming soon. For example, we will deprecate `onClick` for most of our components. The recommendation is to wrap the clickable element in a Grommet Button or Anchor. We will add documentation about that when we release 2.0.

To have a better support for tree-shaking we will refactor the exports. Now every component has its folder and we support styled-import without impacting the bundle size. You just need to use the [babel-plugin-grommet](https://github.com/grommet/babel-plugin-grommet). This fixes pain point number 7.

From 

```javascript
import Button from 'grommet/components/Button';
```

to

```javascript
import { Button } from 'grommet';
// or
import Button from 'grommet/components/button';
```

FYI, our new build and package.json has support for `module` entry where we don't convert `es6` to commonjs modules. This is supposed to have a better support for tree shaking feature in module bundlers. You don't have to bother about it because it is good to know that Grommet 2.0 will be ready for tree shaking.

Apart from that we don't foresee any more breaking changes. We are expecting the transition to be very smooth. And to fix pain point number 8 we will be using codepen even more in the new documentation for Grommet 2.0, stay tuned 😄. 

## When?

Good news! The work is already started, we have around 60 cards published in our [Waffle board](https://waffle.io/grommet/grommet?label=2.0). You can track progress of what is missing. We don't have a fixed date yet, but we are expecting to have an alpha version out in the next month or so.

You can use Grommet NEXT today if you want, but the component set is very limited and we are still testing things out. To use it change your package.json to point to the [`NEXT-stable` branch](https://github.com/grommet/next-sample/blob/master/package.json#L20):

```
{
   "grommet": "https://github.com/grommet/grommet/tarball/NEXT-stable",
}
```

