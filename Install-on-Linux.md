### Requirements
Requirements: geth (1.5.8 or higher), node (6.9.1 or higher is recommended) and npm Optional: testrpc (3.0 or higher) if using the simulator or the test functionality. Further: depending on the dapp stack you choose: IPFS

* git, g++

```shell
sudo apt-get install git build-essential g++
```

* NodeJS (npm optional)
```shell
sudo apt-get install nodejs npm
```
_Recommended: Node v6.9.1+_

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
npm -g install embark
```

See the [Quick Guide](https://github.com/iurimatias/embark-framework/wiki/Quick-Guide)

### 3. EthereumJs-TestRPC

```shell
npm -g install ethereumjs-testrpc
```

[EthereumJs-TestRPC github](https://github.com/ethereumjs/testrpc)

### 4. IPFS
* GO-IPFS

[GO-IPFS](https://github.com/ipfs/go-ipfs)

You will need to install GO and build IPFS locally to ensure it's using the latest features
There is IPFS-Update that allows you to manage the version installed
[IPFS-Update](https://github.com/ipfs/ipfs-update)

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
