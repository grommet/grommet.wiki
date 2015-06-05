Inside `examples/server` folder we provide a sample Node.Js server which can be used as a reference implementation of some back-end operations required for Grommet to function properly. This same server is used to host the [Grommet.io](http://grommet.io/) website.

Assuming you have Grommet successfully built locally, you can use this server to test your local project. This can be useful in your integration tests before sending contributions back to us. If you haven't built Grommet yet, please refer to [Grommet Build Wiki](https://github.com/HewlettPackard/grommet/wiki/Building-Grommet) first.

As of now, the server provides the following apps:
  * **/docs**: the main Grommet Website
  * **/rest**: the rest APIs required for some of the Grommet components (e.g. Login)
  * **/medium-app:**: a more complete tour around Grommet components and patterns
  * **/cto-app-tuner**: a sample app used to introduce Grommet to the community
  * **/hello-world**: a very simple Hello World application

Before serving these applications you need to prepare them for production (`gulp dist`). The default route for this sample server is `/docs`. So, run the following commands to have the server running in your local environment:

  1. Distribute the apps:
  
    ```
    $ cd docs
    $ gulp dist
    $ cd ../examples/medium-app
    $ gulp dist
    $ cd ../cto-app-tuner
    $ gulp dist 
    ```

  2. Install NPM dependencies for the server:

    ```
    $ cd grommet/examples/server
    $ npm install
    ```

  3. Start the server:
  
    ```
    $ cd grommet/examples/server
    $ node server
    ```

  4. Test the apps:

    * http://localhost:8000/docs/
    * http://localhost:8000/medium-app/
    * http://localhost:8000/cto-app-tuner/
    * http://localhost:8000/hello-world/