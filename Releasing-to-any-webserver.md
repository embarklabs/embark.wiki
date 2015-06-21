### Building the DApp

To build your app:

```shell
embark build

```

This will build your app and make it available at ```dist/dapp```. You can easily upload or copy paste this folder to your webserver or app of choice.

### Releasing a DApp that uses the Tesnet

Once you have the [testnet chain configured](https://github.com/iurimatias/embark-framework/wiki/Deploying-to-the-testnet) in one of your environments (usually ```staging``` in ```config/blockchain.yml```, you can then easily deploy using:

```shell
embark blockchain staging
```

in one console, followed by

```shell
embark build staging
```

in another console. The final app will be available at the 'dist/dapp' folder