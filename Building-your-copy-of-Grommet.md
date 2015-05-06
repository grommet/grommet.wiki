  If you want to build Grommet in your local environment, execute the following commands:

  1. Install the Ruby scss-lint package:

    ```
    $ gem install scss_lint
    ```

  2. Clone Grommet repo:

    ```
    $ git clone https://github.com/HewlettPackard/grommet.git
    ```

  3. Create the NPM distribution:

    ```
    $ gulp dist
    ```

    After this step is completed, a **dist** folder will be created with content ready to be deployed in NPM.

  4. Create the Bower distribution:

    ```
    $ gulp dist-bower
    ```

    After this step is completed, a **dist-bower** folder will be created with content ready to be deployed in Bower, or to be used directly in the Browser. 

### Running Grommet Website

  If you want to run the Grommet website locally execute the following commands:

  1. Inside Grommet, access docs folder:

    ```
    $ cd docs
    ```

  2. Run the website using [Hot Module Replacement](http://webpack.github.io/docs/hot-module-replacement.html):

    ```
    $ gulp dev
    ```

    The above step will start a development server with generic Grommet styling, if you want to use the HPE style, run the following command instead:

    ```
    $ gulp dev-hpe
    ```

  3. Open [Grommet Website](http://localhost:8002/webpack-dev-server/)

    At this point, any modification in the website will trigger automatic reload in the browser so that you can easily validate your changes. This is very handy, isn't it?

  4. Build the website:

    ```
    $ gulp dist
    ```

    After this step is completed, a **docs/dist** folder will be created with the content ready to be deployed in an application server of your choice, or you can try to open **docs/dist/index.html** in your browser. 

### Running Grommet Tests

  The current tests are located inside the **test** folder and you can execute them by running the following command:

  ```
  $ gulp test
  ```

  This task will generate a code coverage report under **test/coverage.html**.

  Grommet team is looking forward to your contributions. As of this moment, we need extra help on writting unit tests. We believe one good way to start learning a new framework is by writing tests for it.
