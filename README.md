# FHEVM Foundry Template

A Foundry template for Solidity contracts that use Fully Homomorphic Encryption (FHE) with the FHEVM protocol by Zama.

## Run the tests

You need [Foundry](https://www.getfoundry.sh/introduction/installation) (tested with 1.5.1).

```bash
git clone https://github.com/zama-ai/fhevm-foundry-template.git
cd fhevm-foundry-template
forge soldeer install
forge test
```

The tests use [`@fhevm/forge`](https://github.com/zama-ai/fhevm-forge): they run the FHEVM protocol inside the test,
with no network.

## Deploy to Sepolia

```bash
forge script script/DeployFHECounter.s.sol --rpc-url <SEPOLIA_RPC_URL> --broadcast --interactives 1
```

`--interactives 1` asks for the deployer's private key, so the key stays out of files and of the shell history.

Then interact with the contract from your dApp with the [Zama SDK](https://github.com/zama-ai/sdk).

## Documentation

- [FHEVM documentation](https://docs.zama.org/homepage)
- [Foundry quickstart](https://docs.zama.org/protocol/solidity-guides/foundry/quickstart)

## License

BSD-3-Clause-Clear. See [LICENSE](LICENSE).
