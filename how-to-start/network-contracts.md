---
description: Mainnet core, bridge, and infrastructure contract addresses.
---

# Mainnet Network Contracts

## L2 contracts

### Tokens

<table><thead><tr><th width="359.5859375">Contract</th><th>Address</th></tr></thead><tbody><tr><td>DDSC</td><td><code>0x1211f0cfe66739433c1330e21f4951B80E813479</code></td></tr><tr><td>USDC.e</td><td><code>0x9cb8142aEBBcdc60AF7c97Af897A67A8f3CA71C2</code></td></tr><tr><td>WADI</td><td><code>0xBa7A1DA3d3C9F9bE5A1A56d25014932C9166D09C</code></td></tr></tbody></table>

### Infrastructure

<table data-header-hidden><thead><tr><th width="360.13671875">Contract</th><th>Address</th></tr></thead><tbody><tr><td>Permit2</td><td><code>0x000000000022D473030F116dDEE9F6B43aC78BA3</code></td></tr><tr><td>EntryPoint v0.7</td><td><code>0x0000000071727De22E5E9d8BAf0edAc6f37da032</code></td></tr><tr><td>Deterministic Deployer (CREATE2)</td><td><code>0x4e59b44847b379578588920cA78FbF26c0B4956C</code></td></tr></tbody></table>

### System contracts

The L2 system contracts have the same addresses on mainnet and testnet.

<table><thead><tr><th width="360.13671875">Contract</th><th>Address</th></tr></thead><tbody><tr><td>L1 Messenger</td><td><code>0x0000000000000000000000000000000000008008</code></td></tr><tr><td>L2 Base Token</td><td><code>0x000000000000000000000000000000000000800A</code></td></tr><tr><td>L2 Bridgehub</td><td><code>0x0000000000000000000000000000000000010002</code></td></tr><tr><td>L2 Asset Router</td><td><code>0x0000000000000000000000000000000000010003</code></td></tr><tr><td>L2 Native Token Vault</td><td><code>0x0000000000000000000000000000000000010004</code></td></tr><tr><td>L2 Message Root</td><td><code>0x0000000000000000000000000000000000010005</code></td></tr><tr><td>L2 Asset Tracker</td><td><code>0x000000000000000000000000000000000001000f</code></td></tr><tr><td>Base Token Holder</td><td><code>0x0000000000000000000000000000000000010011</code></td></tr></tbody></table>

## L1 contracts (Ethereum mainnet)

### System infrastructure

#### Core Contracts

<table><thead><tr><th width="359.74609375">Component</th><th>Address</th></tr></thead><tbody><tr><td>Base Token (ERC20)</td><td><code>0x8B1484d57abBE239bB280661377363b03c89CaEa</code></td></tr><tr><td>Diamond Proxy</td><td><code>0x0583Ef2B6416cb7B287406438B940E4d99680C5B</code></td></tr><tr><td>Dual Verifier</td><td><code>0x05227Dfdd340A4B5Ea7689C15D6a44844AA22961</code></td></tr><tr><td>Multicall3</td><td><code>0xcA11bde05977b3631167028862bE2a173976CA11</code></td></tr><tr><td>Governance</td><td><code>0x8253F33026c49A430963FE3991441c02175bda95</code></td></tr><tr><td>Chain Admin</td><td><code>0x0a8a2473cc5731575a94f58F470851Bc6695B5B8</code></td></tr><tr><td>Proxy Admin</td><td><code>0x8140aBB60c9AfB5241D90af948Cfa7644b2D3217</code></td></tr><tr><td>Validator Timelock</td><td><code>0xE28cAc160C2a79dFA1fbd2169AC5fa5d061cf186</code></td></tr><tr><td>Rollup DA Validator</td><td><code>0xFB630a206E6D7485cB9DFa929859E1a977F0a211</code></td></tr></tbody></table>

#### Diamond Proxy Facets

<table><thead><tr><th width="359.74609375">Component</th><th>Address</th></tr></thead><tbody><tr><td>Admin Facet</td><td><code>0xe699ecCF853Acc0e79a84321Ecb006789C4031E8</code></td></tr><tr><td>Committer Facet</td><td><code>0xc0A54d061ee511450322409687Ed3d05B0025a30</code></td></tr><tr><td>Executor Facet</td><td><code>0x4a9c94197830c744F220672668568407d9179339</code></td></tr><tr><td>Getters Facet</td><td><code>0x69458aB7C35Efb475c0eEb12099B64fE3ec88F55</code></td></tr><tr><td>Mailbox Facet</td><td><code>0xAC91beeE1B98aA379f922ceF71B36c89f2667F1f</code></td></tr><tr><td>Migrator Facet</td><td><code>0x7488D23ae57581b6e79129CD66AF19bC92635fcC</code></td></tr></tbody></table>

#### Bridge Contracts

<table><thead><tr><th width="359.96875">Component</th><th>Address</th></tr></thead><tbody><tr><td>ERC20 Bridge L1</td><td><code>0x0057Ec1859EF305AA91bc6C3Efc53eb9BE9d1Aa1</code></td></tr><tr><td>L1 Asset Router</td><td><code>0xf25227EFAD2046d19777A4CA540b5C016Df7fe7A</code></td></tr><tr><td>L1 Nullifier</td><td><code>0x5E5a72077dFB354Dfe61200b8f31fa491F9B9Cea</code></td></tr><tr><td>L1 Asset Tracker</td><td><code>0x30772842503C6aBE16A25C80659D7F43A53a5e9c</code></td></tr></tbody></table>

#### System Infrastructure

<table><thead><tr><th width="360.0078125">Component</th><th>Address</th></tr></thead><tbody><tr><td>Bridgehub Proxy</td><td><code>0x7a38c18a229Ef8a0AE7104Ba272A46280f2d59Cb</code></td></tr><tr><td>Message Root Proxy</td><td><code>0x783e8Cb57366888F84d815fd53c3aeE99b2d6d37</code></td></tr><tr><td>Chain Type Manager Proxy</td><td><code>0x08A1D2962fC29AA46e869A1E7561112cc1026EfA</code></td></tr><tr><td>Native Token Vault</td><td><code>0x0A0F8912162Ff83A036883dbaDA42efF647a3065</code></td></tr><tr><td>Bytecode Supplier</td><td><code>0x31926DDa7084130eB9A3f06a8AdC74516F954e49</code></td></tr><tr><td>Server Notifier</td><td><code>0xd477bd7f14F9A26ebd51827EFB1d40a41f71b70C</code></td></tr><tr><td>Chain Asset Handler</td><td><code>0x924E0145347243a94C5C69e372Ca52c77f8e6CF1</code></td></tr><tr><td>Chain Registration Sender</td><td><code>0x513182dEA2E2cC9F9d42B023c3c26f792C22861d</code></td></tr><tr><td>CTM Deployment Tracker</td><td><code>0xaCD4a320f8a45abE71756B85DF519201d041EA5f</code></td></tr></tbody></table>

