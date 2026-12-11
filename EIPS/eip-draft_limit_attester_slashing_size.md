---
title: Limit Attester Slashing Size
description: Caps the attesting indices of each attestation in an attester slashing so one forged signature cannot slash many validators
author: Nico Flaig (@nflaig), Enrico Del Fante (@tbenr), Potuz (@potuz)
discussions-to: <URL>
status: Draft
type: Informational
created: 2026-12-11
---

## Abstract

This EIP limits the size of the attester slashings that nodes accept. A node treats a beacon block as invalid if it contains an attester slashing in which either attestation lists more than 512 attesting indices, and it does not propagate, store, include or apply such a slashing received outside a block. The state transition function and all data structures are unchanged, so the limit is a soft fork that node software enforces by default. It bounds the number of validators that a single forged aggregate signature can slash.

## Motivation

An attester slashing proves that validators signed two conflicting attestations. The proof consists of two indexed attestations, each with a list of validator indices and one Boneh-Lynn-Shacham (BLS) aggregate signature that is verified against the aggregate of the public keys of the listed validators. Every validator that appears in both lists is slashed. Since [EIP-7549](./eip-7549.md), an indexed attestation can list up to `MAX_VALIDATORS_PER_COMMITTEE * MAX_COMMITTEES_PER_SLOT` (131,072) validators, and a block can contain one attester slashing.

The effort needed to forge such a proof does not grow with the number of validators it names. Honest validators publish their attestations, and anyone can aggregate the signatures of a chosen set of them. One further signature that verifies under the aggregate public key of that set, on an attestation that conflicts with the published one, completes a proof that slashes the whole set.

A weakening of BLS signatures, whether through cryptanalytic progress or a quantum computer, would therefore endanger a large part of the validator set long before forging signatures becomes cheap. An adversary able to afford a single forgery could slash up to 131,072 honest validators with it, and as many again with each further one.

The effect of a mass slashing is immediate and cannot be undone without intervention outside the protocol. Slashed validators no longer count towards justification and finalization, are forced to exit, and lose part of their balance at once. They later lose a further share that grows with the total stake slashed in the surrounding 8,192 epochs and reaches their entire balance when that total is one third of all stake. An attester slashing received over gossip additionally removes the validators it slashes from the fork choice before any block includes it.

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174).

This specification refers to the following definitions of the consensus specifications: the containers [`AttesterSlashing`](https://github.com/ethereum/consensus-specs/blob/dbc6c68e3607c217009fcec8ef56db3461978ff7/specs/phase0/beacon-chain.md#attesterslashing), [`IndexedAttestation`](https://github.com/ethereum/consensus-specs/blob/dbc6c68e3607c217009fcec8ef56db3461978ff7/specs/phase0/beacon-chain.md#indexedattestation) and [`BeaconBlock`](https://github.com/ethereum/consensus-specs/blob/dbc6c68e3607c217009fcec8ef56db3461978ff7/specs/phase0/beacon-chain.md#beaconblock), the function [`compute_epoch_at_slot`](https://github.com/ethereum/consensus-specs/blob/dbc6c68e3607c217009fcec8ef56db3461978ff7/specs/phase0/beacon-chain.md#compute_epoch_at_slot), the fork choice handlers [`on_block`](https://github.com/ethereum/consensus-specs/blob/dbc6c68e3607c217009fcec8ef56db3461978ff7/specs/phase0/fork-choice.md#on_block) and [`on_attester_slashing`](https://github.com/ethereum/consensus-specs/blob/dbc6c68e3607c217009fcec8ef56db3461978ff7/specs/phase0/fork-choice.md#on_attester_slashing), and the gossip topics [`beacon_block`](https://github.com/ethereum/consensus-specs/blob/dbc6c68e3607c217009fcec8ef56db3461978ff7/specs/phase0/p2p-interface.md#beacon_block) and [`attester_slashing`](https://github.com/ethereum/consensus-specs/blob/dbc6c68e3607c217009fcec8ef56db3461978ff7/specs/phase0/p2p-interface.md#attester_slashing). The requirements below apply to a node that implements this EIP.

### Constants

This EIP introduces one constant, the maximum number of attesting indices in each of the two attestations of an attester slashing.

| Name                            | Value          |
| ------------------------------- | -------------- |
| `MAX_ATTESTER_SLASHING_INDICES` | `2**9` (= 512) |

### Limit

An attester slashing is within the limit if `is_attester_slashing_within_limit` returns `True`, and is called oversized otherwise. A block is within the limit if `is_block_within_attester_slashing_limit` returns `True`.

```python
def is_attester_slashing_within_limit(attester_slashing: AttesterSlashing) -> bool:
    attestation_1 = attester_slashing.attestation_1
    attestation_2 = attester_slashing.attestation_2
    return (
        len(attestation_1.attesting_indices) <= MAX_ATTESTER_SLASHING_INDICES
        and len(attestation_2.attesting_indices) <= MAX_ATTESTER_SLASHING_INDICES
    )


def is_block_within_attester_slashing_limit(block: BeaconBlock) -> bool:
    return all(
        is_attester_slashing_within_limit(attester_slashing)
        for attester_slashing in block.body.attester_slashings
    )
```

### Activation

The limit takes effect at the epoch in which the network upgrade that includes this EIP activates, referred to as the activation epoch. A block is subject to the limit if `compute_epoch_at_slot(block.slot)` is greater than or equal to the activation epoch. An attester slashing received outside a block is subject to the limit if the current epoch is greater than or equal to the activation epoch.

A block from an earlier epoch is never subject to the limit, regardless of when a node processes it. The attester slashings contained in such a block are handled as they were before this EIP.

### Blocks

A node MUST treat a block that is subject to the limit and not within it as invalid, however the block was obtained. In particular, the following rules apply.

- `on_block` MUST fail for the block, so that neither the block nor any of its descendants becomes part of the node's view of the chain.
- On the `beacon_block` topic, the validation result for the block MUST be `REJECT`.
- A node MUST NOT include an oversized attester slashing in a block it produces, if that block is subject to the limit.

This EIP places no requirement on blocks that a node stores without importing them through `on_block`, such as blocks backfilled behind a trusted checkpoint. Whether a peer is penalized for serving a block that exceeds the limit in response to a request is left to the implementation.

### Attester Slashings Outside Blocks

The following rules apply to an oversized attester slashing that is subject to the limit and that a node received by any means other than inside a block.

- On the `attester_slashing` topic, the validation result MUST be `IGNORE`. This condition takes precedence over every other condition of the topic.
- The node MUST NOT run `on_attester_slashing` for it.
- The node MUST NOT broadcast it and MUST NOT store it for later inclusion in a block.

### Slashing Detection

An oversized attester slashing cannot be included in a block that is subject to the limit. Software that assembles attester slashings SHOULD therefore build each one from attestations that keep it within the limit whenever such attestations are available, for example attestations of a single validator or aggregates of a single committee.

### Configuration

Enforcement of this specification MUST be enabled by default. An implementation SHOULD offer a configuration option that disables enforcement, and a node with enforcement disabled behaves as if it did not implement this EIP.

## Rationale

### Limit Value

The limit has to be small enough that forging slashings does not scale, and large enough that genuine offenses can still be processed in time and proven with the attestations that nodes commonly hold. With one attester slashing per block, 512 validators can be slashed per slot, which is 3,686,400 per day. A validator stays slashable until its withdrawable epoch, which is at least `MIN_VALIDATOR_WITHDRAWABILITY_DELAY` (256 epochs, about 27 hours) after its exit epoch, and slashing `2**20` validators takes 2,048 slots, which is under 7 hours.

512 is also the size of a committee at `2**20` active validators, because the validators of an epoch are divided among `SLOTS_PER_EPOCH * MAX_COMMITTEES_PER_SLOT` (2,048) committees. Up to that size of the validator set, the attestations that nodes exchange over gossip, which are signed by a single validator or by members of a single committee, fit within the limit.

None of the 573 attester slashings included in mainnet blocks up to slot 15,850,015 slashed more than two validators. The capacity of 512 validators per slashing is not needed for the offenses seen in practice. It exists for a coordinated attack by a large share of the stake.

### Alternative Limits

A limit of zero, which rejects every attester slashing, would remove the forgery risk completely. It would also suspend the penalty for every equivocation, including the accidental ones that make up the slashings seen so far, until node operators lift the rule. In addition, every ordinary slashing included by a proposer that does not enforce the rule would separate enforcing from non-enforcing nodes.

A limit of one validator per slashing keeps the penalty for isolated offenses but makes a large attack impractical to punish in protocol. Slashing one third of `2**20` validators would take 349,526 slots, more than 48 days, compared to 683 slots, under 3 hours, with a limit of 512.

### Limit on List Length

Only validators present in both lists are slashed, so limiting the size of the intersection would bound the damage of a forgery equally. The limit is placed on each list instead because it can be checked from two lengths before any other work is done, and because it also bounds the size of the slashing and the public key aggregation needed to verify it. The price is that a proof built from a larger aggregate is refused even when it slashes a single validator, which is why slashing detection software is asked to prefer small attestations.

### Block Invalidity

Declining to gossip or include oversized slashings would not be enough, because a proposer that does not follow the rule, or an adversary that proposes a block itself, could still include one. Making the block invalid means that an oversized slashing only takes effect if a majority of the stake builds on it. Because the state transition function and the containers are unchanged, nodes that do not implement the limit keep following the chain, and the limit can later be changed or removed without any migration.

### Gossip Validation Results

An oversized attester slashing on the `attester_slashing` topic is ignored without penalty, because it is a valid message for a node that does not enforce the limit and its sender can be honest. A block that exceeds the limit is rejected, the result used for every other invalid block, so that it is not propagated further and peers that keep relaying blocks the node cannot import lose standing.

### Proposer Slashings

Proposer slashings are not limited. Each one is verified against the public key of a single validator and slashes only that validator, so a forger already needs one forgery per validator.

### Activation Epoch

Enforcement starts at an epoch shared by all nodes and not at the time a node is upgraded, so that the set of valid blocks changes for all enforcing nodes at the same slot. Blocks from before that epoch are exempt because the chain already contains attester slashings above the limit, and nodes still have to be able to process those blocks.

## Backwards Compatibility

This EIP narrows the set of valid blocks and changes neither the state transition function nor any data structure. A block that satisfies the limit is valid for every node, so nodes that do not enforce the limit follow the chain built by those that do, as long as the latter hold a majority of the stake. If a block with an oversized attester slashing is nevertheless adopted by a majority, enforcing nodes cannot follow that chain until enforcement is disabled.

Blocks from before the activation epoch are not affected. Mainnet blocks up to slot 15,850,015 contain 36 oversized attester slashings, the first of them at slot 10,068,495, and a node that applied the limit to those blocks could not process the chain from genesis.

Software that builds attester slashings from the largest aggregates it has observed needs to change. Three of those 36 slashings list more than 30,000 attesting indices in one attestation, although none of them slashes more than two validators.

## Test Cases

The following cases use a block that contains one attester slashing with the given number of attesting indices in each attestation. The last column states whether the block is valid for a node that enforces this EIP, all else being valid.

| `attestation_1` | `attestation_2` | Block epoch                      | Valid |
| --------------- | --------------- | -------------------------------- | ----- |
| 512             | 512             | At or after the activation epoch | Yes   |
| 513             | 1               | At or after the activation epoch | No    |
| 1               | 513             | At or after the activation epoch | No    |
| 513             | 513             | Before the activation epoch      | Yes   |

An attester slashing with 513 attesting indices in either attestation that arrives on the `attester_slashing` topic at or after the activation epoch is ignored. It is not applied to the fork choice and never appears in a block produced by the node.

## Security Considerations

The limit does not stop forgeries, it makes their cost proportional to their effect. Slashing `n` validators takes at least `ceil(n / 512)` forged signatures, each under a different aggregate public key, where a single one sufficed for up to 131,072 validators before. An adversary for whom forgeries are cheap is not hindered, and a single forgery still slashes up to 512 validators, which at the maximum effective balance of [EIP-7251](./eip-7251.md) is 1,048,576 ether of stake.

The limit also restricts which genuine proofs can be used. An aggregate signature cannot be split into signatures of subsets of its signers, so an offense can only be proven within the limit if each of the two conflicting attestations is available with at most 512 signers. An adversary that controls more than 512 validators attesting in the same slot can withhold their individual attestations and publish them only in blocks it proposes, combined into aggregates of more than 512 of its own validators. A proof of equivocation by those validators is then oversized and cannot be included while the limit is enforced, so holding such an adversary accountable requires node operators to disable enforcement.

The limit is only safe when nodes holding a large majority of the stake enforce it. Any proposer can put an oversized attester slashing in a block without forging anything, for example a proof against one of its own validators that uses a large aggregate. Enforcing nodes reject that block and non-enforcing nodes accept it, so if the enforcing nodes are a minority, they stop following the chain until their operators disable enforcement. This is the reason enforcement is enabled by default and starts at the same epoch for all nodes.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE.md).
