# Application-level changes

* Importing components:
 
  If you are using [babel-plugin-grommet](https://github.com/grommet/babel-plugin-grommet) you can safely do:

     `import { Button } from 'grommet';`

  Otherwise import the component from its folder:

     `import Button from 'grommet/components/button';`

# Component-level changes

## App

  * App component has been renamed to Grommet
  * `inline` prop has been removed

## Button

  * The default button now does not include react-router capabilities, you need to use RoutedButton if you were using `Button` with path prop.

      ```javascript
        import { Button, RoutedButton } from 'grommet';
        
        <Button label='Box' href='/box' plain={true} />
        <RoutedButton label='Box' path='/box' plain={true} />
      ```


