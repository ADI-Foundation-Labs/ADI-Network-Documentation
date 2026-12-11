---
description: Learn about the System Hooks
---

# System Hooks

System hooks are special functions that can be triggered by a call on a specific system address. The space for this special address is specified in the [bootloader](bootloader.md) configuration. A hook address has no contract code.

System hooks have two distinct use cases:

* Implementing precompiles like EVM. We currently support the following precompiles at their EVM addresses:
  * ecrecover (`0x01`)
  * sha256 (`0x02`)
  * ripemd-160 (`0x03`)
  * identity (`0x04`)
  * modexp (`0x05`)
  * ecadd (`0x06`)
  * ecmul (`0x07`)
  * ecpairing (`0x08`)
  * P256VERIFY (`0x100`, RIP-7212)
* Implementing system functions that a contract cannot do. Since protocol v0.31.2, the L1 Messenger (`0x8008`) and the L2 Base Token (`0x800A`) are Solidity contracts, and the hooks are at separate addresses:
  * L1 messenger system hook (`0x7001`)
  * Set bytecode on address hook (`0x7002`)
  * Base token mint hook (`0x7100`)
  * Contract deployer system hook (`0x8006`)

ADI Chain does not support the blake2f (`0x09`), KZG point evaluation (`0x0a`), and BLS12-381 (`0x0b`–`0x11`) precompiles.

Each hook accepts calls only from its allowed callers. For all other callers, the hook behaves like an empty account: the call succeeds and returns no data.

### L1 Messenger System Hook

The L1 messenger system hook (`0x7001`) records messages to L1. Only the L1 Messenger system contract (`0x8008`) can call it.

Users call `sendToL1(bytes)` on the L1 Messenger contract. The contract sends the caller address and the message to the hook, and the hook records the message using the system method.

### Base Token Mint Hook

The base token mint hook (`0x7100`) adds ADI to the balance of its caller. Only the L2 Base Token system contract (`0x800A`) can call it.

The v0.31.2 upgrade used this hook one time: it minted 2^127 − 1 ADI for the Base Token Holder (`0x10011`). Deposits and withdrawals do not mint or burn ADI. They move ADI out of and into the Base Token Holder.

The L2 Base Token contract implements `withdraw(address)` and `withdrawWithMessage(address,bytes)` for base token withdrawals. Before v0.31.2, a system hook at `0x800A` implemented these two methods.

### Set Bytecode on Address Hook

The set bytecode on address hook (`0x7002`) sets deployed EVM bytecode at an address. Only the Complex Upgrader (`0x800F`) and the contract deployer system hook (`0x8006`) can call it. It is used exclusively by protocol upgrade transactions approved through governance.

### Contract Deployer System Hook

The contract deployer system hook (`0x8006`) allows setting arbitrary deployed EVM bytecode at any address. Only the Complex Upgrader (`0x800F`) can call it. It is used exclusively by protocol upgrade transactions approved through governance.

To deploy a contract at a deterministic address, use the standard CREATE2 deployer at `0x4e59b44847b379578588920cA78FbF26c0B4956C`.
