### Building Grommet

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
