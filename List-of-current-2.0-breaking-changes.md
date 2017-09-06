# Application-level changes

* Importing components:
 
  If you are using [babel-plugin-grommet](https://github.com/grommet/babel-plugin-grommet) you can safely do:

     `import { Button } from 'grommet';`

  Otherwise import the component from its folder:

     `import Button from 'grommet/components/button';`

* Dependencies

  If you are using `react-intl`, you will need to add a dependency for it. Grommet 2.0 does not include `react-intl`.

# Component-level changes

## App

  * App component has been renamed to Grommet
  * `inline` prop has been removed

## Box

  * `appCentered` has been removed
  * `colorIndex` has been replaced with `background`
  * `focusable` has been removed
  * `onClick` has been removed. Use Button instead.
  * `separator` has been replaced with `border`
  * `size` has been removed. Use `basis`.
  * `texture` has been replaced with `background`

## Button

  * The default button now does not include react-router capabilities, you need to use RoutedButton if you were using `Button` with path prop.

      ```javascript
        import { Button, RoutedButton } from 'grommet';
        
        <Button label='Box' href='/box' plain={true} />
        <RoutedButton label='Box' path='/box' plain={true} />
      ```

## Layer

  * `closer` has been removed. Now you should add your own close control in the body of the Layer.
  * `flush` has been removed. Layer now is always flushed.
  * `hidden` has been removed. Do not include Layer in your virtual DOM if you don't want it to show.
  * `peek` has been removed.
  * `onClose` has been renamed to `onEsc`. This callback will only be invoked if the user presses the escape key.

## Text Input

  * `placeHolder` has been replaced with `placeholder`

# Removed components

 * Article -> `<Box tag='article' />`
 * Card -> `<Box><img /><Heading /><Paragraph></Box>`
 * Footer -> `<Box tag='footer' direction='row' />`
 * Header -> `<Box tag='header' direction='row' />`
 * Hero -> `<Stack><Box><img /></Box><Box><Heading /></Box></Stack>`
 * Section -> `<Box tag='section' />`
 * Sidebar -> `<Box tag='aside' full='grow' basis='medium' />`
 * Value -> `<Text><strong /></Text>` with Box for layout
 * Headline -> `<Heading size='large' />`
 * Label -> `<Text />`
 * Quote -> `<Box><Text size='large' /></Box>`
 * Timestamp -> `<Text><FormattedTime /></Text>` using react-intl
 * Title -> `<Text size='large'><strong /></Text>`

# Removed utilities

 * Rest -> use fetch() directly