# FHEVM Foundry Template

A Foundry-based template for developing Fully Homomorphic Encryption (FHE) enabled Solidity smart contracts using the
FHEVM protocol by Zama.

## Quick Start

### Prerequisites

- **Foundry**: [Installation guide](https://book.getfoundry.sh/getting-started/installation)

### Run the tests

```bash
git clone https://github.com/zama-ai/fhevm-foundry-template.git
cd fhevm-foundry-template
forge soldeer install
forge test
```

`forge soldeer install` installs the pinned packages into `dependencies/`, as `soldeer.lock` lists them:

| Package | Version | Imported as |
| --- | --- | --- |
| `@fhevm-forge` | 0.14.1 | `@fhevm/forge/` |
| `@fhevm-solidity` | 0.14.9 | `@fhevm/solidity/` |
| `@encrypted-types` | 0.0.4 | `encrypted-types/` |
| `forge-std` | 1.11.0 | `forge-std/` |

Each test inherits `TestFhevm` from `@fhevm/forge`, which runs the FHEVM protocol in the test itself: `encryptUint32`
encrypts an input for a contract and a user, and `decrypt` decrypts a value as a user.

---

> [!WARNING]
> 🚧 **Tests and scripts run only against the local FHEVM mock — never against Sepolia or any live FHEVM deployment.**
>
> `forge test` (and any script that depends on FHE decryption) relies on the in-test FHEVM stack of `@fhevm/forge` — test KMS and input signers, values kept in clear. That stack does not exist on a live network, so pointing tests or test-style scripts at Sepolia will fail:
>
> ```bash
> # ❌ FAIL — no mock host contracts on Sepolia
> forge test --rpc-url http://sepolia --broadcast
>
> # ❌ FAIL — encrypted state on a live network can't be decrypted in-process
> forge script script/SomeFHEScript.s.sol --rpc-url http://sepolia --broadcast
> ```
>
> To interact with a contract on Sepolia, deploy it (below) and interact through the [Zama SDK](https://github.com/zama-ai/sdk) from your dApp.

### Deploy to Sepolia Testnet

```bash
cp .env.example .env
# Edit .env with your deployer key and RPC URL

source .env
forge script script/DeployFHECounter.s.sol \
    --rpc-url $RPC_URL \
    --private-key $DEPLOYER_PRIVATE_KEY \
    --broadcast --verify
```

## Project Structure

```
fhevm-foundry-template/
├── src/                 # Smart contract source files
│   └── FHECounter.sol   # Example FHE counter contract
├── test/                # Test files
│   └── FHECounter.t.sol # Tests using @fhevm/forge
├── script/              # Deployment scripts
│   └── DeployFHECounter.s.sol
├── foundry.toml         # Foundry configuration and Soldeer dependencies
├── remappings.txt       # Import paths into dependencies/
└── soldeer.lock         # Pinned dependency versions
```

## Available Scripts

| Script                                     | Description              |
| ------------------------------------------ | ------------------------ |
| `forge soldeer install`                    | Install dependencies     |
| `forge build`                              | Compile all contracts    |
| `forge test -vvv`                          | Run all tests            |
| `forge test --match-test test_name -vvv`   | Run a single test        |
| `forge fmt`                                | Format code              |
| `forge fmt --check`                        | Check formatting         |

## Documentation

- [FHEVM Documentation](https://docs.zama.org/fhevm)
- [FHEVM Quick Start Tutorial](https://docs.zama.org/protocol/solidity-guides/getting-started/quick-start-tutorial)
- [@fhevm/forge](https://www.npmjs.com/package/@fhevm/forge)

## License

This project is licensed under the BSD-3-Clause-Clear License. See the [LICENSE](LICENSE) file for details.

## Support

- **GitHub Issues**: [Report bugs or request features](https://github.com/zama-ai/fhevm/issues)
- **Documentation**: [FHEVM Docs](https://docs.zama.org)
- **Community**: [Zama Discord](https://discord.gg/zama)
