---
description: Testnet core, bridge, and infrastructure contract addresses.
---

# Testnet Network Contracts

ADI Network AB Testnet (chain ID `99999`) settles on Ethereum Sepolia.

## L2 contracts

### Infrastructure

<table data-header-hidden><thead><tr><th width="360.13671875">Contract</th><th>Address</th></tr></thead><tbody><tr><td>Permit2</td><td><code>0x000000000022D473030F116dDEE9F6B43aC78BA3</code></td></tr><tr><td>EntryPoint v0.7</td><td><code>0x0000000071727De22E5E9d8BAf0edAc6f37da032</code></td></tr><tr><td>Deterministic Deployer (CREATE2)</td><td><code>0x4e59b44847b379578588920cA78FbF26c0B4956C</code></td></tr></tbody></table>

### System contracts

The L2 system contracts have the same addresses as on mainnet. See [Mainnet Network Contracts](network-contracts.md#system-contracts).

## L1 contracts (Ethereum Sepolia)

### System infrastructure

#### Core Contracts

<table><thead><tr><th width="359.74609375">Component</th><th>Address</th></tr></thead><tbody><tr><td>Base Token (ERC20)</td><td><code>0x2a98B46fe31BA8Be05ef1cE3D36e1f80Db04190D</code></td></tr><tr><td>Diamond Proxy</td><td><code>0xE75c67fa722e7508C457c18e7d6507AE8f666978</code></td></tr><tr><td>Dual Verifier</td><td><code>0x5463212BeB9276BfBED399d349c4C07AA969B97C</code></td></tr><tr><td>Multicall3</td><td><code>0xcA11bde05977b3631167028862bE2a173976CA11</code></td></tr><tr><td>Governance</td><td><code>0x807EaAF7684118e4E7Cb437a21289AB80a079fDB</code></td></tr><tr><td>Chain Admin</td><td><code>0x3249808Cb1B09a6487Af447Fd2d21f3c40230aF0</code></td></tr><tr><td>Proxy Admin</td><td><code>0x0122DEFdc675da689fEC23504bfFE479A8beBD32</code></td></tr><tr><td>Validator Timelock</td><td><code>0xCF280e00acEFB8E26011655FdF5e785CCD7A5e3A</code></td></tr><tr><td>Rollup DA Validator</td><td><code>0x357830E2a6f8Ac658280B6D56C06b89D28FA9aA6</code></td></tr></tbody></table>

#### Diamond Proxy Facets

<table><thead><tr><th width="359.74609375">Component</th><th>Address</th></tr></thead><tbody><tr><td>Admin Facet</td><td><code>0xa8Cf71e7FEf4f177A03D268Ad77F10c918d3F4B5</code></td></tr><tr><td>Committer Facet</td><td><code>0x1E7cFBec3b70779f81b1211f887Edc6E2626020c</code></td></tr><tr><td>Executor Facet</td><td><code>0x0fEc6fB57E7bCDe2Ace8f4e841e5098C328CD14C</code></td></tr><tr><td>Getters Facet</td><td><code>0x1493A8477A447DB03fE84A6F103f7AD2E5b05A8C</code></td></tr><tr><td>Mailbox Facet</td><td><code>0xC202b6c2cF7fcc2e4e618dc26b29B4e969469077</code></td></tr><tr><td>Migrator Facet</td><td><code>0x24cF76AE12E70452a441F0c08e14740788C1DD52</code></td></tr></tbody></table>

#### Bridge Contracts

<table><thead><tr><th width="359.96875">Component</th><th>Address</th></tr></thead><tbody><tr><td>ERC20 Bridge L1</td><td><code>0x9192c7f22f49b596D0FA1CC21Ff38A2291B12FC4</code></td></tr><tr><td>L1 Asset Router</td><td><code>0x5BA5B3a62745cD4eC5a59A22c988b2Dc2ae06573</code></td></tr><tr><td>L1 Nullifier</td><td><code>0x6e0A6EDf1d7a521628cc6f0BfaFC00b057eE4210</code></td></tr><tr><td>L1 Asset Tracker</td><td><code>0xFE575458E6A6072D3A0a735A94d5fDDF6631b10E</code></td></tr></tbody></table>

#### System Infrastructure

<table><thead><tr><th width="360.0078125">Component</th><th>Address</th></tr></thead><tbody><tr><td>Bridgehub Proxy</td><td><code>0xFd3cE61C65dDd1039e6e9e07FB6D6e16388d1cc7</code></td></tr><tr><td>Message Root Proxy</td><td><code>0xe920cc426e0792466f90B8F06bCE78b3A2013009</code></td></tr><tr><td>Chain Type Manager Proxy</td><td><code>0xde116909B4F17c268EcdA938c91d3c90D9fF03da</code></td></tr><tr><td>Native Token Vault</td><td><code>0x730B95660377e4e26871fC03fa830bB85C98A260</code></td></tr><tr><td>Bytecode Supplier</td><td><code>0x73CD4A65AA055aD832f998b3E57698fe16325d9F</code></td></tr><tr><td>Server Notifier</td><td><code>0x390cA34B64e107f33df27C0C175DbaB1ad2ABEa9</code></td></tr><tr><td>Chain Asset Handler</td><td><code>0x933FEa40A5e5d22B17816EBAD3dbac3c2690AE32</code></td></tr><tr><td>Chain Registration Sender</td><td><code>0x880CD376357eFAbEd65958c14bcbe382f178ac61</code></td></tr><tr><td>CTM Deployment Tracker</td><td><code>0xaA2AeAc7163D9C2F08505A27bEE4caAE2B8DF0F6</code></td></tr></tbody></table>
