## Foundry

**Foundry is a blazing fast, portable and modular toolkit for Ethereum application development written in Rust.**

Foundry consists of:

- **Forge**: Ethereum testing framework (like Truffle, Hardhat and DappTools).
- **Cast**: Swiss army knife for interacting with EVM smart contracts, sending transactions and getting chain data.
- **Anvil**: Local Ethereum node, akin to Ganache, Hardhat Network.
- **Chisel**: Fast, utilitarian, and verbose solidity REPL.

## Documentation

https://book.getfoundry.sh/

## Usage

### Build

```shell
$ forge build
```

### Test

```shell
$ forge test
```

### Format

```shell
$ forge fmt
```

### Gas Snapshots

```shell
$ forge snapshot
```

### Anvil

```shell
$ anvil
```

### Deploy

```shell
$ forge script script/Counter.s.sol:CounterScript --rpc-url <your_rpc_url> --private-key <your_private_key>
```
### Deploy using encrytpted key

```shell
$ forge script script/Counter.s.sol:CounterScript --rpc-url <your_rpc_url> --account <nameOfAccount> --sender <address>
```
### Deploy using encrytpted key using create

```shell
$ forge create src/HelloArchitect.sol:Architect --rpc-url <your_rpc_url> --account <nameOfAccount> --passwordfile <passwordfile>
```



### Cast
Enter private key here and password
```shell
$ cast wallet import nameofAccount --interactive
```

### Help

```shell
$ forge --help
$ anvil --help
$ cast --help
```
