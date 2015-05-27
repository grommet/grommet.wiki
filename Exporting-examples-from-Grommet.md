The [examples](https://github.com/HewlettPackard/grommet/tree/master/examples) folder inside Grommet contains a set of useful apps that illustrate real-life usage of Grommet. It could work as an extension of the [Grommet Component Docs](http://grommet.usa.hp.com/docs/hpe/documentation/app) with more concrete examples.

While copy-and-paste the sample application folder to an external location is an optimal scenario, this is not possible because we have links to Grommet source files inside these examples that help with development and hot-reloading.

So, we have created an export task as part of the Grommet CLI that enables extracting a sample application from Grommet. The rest of this page will use the Tour app as an export example.

  1. Open the terminal, go to any location (probably your development workspace) and run:

    ```
      $ grommet export tour my-tour
    ```

    At this point a new `my-tour` folder will be created containing the Tour source code (including a sample Node.Js server).

  2. Access my-tour app and install NPM dependencies:

    ```
      $ cd my-tour
      $ npm install
      $ cd server
      $ npm install
    ```

  3. Start the backend server:

    ```
      $ cd my-tour/server
      $ node server.js
    ```

  4. Start the development server for the Tour app:

    ```
      $ cd my-tour
      $ gulp dev
    ```

Access the [Tour](http://localhost:8001/webpack-dev-server/) and you should be able to see the Login screen.

At this point, any Username and Password combination works, as long as Username is a valid email.
