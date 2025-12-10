# 05. Governance, DAO & Foundation

> _Valorium X is governed by a hybrid system combining a Decentralized Autonomous Organization (DAO) and a Foundation, ensuring transparency, adaptability, and collective intelligence for all protocol evolutions._

---

## 05.0. Introduction

The governance of the Valorium X protocol relies on a dual structure:
- **DAO (Decentralized Autonomous Organization):** The collective decision-making engine, open to all token holders and recognized node operators.
- **Foundation:** An independent legal entity ensuring the protocol’s strategic vision, compliance, and long-term sustainability.

---

## 05.1. DAO Structure and Operation

- **Membership:** Open to all $VQXAI token holders and recognized node operators (validators, neural, governance, storage nodes).
- **Voting Power:** Weighted by token holdings, reputation (for nodes), and contribution history.
- **Proposal System (VIP – Valorium Improvement Proposal):**
  - Any member can submit a proposal (technical, economic, governance, etc.).
  - Proposals are filtered for relevance, feasibility, and impact (pre-voting phase).
  - Voting occurs via smart contracts, with results immutably recorded on-chain.
- **Specialized Committees:** Sub-DAOs or dedicated working groups (DeFi, AI, Security, etc.) can be created for targeted topics.

**Mining & POUW Rewards Governance**

The DAO holds exclusive authority over all rules relating to reward emission and adjustment, including:

Amounts granted for each action (mining, patch, uptime, etc.)
Activation, modification, or deactivation of dynamic adjustment mechanisms
Addition or removal of new reward sources or types
Sanctions or exclusions in the event of malicious behavior
All changes follow the standard proposal, discussion, and on-chain voting process (see above). Modifications are documented and archived (see [Mining & POUW Rewards Governance](#056-governance-of-mining--validation-pouw-rewards)).

---

## 05.2. Foundation Role

- **Strategic Stewardship:** Guides long-term vision, supports research and key partnerships.
- **Compliance:** Ensures regulatory alignment and legal soundness (where applicable).
- **Treasury Management:** Custodian of core funds, with expenditures subject to DAO oversight and regular audits.
- **Emergency Powers:** May intervene in case of existential risk or severe protocol failures, but must always seek rapid DAO ratification.

---

## 05.3. DAO–Foundation Interaction

- **Checks and Balances:** The DAO can challenge or veto Foundation decisions; the Foundation can propose or escalate urgent actions.
- **Transparency:** All Foundation actions, budgets, and reports are published on-chain and subject to routine DAO review.
- **Evolution:** The balance of power and processes can be adjusted through VIPs as the ecosystem matures.

---

## 05.4. Voting & Reputation Mechanisms

- **Weighted Voting:** Combines token-based weight, node reputation (see section 13: Stencil Protocol), and track record of constructive participation.
- **Reputation Dynamics:** Node actors earn reputation through honest computation, governance engagement, and community contributions; reputation decays with inactivity or misconduct.
- **Quorum & Thresholds:** Variable based on proposal type (e.g., protocol upgrade, parameter change, emergency intervention).
- **Sybil Resistance:** Anti-collusion and anti-Sybil mechanisms are enforced via staking, identity proofs, and participation audits.

---

## 05.5. DAO Process Flow (Example)

1. Proposal submission (by any eligible member)
2. Pre-filtering/curation (by committee or automated scoring)
3. Discussion & feedback phase
4. Voting window (on-chain, transparent, with live results)
5. Execution (automatic or via Foundation/technical leads)
6. Post-implementation review and community audit

---

## 05.6. Governance of Mining & Validation (POUW) Rewards

### Overview

The DAO has exclusive authority over all parameters governing Mining and Validation (POUW) rewards, including:
- The base amounts awarded for each eligible action (block validation, transaction validation, patch submission, uptime, security contributions, etc.)
- The formulas and mechanisms for dynamic adjustment of rewards (e.g., adapting to token price, network growth, or inflation)
- The criteria and eligibility conditions for receiving rewards (minimum uptime, honest behavior, etc.)
- The addition or removal of rewardable activities as the protocol evolves
- The rules and processes for suspending or revoking rewards in cases of cheating, inactivity, or malicious behavior

---

### Reward Schedule

#### A. Transaction Validation

| Action                                 | Amount (example)              |
|-----------------------------------------|-------------------------------|
| Block validation                        | 5 tokens                      |
| Major transaction validation            | 0.10 token / transaction      |
| Standard transaction validation         | 0.05 token / transaction      |

#### B. Network Protection

| Action                                     | Amount (example)         |
|---------------------------------------------|--------------------------|
| Attack detection (Sybil, DDoS, etc.)        | 10 tokens / alert        |
| Uptime proof (99% over 7d)                  | 3 tokens / week          |
| Contribution to redundancy                  | 1 token / week           |

#### C. Network Improvement

| Action                                 | Amount (example)         |
|-----------------------------------------|--------------------------|
| Accepted patch proposal                 | 25 tokens / patch        |
| Participation in network upgrade        | 10 tokens / contribution |
| Validated critical bug report           | 8 tokens                 |

#### D. Specific POUW Tasks

| Action                                 | Amount (example)         |
|-----------------------------------------|--------------------------|
| Execution of useful AI/ML task          | 2 tokens / task          |
| Validated scientific computation proof  | 1 token / task           |

---

### Reward Distribution Rules

- Rewards are automatically credited to the node’s wallet after collective (consensus) validation of the action.
- All amounts and conditions are adjustable by DAO vote.
- In cases of cheating, inactivity, or malicious behavior, rewards are cancelled following DAO-approved processes.

---

### Dynamic Reward Adjustment

To maintain appropriate token emission relative to project value and avoid excessive inflation, the protocol supports **dynamic block reward adjustment** (configurable by the DAO).

**Example principle:**  
- Block reward is periodically adjusted (e.g. weekly) based on token market value versus a target ($/block).
- Formula (example):  
    `Block_Reward = Target_USD_Reward / Average_Token_Price`

The DAO may update the USD target, adjustment frequency, or disable this mechanism.

---

### DAO Process for Reward Governance

1. **Proposal**  
   Any DAO member may submit a proposal to:
   - Change reward amounts or eligibility requirements
   - Adjust or enable/disable dynamic reward mechanisms
   - Add or remove reward types or targeted actions
2. **Discussion & Documentation**  
   Proposals are discussed transparently, with rationale and impact assessments published for review.
3. **Voting**  
   All eligible DAO members may vote, according to the weighting system (1 token = 1 vote, plus node reputation).
4. **Implementation & Archival**  
   Once approved, changes are implemented via smart contract or protocol update, and documented both on-chain and in this document.
5. **Transparency**  
   Every change, vote result, and rationale is archived, and the full change history is accessible to all DAO members.

---

### Sanctions and Exceptions

- Rewards may be withheld, reduced, or revoked if a node is found to be cheating, inactive, or malicious, following a DAO-approved process.
- Dispute resolution and appeal procedures are also managed via DAO proposals and voting.

---

### Practical Examples

- **Example 1:** A node validates 100 standard transactions in 1 block → 100 x 0.05 = 5 tokens + 5 tokens (block validation) = **10 tokens**.
- **Example 2:** A node submits an accepted software patch → **25 tokens**.
- **Example 3:** A node maintains 99% uptime for 1 week and reports an attack → 3 + 10 = **13 tokens**.

---

### FAQ

**Q: When are rewards distributed?**  
A: After collective validation of the action and ledger update.

**Q: Can multiple reward types be accumulated?**  
A: Yes, all useful actions can be accumulated each validation cycle.

**Q: How do I propose a change to the reward schedule?**  
A: By submitting a proposal to the DAO platform, subject to community vote.

---

## 05.7. Perspectives and Roadmap

- **Progressive Decentralization:** Early stages may rely more on the Foundation; the long-term goal is full DAO-driven governance.
- **Interoperability:** The DAO can form alliances or shared governance with other protocols/networks.
- **Continuous Improvement:** DAO rules, voting interfaces, and incentive structures will evolve via iterative VIPs.

---

### 05.8. Future of DAPPS: Post-ICO & Genesis Launch

The development, deployment, and official support for DAPPS (Decentralized Applications) will be considered **after the ICO and the successful Genesis launch of the blockchain**.  
Once the network is stable, secure, and the foundational protocol features are in place, the DAO will have the authority to review, prioritize, and implement DAPP proposals as part of the ecosystem’s next growth phase.

**Summary:**  
DAPPS are planned as a future milestone, to be unlocked after the ICO and Genesis block—when the protocol’s foundation is proven robust and ready for broader application development.

---
📌 Navigation:  
← [[04. ‐Architecture & Protocol Layers]] | [[06. ‐Ecosystem & Use Cases]] →

---