A big part of Grommet v2 is its theming framework. There are a lot of things you can customize. This page aims to explain it all.

## Basics

To start creating a new theme, the recommended path is to pass it to the Grommet component.

```javascript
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

This is just an example of using the theme to replace the app font family. There are a couple of things you should know:

1) There is a [base](https://github.com/grommet/grommet/blob/master/src/js/themes/base.js) theme and the customizations you add will merge with it if you use the `deepMerge` function. As a result, you only need to pass what you need to change, not the entire theme object.
2) These changes will only affect the `children` of that Grommet component.

## Structure

The structure of the JSON object is divided into two parts: `global` and each component entry, for example:

```javascript
const myTheme = {
  global: {
    // changes here will affect more than one component at a time
  },
  anchor: {
    // changes here will affect Anchor component only
  },
  ...
};
```

## API

This section documents each of the theme entries so that you know what is possible to customize in each component. For simplicity sake, we will reduce the JSON notation to dot signs, so `global.animation.duration` will translate to:

```javascript
const myTheme = {
  global: {
    animation: {
      duration: '10s',
    },
  },
};
```

| Entry | Purpose | Type | Default Value | Affected Components
| :---  | :---  | :---  | :---  | :---  |
| `global.animation.duration` | Set duration for built-in animations | string | "1s" | [Box](https://v2.grommet.io/box)
| `global.animation.jiggle.duration` | A specific duration for the Jiggle animation | string | "0.1s" | [Box](https://v2.grommet.io/box)
| `global.borderSize.xsmall` | xsmall size of border | string | "1px" | [Box](https://v2.grommet.io/box), [FormField](https://v2.grommet.io/formfield)
| `global.borderSize.small` | small size of border | string | "2px" | [Box](https://v2.grommet.io/box), [FormField](https://v2.grommet.io/formfield)
| `global.borderSize.medium` | medium size of border | string | "4px" | [Box](https://v2.grommet.io/box), [FormField](https://v2.grommet.io/formfield)
| `global.borderSize.large` | large size of border | string | "12px" | [Box](https://v2.grommet.io/box), [FormField](https://v2.grommet.io/formfield)
| `global.borderSize.xlarge` | xlarge size of border | string | "24px" | [Box](https://v2.grommet.io/box), [FormField](https://v2.grommet.io/formfield)
| `global.breakpoints.small.value` | the breakpoint number to start treating the window as small | number | 768 | [Box](https://v2.grommet.io/box), [Button](https://v2.grommet.io/button), [Heading](https://v2.grommet.io/heading), [Grommet](https://v2.grommet.io/grommet), [Layer](https://v2.grommet.io/layer)
| `global.breakpoints.small.borderSize` | a possible override for `borderSize` in the small breakpoint | object | N/A | See `global.borderSize`
| `global.breakpoints.small.edgeSize` | a possible override for `edgeSize` in the small breakpoint | object | N/A | See `global.edgeSize`
| `global.breakpoints.small.size` | a possible override for `size` in the small breakpoint | object | N/A | See `global.size`
| `global.breakpoints.medium.value` | the breakpoint number to start treating the window as medium | number | 1536 | [Box](https://v2.grommet.io/box), [Button](https://v2.grommet.io/button), [Heading](https://v2.grommet.io/heading), [Grommet](https://v2.grommet.io/grommet), [Layer](https://v2.grommet.io/layer)
| `global.breakpoints.medium.borderSize` | a possible override for `borderSize` in the medium breakpoint | object | N/A | See `global.borderSize`
| `global.breakpoints.medium.edgeSize` | a possible override for `edgeSize` in the medium breakpoint | object | N/A | See `global.edgeSize`
| `global.breakpoints.medium.size` | a possible override for `size` in the medium breakpoint | object | N/A | See `global.size`
| `global.breakpoints.large.value` | the breakpoint number to start treating the window as large | number | 1537 | [Box](https://v2.grommet.io/box), [Button](https://v2.grommet.io/button), [Heading](https://v2.grommet.io/heading), [Grommet](https://v2.grommet.io/grommet), [Layer](https://v2.grommet.io/layer)
| `global.breakpoints.large.borderSize` | a possible override for `borderSize` in the large breakpoint | object | N/A | See `global.borderSize`
| `global.breakpoints.large.edgeSize` | a possible override for `edgeSize` in the large breakpoint | object | N/A | See `global.edgeSize`
| `global.breakpoints.large.size` | a possible override for `size` in the large breakpoint | object | N/A | See `global.size`
| `global.colors.active` | color used on active hover state | string | "rgba(221, 221, 221, 0.5)" | [Button](https://v2.grommet.io/button), [Calendar](https://v2.grommet.io/calendar), [Carousel](https://v2.grommet.io/carousel), [Video](https://v2.grommet.io/video)
| `global.colors.black` | shade of black | string | "#000000" | [Anchor](https://v2.grommet.io/anchor), [Button](https://v2.grommet.io/button), [CheckBox](https://v2.grommet.io/checkbox), [RadioButton](https://v2.grommet.io/radiobutton), [Tab](https://v2.grommet.io/tabs)
| `global.colors.border.light` | default border color for light mode | string | "rgba(0, 0, 0, 0.33)" | [Accordion](https://v2.grommet.io/accordion), [Box](https://v2.grommet.io/box), [DataTable](https://v2.grommet.io/datatable), [FormField](https://v2.grommet.io/formfield)
| `global.colors.border.dark` | default border color for dark mode | string | "rgba(255, 255, 255, 0.33)" | [Accordion](https://v2.grommet.io/accordion), [Box](https://v2.grommet.io/box), [DataTable](https://v2.grommet.io/datatable), [FormField](https://v2.grommet.io/formfield)
| `global.colors.brand` | the main brand color | string | "#7D4CDB" | [Button](https://v2.grommet.io/button), [Calendar](https://v2.grommet.io/calendar), [DataTable](https://v2.grommet.io/datatable), [Menu](https://v2.grommet.io/menu), [RangeSelector](https://v2.grommet.io/rangeselector)
| `global.colors.control.light` | default control color for light mode | string | "accent-1" | [AccordionPanel](https://v2.grommet.io/accordion), [Button](https://v2.grommet.io/button), [Calendar](https://v2.grommet.io/calendar), [Carousel](https://v2.grommet.io/carousel), [CheckBox](https://v2.grommet.io/checkbox), [Menu](https://v2.grommet.io/menu), [RadioButton](https://v2.grommet.io/radiobutton), [RangeInput](https://v2.grommet.io/rangeinput), [RangeSelector](https://v2.grommet.io/rangeselector), [Select](https://v2.grommet.io/select)
| `global.colors.control.dark` | default control color for dark mode | string | "brand" | [AccordionPanel](https://v2.grommet.io/accordion), [Button](https://v2.grommet.io/button), [Calendar](https://v2.grommet.io/calendar), [Carousel](https://v2.grommet.io/carousel), [CheckBox](https://v2.grommet.io/checkbox), [Menu](https://v2.grommet.io/menu), [RadioButton](https://v2.grommet.io/radiobutton), [RangeInput](https://v2.grommet.io/rangeinput), [RangeSelector](https://v2.grommet.io/rangeselector), [Select](https://v2.grommet.io/select)
| `global.colors.focus` | the color to be used when element is in focus | string | "#FD6FFF" | [Anchor](https://v2.grommet.io/anchor), [Box](https://v2.grommet.io/box), [Button](https://v2.grommet.io/button), [CheckBox](https://v2.grommet.io/checkbox), [RadioButton](https://v2.grommet.io/radiobutton), [RangeInput](https://v2.grommet.io/rangeinput), [TextArea](https://v2.grommet.io/textarea), [TextInput](https://v2.grommet.io/textinput)
| `global.colors.placeholder` | the text color of the input placeholder | string | "#AAAAAA" | [TextArea](https://v2.grommet.io/textarea), [TextInput](https://v2.grommet.io/textinput)
| `global.colors.text.light` | the default application text color for light mode | string | "#444444" | [Anchor](https://v2.grommet.io/anchor), [Drop](https://v2.grommet.io/drop), [Grommet](https://v2.grommet.io/grommet), [Layer](https://v2.grommet.io/layer)
| `global.colors.text.dark` | the default application text color for dark mode | string | "#f8f8f8" | [Anchor](https://v2.grommet.io/anchor), [Drop](https://v2.grommet.io/drop), [Grommet](https://v2.grommet.io/grommet), [Layer](https://v2.grommet.io/layer)
| `global.colors.white` | shade of white | string | "#FFFFFF" | [Anchor](https://v2.grommet.io/anchor), [Button](https://v2.grommet.io/button), [CheckBox](https://v2.grommet.io/checkbox), [RadioButton](https://v2.grommet.io/radiobutton), [Tab](https://v2.grommet.io/tabs)

## Accessing theme data outside Grommet components

You can access theme object outside of Grommet components with `import { defaultProps } from 'grommet'` and accessing defaultProps.theme

## More to come...




