---
title: Limit Attester Slashing Size
description: Rejects blocks with an attester slashing that lists more than 512 attesting indices in either attestation
author: Nico Flaig (@nflaig), Enrico Del Fante (@tbenr), Potuz (@potuz)
discussions-to: <URL>
status: Draft
type: Informational
created: 2026-12-11
---

## Abstract

A node treats a beacon block as invalid if it contains an attester slashing in which either attestation lists more than 512 attesting indices, and ignores such a slashing received outside a block. The state transition function and all data structures are unchanged, so the limit is a soft fork that node software enforces by default. It bounds the number of validators that one forged slashing proof can slash.

## Motivation

An attester slashing proves that validators signed two conflicting attestations. The proof consists of two indexed attestations, each with a list of validator indices and one Boneh-Lynn-Shacham (BLS) aggregate signature that is verified against the aggregate of the public keys of the listed validators. Every validator that appears in both lists is slashed. Since [EIP-7549](./eip-7549.md), an indexed attestation can list up to `MAX_VALIDATORS_PER_COMMITTEE * MAX_COMMITTEES_PER_SLOT` (131,072) validators, and a block can contain one attester slashing.

The effort needed to forge such a proof does not grow with the number of validators it slashes. An attacker can use the same list in both attestations, so that both signatures are verified against one public key, the aggregate of the keys of the listed validators. Whoever recovers the private key behind that aggregate can sign two conflicting attestations for the whole set.

A weakening of BLS signatures, whether through cryptanalytic progress or a quantum computer, would therefore endanger a large part of the validator set while recovering a key is still expensive. An adversary able to afford a single key recovery could slash up to 131,072 honest validators with it, and as many again with each further one.

Slashed validators stop counting towards justification and finalization at once while their balance still counts in the total, so slashing more than one third of the stake halts finality. They are forced to exit, lose 1/4096 of their effective balance immediately and cannot withdraw for 8,192 epochs. Half way through that period they lose a further share that grows with the total stake slashed in the 8,192 epochs before that point and reaches their entire balance when that total is one third of all stake. An attester slashing received over gossip additionally removes the validators it slashes from the fork choice before any block includes it.

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174).

This specification refers to the following definitions of the consensus specifications, as modified by later upgrades: the containers [`AttesterSlashing`](https://github.com/ethereum/consensus-specs/blob/dbc6c68e3607c217009fcec8ef56db3461978ff7/specs/electra/beacon-chain.md#attesterslashing), [`IndexedAttestation`](https://github.com/ethereum/consensus-specs/blob/dbc6c68e3607c217009fcec8ef56db3461978ff7/specs/electra/beacon-chain.md#indexedattestation) and [`BeaconBlock`](https://github.com/ethereum/consensus-specs/blob/dbc6c68e3607c217009fcec8ef56db3461978ff7/specs/phase0/beacon-chain.md#beaconblock), the functions [`compute_epoch_at_slot`](https://github.com/ethereum/consensus-specs/blob/dbc6c68e3607c217009fcec8ef56db3461978ff7/specs/phase0/beacon-chain.md#compute_epoch_at_slot) and [`get_current_store_epoch`](https://github.com/ethereum/consensus-specs/blob/dbc6c68e3607c217009fcec8ef56db3461978ff7/specs/phase0/fork-choice.md#get_current_store_epoch), the fork choice handlers [`on_block`](https://github.com/ethereum/consensus-specs/blob/dbc6c68e3607c217009fcec8ef56db3461978ff7/specs/phase0/fork-choice.md#on_block) and [`on_attester_slashing`](https://github.com/ethereum/consensus-specs/blob/dbc6c68e3607c217009fcec8ef56db3461978ff7/specs/phase0/fork-choice.md#on_attester_slashing), and the gossip topics [`beacon_block`](https://github.com/ethereum/consensus-specs/blob/dbc6c68e3607c217009fcec8ef56db3461978ff7/specs/phase0/p2p-interface.md#beacon_block) and [`attester_slashing`](https://github.com/ethereum/consensus-specs/blob/dbc6c68e3607c217009fcec8ef56db3461978ff7/specs/phase0/p2p-interface.md#attester_slashing). The requirements below apply to a node that implements this EIP.

### Constants

| Name                            | Value          | Description                                                                     |
| ------------------------------- | -------------- | ------------------------------------------------------------------------------- |
| `MAX_ATTESTER_SLASHING_INDICES` | `2**9` (= 512) | Maximum number of attesting indices in each attestation of an attester slashing |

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

The limit takes effect at the activation epoch, which is the epoch at which the network upgrade that includes this EIP activates. On a network where that upgrade was active before nodes enforced the limit, the activation epoch is a later epoch agreed for that network.

A block is subject to the limit if `compute_epoch_at_slot(block.slot)` is greater than or equal to the activation epoch. An attester slashing received outside a block is subject to the limit if `get_current_store_epoch(store)` is greater than or equal to the activation epoch. A block from an earlier epoch is never subject to the limit, regardless of when a node processes it, and neither are the attester slashings it contains.

### Blocks

A node MUST treat a block as invalid if it is subject to the limit and not within it, however the block was obtained. `on_block` MUST fail for such a block, and `on_attester_slashing` MUST NOT be run for an oversized attester slashing in it. On the `beacon_block` topic, the validation result MUST be `REJECT` unless an `IGNORE` condition of the topic applies. A node MUST NOT include an oversized attester slashing in a block it produces, if that block is subject to the limit.

This EIP places no requirement on blocks that a node stores without importing them through `on_block`, such as blocks behind a trusted checkpoint. Whether a peer is penalized for serving a block that exceeds the limit in response to a request is left to the implementation.

### Attester Slashings Outside Blocks

The following rules apply to an oversized attester slashing that is subject to the limit and that a node received by any means other than inside a block.

- On the `attester_slashing` topic, the validation result MUST be `IGNORE`, and this condition MUST be evaluated before every other condition of the topic.
- The node MUST NOT run `on_attester_slashing` for it.
- The node MUST NOT broadcast it.

### Slashing Detection

Software that assembles attester slashings SHOULD build each one from attestations that keep it within the limit whenever such attestations are available. Attestations of a single validator always do.

### Configuration

Enforcement of this specification MUST be enabled by default. An implementation SHOULD offer a configuration option that disables enforcement. A node with enforcement disabled behaves as if it did not implement this EIP, including for blocks it rejected earlier.

## Rationale

### Limit Value

The limit has to be small enough that forging slashings does not scale, and large enough that genuine offenses can still be proven with the attestations that nodes commonly hold and processed in time. A forged proof slashes at most 512 validators where it could slash 131,072 before. In the other direction, one attester slashing per block still allows 512 validators to be slashed per slot, which is 16,384 per epoch.

An attestation of a single validator always fits within the limit. An aggregate of a single committee fits as long as a committee has at most 512 members, which is the case for up to 1,048,576 active validators. These are the two forms in which attestations are sent over gossip.

None of the 573 attester slashings included in mainnet blocks up to slot 15,850,015 slashed more than two validators. Of the 36 that exceed the limit, 33 contain a single-committee aggregate of 513 to 526 validators from a period when the validator set was larger than 1,048,576, and three contain an aggregate of more than 30,000 validators.

### Alternative Limits

A limit of zero, which rejects every attester slashing, would remove the forgery risk completely. It would also suspend the penalty for every equivocation until node operators lift the rule, and stop equivocating validators from being removed from the fork choice. In addition, every ordinary slashing included by a proposer that does not enforce the rule would separate enforcing from non-enforcing nodes.

A limit of one validator per slashing keeps the penalty for isolated offenses, but only 32 validators could be slashed per epoch. It would also rule out every aggregate as evidence, and 476 of the 573 mainnet slashings contain one.

### Limit on List Length

Only validators present in both lists are slashed, so limiting the shorter list alone would bound the damage of a forged proof equally. Limiting both lists also bounds the size of a slashing, from about 2 MiB of indices to 8 KiB, and the public key aggregation needed to verify it. The price is that a proof built from a larger aggregate is refused even when it slashes a single validator, which is why slashing detection software is asked to prefer small attestations.

### Block Invalidity

Declining to gossip or include oversized slashings would not be enough, because a proposer that does not follow the rule, or an adversary that proposes a block itself, could still include one. Making the block invalid means that an oversized slashing only takes effect if a majority of the stake builds on it. Raising or removing the limit later needs no state migration, only that enforcing nodes upgrade or disable enforcement.

### Gossip Validation Results

An oversized attester slashing on the `attester_slashing` topic is ignored without penalty, because it can come from slashing detection software that predates the limit. It is checked first so that a node can drop it from two lengths, before the checks that record its validators as seen or verify its signatures. A block that exceeds the limit is rejected like any other invalid block, because relaying it spreads a block that enforcing nodes cannot import.

### Proposer Slashings

Proposer slashings are not limited. Each one is verified against the public key of a single validator and slashes only that validator, so the cost of forging them already grows with the number of validators slashed.

### Activation Epoch

Enforcement starts at an epoch shared by all nodes and not at the time a node is upgraded, so that the set of valid blocks changes for all enforcing nodes at the same slot. Tying it to a network upgrade also means that every node following the upgrade runs software that enforces the limit unless the operator opts out.

## Backwards Compatibility

This EIP narrows the set of valid blocks and changes neither the state transition function nor any data structure. A block that satisfies the limit is valid for every node, so nodes that do not enforce the limit follow the chain built by those that do, as long as the latter hold a majority of the stake.

Blocks from before the activation epoch are not affected. The first oversized attester slashing on mainnet is in the block at slot 10,068,495, and a node that applied the limit to those blocks could not process the chain from genesis.

Software that builds attester slashings from the largest aggregates it has observed needs to change. On a network with more than 1,048,576 active validators, the same applies to software that uses aggregates of a full committee.

## Test Cases

The following cases use a block that contains one attester slashing with the given number of attesting indices in each attestation. The last column states whether the block is valid for a node that enforces this EIP, all else being valid.

| `attestation_1` | `attestation_2` | Block epoch                      | Valid |
| --------------- | --------------- | -------------------------------- | ----- |
| 512             | 512             | At or after the activation epoch | Yes   |
| 513             | 1               | At or after the activation epoch | No    |
| 1               | 513             | At or after the activation epoch | No    |
| 513             | 513             | Before the activation epoch      | Yes   |

## Security Considerations

The limit does not stop forgeries, it makes their cost proportional to their effect. Slashing `n` validators takes at least `ceil(n / 512)` forged proofs, each against a different aggregate public key, where a single one sufficed for up to 131,072 validators before. An adversary for whom key recovery is cheap is not hindered. The reduction is also smaller when measured by stake, because a single forged proof still slashes up to 512 validators, which at the maximum effective balance of [EIP-7251](./eip-7251.md) is 1,048,576 ether.

The limit also restricts which genuine proofs can be used. An aggregate signature cannot be split into signatures of subsets of its signers, so an offense can only be proven within the limit if each of the two conflicting attestations is available with at most 512 signers. An adversary that controls more than 512 validators attesting in the same slot can withhold their individual attestations and publish them only in blocks it proposes, combined into aggregates of more than 512 of its own validators. A proof of equivocation by those validators is then oversized and cannot be included while the limit is enforced, so holding such an adversary accountable requires node operators to disable enforcement.

The limit is only safe when nodes holding a majority of the stake enforce it. Any proposer can put an oversized attester slashing in a block without forging anything, for example a proof against one of its own validators that uses a large aggregate. Enforcing nodes reject that block and non-enforcing nodes accept it, so if the enforcing nodes are a minority, those that process the block stop following the chain until their operators disable enforcement. Adoption cannot be measured before activation, which is the reason enforcement is enabled by default and starts at the same epoch for all nodes.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE.md).
