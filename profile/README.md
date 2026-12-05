# ZK Credit Bureau

**Zero-Knowledge Credit Bureau & Undercollateralized DeFi Engine**

Users generate client-side zero-knowledge proofs (Noir / RISC Zero) over off-chain cash-flow signals (Open Banking history, Stripe revenue, anchor volume) without revealing raw transaction data. A Soroban verifier contract validates the proof and mints a non-transferable Credit Tier Token that dynamically adjusts a borrower's LTV in a lending pool, with repayment split automatically from incoming Stellar payment streams.

## Repositories

| Repo | Purpose |
|---|---|
| `frontend` | Web client (Next.js), wallet connect, contract interaction |
| `backend` | `zk-proof-relayer` — Collects off-chain financial signals, orchestrates proof generation requests, and relays proofs to the on-chain verifier. |
| `contracts` | Soroban contract(s): `credit_verifier` |
| `.github` | Org-wide templates, CI defaults, this profile |

## Stack

- Soroban (Rust) - ZK verifier + soulbound credit tokens
- Noir / Circom - off-chain proof circuits
- Stellar payment streams - automated repayment splitting

## Status

Early scaffold stage across all repos — see each repo's README for its
current state.
