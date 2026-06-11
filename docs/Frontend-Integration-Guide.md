# Frontend Integration Guide

This document explains how the StarLegends frontend should connect to on-chain Soroban smart contracts and the backend.

## Purpose

The frontend should provide a player-facing interface for interacting with game contracts and wallet flows. This guide helps the frontend team:

- map UI flows to contract entrypoints
- keep contract and backend integration aligned
- define wallet connection and transaction behavior
- document shared contract metadata for frontend use

## Recommended Frontend Architecture

### Wallet connectivity

The frontend should support Stellar wallets such as Freighter, Albedo, and Lobstr Wallet.

Key expectations:

- preserve authenticated wallet sessions
- build and sign Soroban transactions in the browser
- query account and contract state after wallet connection
- handle wallet approvals and transaction submission cleanly

### Contract metadata

Keep a shared contract registry file in the frontend that includes:

- contract IDs / addresses
- supported function names
- required parameter shapes
- network environment (testnet, preview, mainnet)

Example filename:

- `contracts/contract-registry.json`

### Contract state queries

Use the Soroban JS SDK or Stellar Wallet Kit to read contract state for:

- player profile and metadata
- SLG token balance
- NFT ownership and metadata
- marketplace listings
- battle and tournament status

### Transaction flows

Use contract function names as action identifiers in the frontend UI:

- `player_registry::register_player`
- `slg_token::mint`
- `planet_nft::mint_planet`
- `battle_engine::create_battle`
- `marketplace::list_nft`
- `tournament::join_tournament`

Keep transaction builder code centralized so changes to contract interfaces are easier to maintain.

## User flows

### Player onboarding

- connect wallet
- check `player_registry::get_player` or equivalent
- if player does not exist, call `player_registry::register_player`
- display balance using `slg_token::balance_of`

### Asset and marketplace experience

- load player-owned NFTs via `planet_nft`, `hero_nft`, and `ship_nft`
- show marketplace items using `marketplace` view methods
- enable listing and buying with `marketplace::list_nft` and `marketplace::buy_nft`

### Battle lifecycle

- create or join battles through `battle_engine::create_battle` / `battle_engine::join_battle`
- poll or query battle state
- resolve results and claim rewards via `battle_engine::resolve_battle` and `claim_reward`

### Tournaments

- display active tournaments from `tournament` contract
- join tournaments with `tournament::join_tournament`
- claim distributed rewards when available

## Shared integration rules

- commit contract metadata updates whenever the contract interface changes
- keep frontend naming aligned with backend and contract docs
- use shared DTOs or type definitions when possible
- validate contract responses before rendering user-facing state

## Suggested files

- `contracts/contract-registry.json`
- `src/lib/soroban/contract-client.ts`
- `src/hooks/useWallet.ts`
- `src/hooks/useContract.ts`

## Notes

- This guide is frontend-focused and assumes contract source is maintained in the contract repository.
- When contract APIs change, update this guide, the backend call implementations, and the frontend transaction builders.
