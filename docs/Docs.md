# Contract Integration Guide

This document explains how other parts of the StarLegends project can connect to and understand the smart contract implementations in the `contracts` repository.

## Purpose

The `contracts` repo contains Soroban smart contracts for StarLegends. Other repositories should use this guide to:

- discover which contracts exist
- understand core functions and data flows
- integrate with the Stellar network and deployed Soroban contracts
- keep the backend and frontend aligned with contract behavior

## Contract Overview

The smart contract architecture is organized by feature area:

- `player_registry` — player profile creation, user metadata, XP, rank
- `slg_token` — fungible token logic for SLG minting, burning, transfers, rewards
- `planet_nft` — starter planets, planet upgrades, transfer and burn operations
- `hero_nft` — hero minting, upgrade logic, equip/unequip item state
- `ship_nft` — ship assets for battles and progression
- `battle_engine` — battle creation, joining, resolution, reward claims
- `marketplace` — NFT listings, buy/sell flows, cancel listing, fee capture
- `governance` — voting, proposal management, governance state
- `treasury` — game economy settlement, fee accumulation, payout orchestration
- `tournament` — tournament creation, player entry, bracket resolution, rewards distribution

## How Other Repositories Should Connect

### 1. Backend Integration (`starlegends-backend`)

The backend should treat contracts as the authoritative game state for on-chain assets and rewards.

Recommended approach:

- Maintain a contract registry or config file listing deployed contract addresses and IDs.
- Use the Stellar Soroban SDK to call contract read-only functions for state verification.
- Submit transaction proposals and signed operations for grant/mint/transfer actions.
- Implement a contract metadata sync step that updates available contract methods when contracts are modified.
- Use shared type definitions or DTOs that mirror contract input/output shapes.

Example backend connection points:

- Player registration -> call `player_registry::register_player`
- Reward distribution -> call `slg_token::reward_player` or `slg_token::mint`
- Planet creation -> call `planet_nft::mint_planet`
- Battle results -> call `battle_engine::resolve_battle` and `battle_engine::claim_reward`
- Marketplace sale -> call `marketplace::list_nft`, `marketplace::buy_nft`

### 2. Frontend Integration (`starlegends-frontend`)

The frontend should use wallet connectivity and Soroban transaction flows to let players interact with on-chain contracts.

Recommended approach:

- Support Stellar wallets like Freighter, Albedo, and Lobstr Wallet.
- Maintain a contract metadata file that lists deployed contract IDs and supported actions.
- Use the Stellar Wallet Kit or Soroban JS SDK to build signed transactions.
- Query contract state for player assets, NFT ownership, market listings, and rewards.
- Use contract function names as action identifiers in UX flows.

Example frontend user flows:

- Connect wallet and verify `player_registry::get_player`
- Show starter planet by reading `planet_nft::get_planet` or equivalent view function
- Display player SLG balance via `slg_token::balance_of`
- Start a battle by calling `battle_engine::create_battle`/`join_battle`
- List an NFT for sale using `marketplace::list_nft`
- Join tournaments with `tournament::join_tournament`

## Sharing Contract Interface Knowledge

### Use shared metadata

For reliable integration across repos, store contract metadata in a shared format such as:

- Soroban contract ID and address
- ABI / interface definitions
- supported function names and signatures
- event names and field structure

Example file names:

- `contracts/contract-registry.json`
- `contracts/contract-metadata.json`
- `contracts/CONTRACT_INTEGRATION.md`

### Keep docs in sync

Whenever contract APIs change, update:

- this integration guide
- backend contract call implementations
- frontend transaction builders
- any schema or type files shared across repos

## Recommended Contract Discovery Workflow

1. Review the contract source in `contracts/`.
2. Identify public entrypoints for the required game feature.
3. Confirm deployed contract IDs and network environment (testnet, preview, mainnet).
4. Generate or maintain SDK bindings for contract calls.
5. Wire the call into backend business logic or frontend transaction flows.

## Example Contract Mapping

| Feature             | Contract          | Common Functions                                                  |
| ------------------- | ----------------- | ----------------------------------------------------------------- |
| Player registration | `player_registry` | `register_player`, `get_player`, `update_profile`                 |
| Token rewards       | `slg_token`       | `mint`, `burn`, `transfer`, `reward_player`                       |
| Planet NFT          | `planet_nft`      | `mint_planet`, `upgrade_planet`, `transfer_planet`, `burn_planet` |
| Battle engine       | `battle_engine`   | `create_battle`, `join_battle`, `resolve_battle`, `claim_reward`  |
| Marketplace         | `marketplace`     | `list_nft`, `buy_nft`, `cancel_listing`                           |
| Tournament          | `tournament`      | `create_tournament`, `join_tournament`, `distribute_rewards`      |

## Notes

- This file is meant as a contract-oriented integration reference for developers in `starlegends-backend` and `starlegends-frontend`.
- If the contract repository adds new modules, add them to the overview and mapping sections.
- Use the same naming and function descriptions in backend and frontend documentation to reduce drift.

---

If you want, I can also create a companion JSON contract registry file for shared deployment metadata.
