### Requirements
* git, python, node (0.12.2), npm, homebrew

### 1. Go-Ethereum

```shell
sudo apt-get install software-properties-common
sudo add-apt-repository -y ppa:ethereum/ethereum-qt
sudo add-apt-repository -y ppa:ethereum/ethereum
sudo add-apt-repository -y ppa:ethereum/ethereum-dev
sudo apt-get update
sudo apt-get install ethereum
```

### 2. Solc (cpp-ethereum)

```shell
sudo add-apt-repository ppa:ethereum/ethereum-qt
sudo add-apt-repository ppa:ethereum/ethereum
sudo add-apt-repository ppa:ethereum/ethereum-dev
sudo apt-get update
sudo apt-get install cpp-ethereum
```

### 3. PyEthereum

```shell
git clone https://github.com/ethereum/pyethereum/
cd pyethereum
python setup.py install
```

### 4. EtherTdd.py

```shell
git clone https://github.com/ethermarket/ethertdd.py.git
cd ethertdd.py
python setup.py install
```

### 5. Embark

```shell
npm install -g embark-framework grunt-cli
```

See the [Quick Guide](https://github.com/iurimatias/embark-framework/wiki/Quick-Guide)

### Original Instructions

[go-ethereum](https://github.com/ethereum/go-ethereum/wiki/Installation-Instructions-for-Ubuntu)

[cpp-ethereum](https://github.com/ethereum/cpp-ethereum/wiki/Installing-clients)

[PyEthereum](https://github.com/ethereum/pyethereum)

[EtherTdd.py](https://github.com/ethermarket/ethertdd.py#installation)