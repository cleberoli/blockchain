# Blockchain

Code written while following the Udemy course *Blockchain A-Z: Learn How To Build Your First Blockchain*.

| Path | Contents |
|---|---|
| `blockchain` | Basic blockchain with a Flask API |
| `cryptocurrency` | "Olicoin", a cryptocurrency on top of the blockchain, with transactions |
| `smart_contracts` | `olicoins_ico.sol`, a Solidity contract for a simulated ICO |

## Running

Requires Python 3 and Flask. From the repository root:

```
python -m blockchain.app
python -m cryptocurrency.app
```

Main endpoints: `/mine_block`, `/get_chain` and `/is_valid`.

Study project, not meant for real use.
