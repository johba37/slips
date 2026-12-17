# SLIP-XXXX : Paths of post-quantum key pairs for coins

```
Number:  SLIP-XXXX
Title:   Paths of post-quantum key pairs for coins
Type:    Standard
Status:  Draft
Authors: Johann Barbie (@johba37)
Created: 2026-12-17
```

## Table of contents

* [Abstract](#abstract)
* [Motivation](#motivation)
* [Path structure](#path-structure)
  * [Coin type](#coin-type)
  * [Account](#account)
  * [Script type](#script-type)
  * [Scheme label](#scheme-label)
  * [Key pair labels](#key-pair-labels)
* [Restoring](#restoring)
* [Wallet identifier](#wallet-identifier)
* [Hybrid accounts](#hybrid-accounts)
* [Stateful schemes](#stateful-schemes)
* [Key pairs of applications](#key-pairs-of-applications)
* [Delegation and hardware wallets](#delegation-and-hardware-wallets)
* [Other derivations](#other-derivations)
* [Script types for Bitcoin](#script-types-for-bitcoin)
* [Security considerations](#security-considerations)
* [Test vectors](#test-vectors)
* [Design rationale](#design-rationale)
* [References](#references)

## Abstract

This document defines the paths at which wallets derive post-quantum key pairs for coins, using the key pair generation of [SLIP 27](https://github.com/satoshilabs/slips/blob/master/slip-0027.md) on [SLIP 21](https://github.com/satoshilabs/slips/blob/master/slip-0021.md) nodes. It does for SLIP 27 what [BIP 44](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki) does for [BIP 32](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki): one path grammar for all coins and all schemes, in which the specification of a coin only fills in its script types.

## Motivation

SLIP 27 defines how a key pair of a post-quantum scheme is generated from a SLIP 21 node, and leaves the path to the application. If every coin, or every scheme, chose its own path, a wallet would need one derivation per coin and scheme, and one recovery phrase would not give the same keys in two wallets. Each such derivation also needs its own support in the firmware of hardware wallets.

This document fixes the levels which all coins share: the specification, the coin, the account, the script type and the scheme. It also fixes how a restoring wallet discovers used keys and how a user recognizes the wallet. A device which implements it once supports every coin and every scheme in the SLIP 27 registry, including schemes added later.

## Path structure

Let *m* be the master node derived from the master secret as defined in SLIP 21. The input values of a key pair are derived at paths of the form:

```
m / "SLIP-XXXX" / <coin type> / <account> / <script type> / <scheme label> / <key pair labels> / <input labels>
```

In the terms of SLIP 27, the labels from `"SLIP-XXXX"` to `<script type>` are the context labels. The key pair labels depend on the kind of chain:

| Kind of chain | Key pair labels |
| --- | --- |
| UTXO-based | `<change> / <address index>` |
| Account-based | `<key index>` |

Integer labels are encoded as specified in SLIP 27, as the shortest decimal ASCII string.

Examples, where `"p2mr"` and `"native"` are illustrative script types:

```
m / "SLIP-XXXX" / "0" / "0" / "p2mr" / "SLH-DSA-SHAKE-128s" / "0" / "14" / "SK.seed"
m / "SLIP-XXXX" / "60" / "0" / "native" / "ML-DSA-44" / "0" / "seed"
```

### Coin type

The coin type is the [SLIP 44](https://github.com/satoshilabs/slips/blob/master/slip-0044.md) coin type without the hardened bit, as a decimal label. A node at this level determines all key pairs of the coin across all schemes and script types.

A coin type is the type of a chain, not of a scheme. A scheme which is used on several chains appears at the scheme level under each of them, and a new scheme on a chain does not receive a coin type of its own.

A coin's specification MAY use one coin type for a family of chains which share addresses and keys. For example, a specification for EVM chains can use coin type 60 for every EVM chain.

### Account

The account is a non-negative integer, as in BIP 44. Accounts are used in order starting from 0. A node at this level determines all key pairs of the account, so it can be given as a whole to another party, or to an application isolated on the device.

### Script type

The script type determines how addresses are formed from public keys, and therefore which scheme, or which fixed set of schemes, its key pairs use. It is placed below the account, as in [BIP 48](https://github.com/bitcoin/bips/blob/master/bip-0048.mediawiki) and [SLIP 25](https://github.com/satoshilabs/slips/blob/master/slip-0025.md), so that one account can hold addresses of several script types. Two parameter sets of one scheme are two script types, since they give different addresses.

The script type level is present on every chain, including account-based chains, where it identifies the kind of account. A coin with a single kind of account defines a single script type.

This document defines the script types of Bitcoin (see below). Every other coin defines its script types in its own specification, which states for each script type:

- its label, a short ASCII string which MUST NOT coincide with a scheme label in the SLIP 27 registry;
- the scheme or schemes its key pairs use;
- how an address is formed from the public keys;
- what counts as a used key pair, for the restore procedure below.

### Scheme label

The scheme label is the SLIP 27 scheme label. It is placed below the script type and above the key pair labels, as recommended in rationale 4 of SLIP 27: the scheme node is derived once per script type, and every key pair below it is enumerated without a further HMAC-SHA512 computation for the scheme.

### Key pair labels

On UTXO-based chains, `<change>` is 0 for receiving addresses and 1 for change addresses, and `<address index>` enumerates addresses from 0, both as in BIP 44.

On account-based chains, `<key index>` enumerates the keys of one account, script type and scheme from 0. On such a chain an address can outlive its key: the account replaces its key and keeps its address, for example when a key with a signature limit nears that limit, or after a restore when the number of signatures already made is unknown. The replacement key is the key at the next key index. A wallet MUST NOT use a new account for a replacement key, since the account determines the address.

A script type MAY form the address from the public keys at key index 0, for example where the address of a contract account is computed from its initial keys before the contract exists. The keys in use after a replacement are then read from the chain.

## Restoring

A wallet restoring from a backup discovers used key pairs as follows.

1. Accounts are scanned in order from 0. In each account, every script type which the wallet supports is tried. The scan stops at the first account in which no script type has a used key pair.
2. On UTXO-based chains, addresses are scanned with a gap limit of 20 on each of the two change chains, as in BIP 44.
3. On account-based chains, key indices are scanned in order from 0 until the first key pair which was never used. A replaced key pair counts as used. Where the address is formed from the keys at key index 0, the wallet forms the address first and then reads from the chain which key index is in use.

What counts as used is defined by the coin's specification for each script type.

If the scan finds nothing, the wallet SHOULD tell the user, and SHOULD mention that a mistyped passphrase, an unsupported script type or a different derivation can be the cause.

## Wallet identifier

After a restore, a wallet SHOULD display the 4-byte wallet identifier of SLIP 21 ([satoshilabs/slips#2114](https://github.com/satoshilabs/slips/pull/2114)), as 8 hexadecimal digits. It is one value for the master secret, whatever coins and schemes a wallet supports, so the user can compare it across wallets to detect a mistyped mnemonic or passphrase.

## Hybrid accounts

A script type whose addresses require signatures under several schemes, such as a classical and a post-quantum scheme, derives each post-quantum key pair at its own scheme label under the same script type, with the same key pair labels.

Its classical key pair stays at its BIP 32 path, for example the path of BIP 44 for the coin, as rationale 10 of SLIP 27 allows. Existing accounts which add a post-quantum key keep their address, and that address is determined by the BIP 32 key. The coin's specification names the BIP 32 path for each such script type.

## Stateful schemes

The input values of a stateful scheme (XMSS, XMSS<sup>MT</sup>, LMS) can be derived at these paths like any other, but the state cannot: a restored wallet does not know which one-time keys were used. A wallet MUST NOT sign with a stateful key pair derived at these paths after a restore, except to authorize the replacement of that key pair, unless it also restores the latest state.

A stateful key pair which a device generates with a random instance of its own cannot be restored from the backup, and its derivation is outside the scope of this document.

## Key pairs of applications

An application whose secret consists of key pairs used with a coin, for example the key pairs of a stealth address scheme, derives them below an account as a script type of its own, so that they are found and delegated together with the account. Any other application secret is derived under a first-level label of its own application, as SLIP 21 requires, or as an exported secret under SLIP 85 ([satoshilabs/slips#2127](https://github.com/satoshilabs/slips/pull/2127)) where it is meant to leave the device.

## Delegation and hardware wallets

A node at the coin type, account or script type level can be given to another party or to an application isolated on the device, which can then derive every key pair below it and none outside it. A device can equally keep the node and check that each requested path starts with a permitted prefix. The grammar allows both.

The derivation uses only HMAC-SHA512, which devices already implement for BIP 32 and SLIP 21. An operating system which isolates applications supports this document if it does one of the following for a permitted prefix such as `m / "SLIP-XXXX" / <coin type>`:

- it derives SLIP 21 nodes at any depth below the prefix and returns input values to the application; or
- it gives the application the whole 64-byte node at the prefix, from which the application derives the rest.

An operating system which gives applications only the key half of a SLIP 21 node, Key(N), does not support this document from within an application, since Key(N) does not determine the children of N. Permissions SHOULD be granted per coin type or per account, not per scheme, so that a scheme added to the registry later needs no new permission.

## Other derivations

Some wallets derive post-quantum key pairs by other methods, for example a separate [SLIP 10](https://github.com/satoshilabs/slips/blob/master/slip-0010.md) tree per scheme under a master key string of its own. Key pairs derived that way are not found by the restore procedure above. A wallet which supports such a derivation SHOULD also scan it when restoring, and SHOULD derive new key pairs as defined in this document.

## Script types for Bitcoin

To be written with Bitcoin developers. Candidates are P2MR ([BIP 360](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki)) with each post-quantum scheme which an opcode makes available, and SHRINCS once its key generation is in the SLIP 27 registry.

## Security considerations

On a family of chains which shares one coin type, the same key pairs and the same addresses exist on every chain of the family. A key replaced on one chain stays valid on every other chain of the family where the account was not updated. Where the address is formed from the keys at key index 0, those keys also control the address on every chain of the family where the account does not exist yet. A wallet which replaces a key because it may be exposed SHOULD therefore replace it on every chain of the family where the address holds or may receive funds, and SHOULD tell the user on which chains the old key is still valid.

A key pair with a signature limit can sign on every chain of the family. A wallet which counts signatures against the limit SHOULD count them across the family, not per chain.

## Test vectors

To be added once the number of this document is assigned, since the first label of every path is the number. An independent implementation of SLIP 21 and SLIP 27 which reproduces all 148 SLIP 27 test vectors, the SLIP 21 examples and the wallet identifier of satoshilabs/slips#2114 is available to generate them.

## Design rationale

### 1. Coin type before scheme

One node per coin covers every scheme, so a coin can be delegated as a whole and a scheme can be added without a second tree (rationales 1 and 4 of SLIP 27).

### 2. No coin type for a scheme

A new signature scheme on an existing chain does not make a new coin. When Bitcoin added Schnorr signatures with Taproot, its coin type remained 0. A coin type per scheme would also split one account of a chain into one tree per scheme, so that the account could not be delegated as one node.

### 3. Script type before scheme

The script type restricts the schemes, so a restoring wallet tries only the schemes of the script types it supports.

### 4. Key index on account-based chains

The address of an account is fixed by the account and its script type, while its key may change. Enumerating keys below the scheme keeps replacements inside the account, and a restoring wallet finds them by scanning one number.

### 5. Classical keys of hybrid accounts at their BIP 32 path

An existing address which adds a post-quantum key is determined by its BIP 32 key, so that key cannot move. Keeping new hybrid accounts at the same path gives one rule for both, and the SLIP 27 registry needs no rows for elliptic-curve schemes for this purpose.

### 6. One identifier for the wallet

A per-coin fingerprint can only be compared between wallets which support the same coin.

## References

* [BIP 32: Hierarchical Deterministic Wallets](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki)
* [BIP 44: Multi-Account Hierarchy for Deterministic Wallets](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki)
* [BIP 48: Multi-Script Hierarchy for Multi-Sig Wallets](https://github.com/bitcoin/bips/blob/master/bip-0048.mediawiki)
* [BIP 360: Pay-to-Merkle-Root (P2MR)](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki)
* [SLIP 10: Universal private key derivation from master private key](https://github.com/satoshilabs/slips/blob/master/slip-0010.md)
* [SLIP 21: Hierarchical derivation of secret keys](https://github.com/satoshilabs/slips/blob/master/slip-0021.md)
* [SLIP 25: Key derivation for CoinJoin accounts](https://github.com/satoshilabs/slips/blob/master/slip-0025.md)
* [SLIP 27: Hierarchical key generation without public derivation](https://github.com/satoshilabs/slips/blob/master/slip-0027.md)
* [SLIP 44: Registered coin types for BIP-0044](https://github.com/satoshilabs/slips/blob/master/slip-0044.md)
* Discussion: [satoshilabs/slips#2134](https://github.com/satoshilabs/slips/issues/2134)
