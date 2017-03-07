Upgrading Deployer is (normally) a very simple process which simply requires running a few commands.
However, please ensure you read the release notes for each specific release in case there are any special instructions!

You will be notified with a prompt, as below, when there is an update available.

![Update Available](https://www.phpdeployment.org/screenshots/updates.png)

## Grab the code and update

> **WARNING**
> You should make sure that there are no deployments currently in progress before attempting to update otherwise the deployment may fail.

1. Get the latest code

 ```shell
 $ git fetch --all
 $ git checkout <latest release>
 ```

 Please see the [latest release](https://github.com/REBELinBLUE/deployer/releases/latest) for the latest version.

2. Update the  **dependencies**

 ```shell
 $ composer install -o --no-dev
 $ npm install --production
 ```

3. Run the updater

 ```shell
 $ php artisan app:update
 ```