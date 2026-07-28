Grommet is using CircleCi to store secrets. We should rotate our secrets every 90 days.

Currently we have a CHROMATIC_PROJECT_TOKEN, GH_TOKEN, and an NPM_TOKEN stored as project level environment variables. We also have an SSH deploy key that connects to the Grommet GitHub repository. This guide will walk you through the steps for updating these keys.

## Chromatic

* Open the Chromatic app and go to project -> manage -> configure -> reset token
* Once you reset the token copy the value then delete the chromatic token in the environment variable section of CircleCi and create a new chromatic environment variable with the new value.

## NPM

* From the command line list your tokens `npm token list`
* Delete old tokens with `npm token delete <token-id>`
* Create a new granular access token from NPM’s site. Set the expiration time to 90 days. Follow the instructions here: https://docs.npmjs.com/creating-and-viewing-access-tokens#creating-granular-access-tokens-on-the-website
* Copy the token value
* Go to circle ci -> organization settings -> contexts -> grommet (for grommet-icons and grommet-theme-hpe this will be under the project settings instead of the org settings).
* Delete the old npm token environment variable and create a new one with the new value

## Github

* On Github login to the ‘grommetux’ account. Navigate to settings -> developer settings -> fine grained tokens
* Regenerate the `CircleCi release <project name>` token
* Set the token to expire in 90 days
* The token should have the ‘repo’ and ‘workflow’ scopes
* Copy the token value
* Go to the CircleCi application
* Navigate to environment variables under the grommet project
* Delete the GH_TOKEN
* Create a new token with name GH_TOKEN and copy the token value over

For grommet repo only
* The GH_TOKEN is not in Environemnt Variables in CircleCI instead it is stored in Organization Settings -> Contexts.
* This difference is necessary because the Grommet CircleCI environment variables are accessible to forks of the Grommet repo so that PRs made from forks can run chromatic. We don't want the other variables like the Github or NPM variables to be accessible to forks so we put them in the Context instead.

### Additional Notes:
Initially after reseting the key builds were failing on CircleCi. Then after a few days the release step starting working again.
If you look at the CircleCi release step, under the global config section the user name is being set to “Grommet Community Bot”. This is a separate account than the grommet account we updated the key on. Next time we rotate keys it may be worth looking into this step a little more to understand why it took multiple days before the key started working and why a different account name is being used.

## SSH key

* Go to the grommet repo -> settings -> deploy keys
* Delete the deploy key
* On CircleCi go to SSH keys for grommet
* Delete the SSH key and then generate a new one on CircleCi
* The new key should automatically show up in the SSH keys in the grommet repo on GitHub

### Additional Notes:
If needed a key can be generated from the command line. Access should be read-only and the passphrase should be empty. Instructions here:
* https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent
* https://circleci.com/docs/add-ssh-key/#steps