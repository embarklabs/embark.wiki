### Requirements
* git, g++

```shell
sudo apt-get install git build-essential g++
```

* NodeJS (node(4, 5, or 6), npm)
```shell
sudo apt-get install nodejs npm
```
_Recommended: Node v5_

If you wish you can use [Node Version Manager](https://github.com/creationix/nvm) instead of basic Apt-Get nodejs

### 1. Go-Ethereum

```shell
sudo apt-get install software-properties-common
sudo add-apt-repository -y ppa:ethereum/ethereum
sudo apt-get update
sudo apt-get install ethereum
```

### 2. Embark

```shell
npm install -g embark
```

See the [Quick Guide](https://github.com/iurimatias/embark-framework/wiki/Quick-Guide)

### 3. EthereumJs-TestRPC
_Recommended: @2.0.9_

```shell
npm install -g ethereumjs-testrpc@2.0.9
```

[EthereumJs-TestRPC github](https://github.com/ethereumjs/testrpc)

### 4. IPFS
* GO-IPFS

[GO-IPFS](https://github.com/ipfs/go-ipfs)

You will need to install GO and build IPFS locally to ensure it's using the latest features

Once installed and setup you will need to make sure the headers are setup properly for your app
```shell
ipfs config --json API.HTTPHeaders.Access-Control-Allow-Origin "[\"http://example.com\"]"
ipfs config --json API.HTTPHeaders.Access-Control-Allow-Credentials "[\"true\"]"
ipfs config --json API.HTTPHeaders.Access-Control-Allow-Methods "[\"PUT\", \"POST\", \"GET\"]"
```

You would want to launch it with: ```ipfs daemon --enable-pubsub-experiment```

-

* JSIPFS - As a Node.js Daemon _Uses port 5002 by default_

While it's not 100% on parity with GO-IPFS, it seems to work and supports orbit.
```shell
npm i -g ipfs
```

To launch you would need to use ```jsipfs``` instead ```ipfs```



### 5. Mocha

```shell
npm i --save mocha
```

### Original Instructions

[go-ethereum](https://github.com/ethereum/go-ethereum/wiki/Installation-Instructions-for-Ubuntu)
