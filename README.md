# VaultDAO 🛡️

**Decentralized Treasury Governance on Bitcoin via Stacks & Clarity**

---

## Overview

**VaultDAO** is a decentralized autonomous organization (DAO) protocol designed to manage collective funds on the Stacks blockchain, secured by Bitcoin. It allows users to stake STX tokens, earn governance power, propose funding distributions, and vote on proposals—all through a secure, transparent, and fully on-chain process.

Governance is weighted by token holdings, and all fund allocations are subject to community approval via smart contract-enforced voting. The system includes timelock mechanisms to enforce capital locking and reduce malicious behavior.

---

## Table of Contents

- [VaultDAO 🛡️](#vaultdao-️)
  - [Overview](#overview)
  - [Table of Contents](#table-of-contents)
  - [System Overview](#system-overview)
  - [Contract Architecture](#contract-architecture)
    - [1. **Access Control**](#1-access-control)
    - [2. **Protocol State**](#2-protocol-state)
    - [3. **Governance Token System**](#3-governance-token-system)
    - [4. **Proposal System**](#4-proposal-system)
    - [5. **Timelock Deposits**](#5-timelock-deposits)
  - [Governance Flow](#governance-flow)
  - [Security Features](#security-features)
  - [Error Handling](#error-handling)
  - [Contract Interface](#contract-interface)
    - [Vault Operations](#vault-operations)
    - [Proposal Lifecycle](#proposal-lifecycle)
    - [Voting Mechanism](#voting-mechanism)
    - [Execution](#execution)
    - [Read-Only Queries](#read-only-queries)
  - [Constants Reference](#constants-reference)
  - [Deployment Considerations](#deployment-considerations)
  - [License](#license)
  - [Contributing](#contributing)

---

## System Overview

VaultDAO enables decentralized capital management through STX staking and voting. Users who deposit STX receive 1:1 governance tokens, which determine their voting power. Governance token holders can:

- Propose treasury disbursements.
- Vote on proposals.
- Execute approved proposals after expiration.
- Withdraw their deposit after a lock period.

**Core goals**:

- Democratic fund allocation.
- On-chain proposal tracking.
- Secure time-based locking.
- Resistance to manipulation.

---

## Contract Architecture

The smart contract is implemented in **Clarity**, the smart contract language for the **Stacks blockchain**. It adheres to a modular, clearly segmented architecture consisting of:

### 1. **Access Control**

- `contract-owner`: Only the deployer can call `initialize`.

### 2. **Protocol State**

- Initialization status
- Total governance token supply
- Proposal count and last rebalance block

### 3. **Governance Token System**

- 1:1 minting on deposit
- Burning on withdrawal
- Transferable voting power (within system only)

### 4. **Proposal System**

- Create proposals with a description, target, amount, and duration.
- Vote using governance tokens (yes/no).
- Execute if yes-votes > no-votes and expired.

### 5. **Timelock Deposits**

- Users must lock STX deposits for a defined period to withdraw.
- Ensures commitment and discourages short-term speculation.

---

## Governance Flow

```mermaid
graph TD
A[Deposit STX] --> B[Receive Governance Tokens]
B --> C[Create Proposal]
B --> D[Vote on Proposals]
C --> E[Proposal Execution (after expiry)]
E --> F[Transfer Funds to Target]
B --> G[Withdraw STX (after lock-period)]
```

---

## Security Features

- **Timelocked Withdrawals**: Prevents immediate withdrawal after governance manipulation.
- **Duration Bounds**: Proposals must be within reasonable timeframes (1–14 days).
- **Vote Lock-In**: Users can vote only once per proposal.
- **Execution Conditions**: Requires expiry, approval, and sufficient vault balance.

---

## Error Handling

The contract uses clearly defined, type-safe errors (e.g., `err u101`) for:

- Access violations
- Invalid amounts
- Expired proposals
- Insufficient voting power
- Proposal misuse or re-entry
- Execution conditions

This improves contract security and simplifies off-chain tooling integration.

---

## Contract Interface

### Vault Operations

```clarity
(define-public (deposit (amount uint)))
(define-public (withdraw (amount uint)))
```

- **deposit**: Stake STX and receive governance tokens.
- **withdraw**: Redeem STX after the lock period.

---

### Proposal Lifecycle

```clarity
(define-public (create-proposal
  (description (string-ascii 256))
  (amount uint)
  (target principal)
  (duration uint)))
```

- Create a new funding proposal.
- Requires governance token balance > 0.

---

### Voting Mechanism

```clarity
(define-public (vote (proposal-id uint) (vote-for bool)))
```

- Vote yes (`true`) or no (`false`) on a proposal.
- Voting power is based on token balance at time of vote.

---

### Execution

```clarity
(define-public (execute-proposal (proposal-id uint)))
```

- Executes the fund transfer if:

  - Proposal expired.
  - Yes-votes > No-votes.
  - Sufficient vault balance.
  - Not already executed.

---

### Read-Only Queries

```clarity
(define-read-only (get-balance (account principal)))
(define-read-only (get-total-supply))
(define-read-only (get-deposit-info (account principal)))
(define-read-only (get-proposal (proposal-id uint)))
(define-read-only (get-vote (proposal-id uint) (voter principal)))
```

- Fetch account balances, deposits, proposals, and voting records.

---

## Constants Reference

| Constant           | Value       | Purpose                          |
| ------------------ | ----------- | -------------------------------- |
| `minimum-deposit`  | `1_000_000` | Min deposit = 1 STX              |
| `lock-period`      | `1440`      | 10-day lock (in blocks)          |
| `minimum-duration` | `144`       | Min proposal duration (~1 day)   |
| `maximum-duration` | `20160`     | Max proposal duration (~14 days) |

---

## Deployment Considerations

- Must call `initialize()` once after deployment.
- Only the deployer can initialize the protocol.
- Ensure vault contract has sufficient balance for proposals.

---

## License

MIT License © VaultDAO contributors

---

## Contributing

Please submit issues or pull requests if you’d like to improve this contract. Security reviews and optimizations are welcome.
