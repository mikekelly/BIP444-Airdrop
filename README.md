# BIP444-Airdrop - Research notes on BIP 444's censorship policy layer and farmable fork mechanism

## Executive summary

**[BIP 444](https://github.com/bitcoin/bips/pull/2017)** introduces a dynamic censorship policy layer on top of Bitcoin's base consensus rules. This layer instructs nodes and miners to reject blocks containing certain classes of transactions (specifically, data carriers exceeding 83 bytes, i.e., OP_RETURN outputs with more than 80 bytes of data) starting from a specified activation height—even though those transactions would be valid under Bitcoin's base consensus rules.

Unlike traditional consensus upgrades that introduce a permanent rule at a known height, BIP 444's layer is explicitly described as "temporary" and adjustable. This means it is not a one-time consensus change but an ongoing governance surface that can be modified whenever a new pattern of transactions is deemed undesirable by those controlling the policy.

**Key economic problem:** Miners who enforce the BIP 444 policy layer are instructed to exclude fee-paying transactions that would otherwise be valid. This creates a structural pay cut—miners on the "policy branch" (the BIP 444 branch) earn less per block than miners on the legacy branch who mine according to base consensus rules only. A mining branch where participants are structurally underpaid will attract less hash power, making it weaker, less secure, and vulnerable to attacks.

**Farmable fork mechanism:** Because the BIP 444 policy branch and the legacy branch follow different transaction acceptance rules after activation height, holders can create pairs of conflicting transactions: one that violates the BIP 444 policy (containing oversized OP_RETURN) but is valid under base consensus, and one that complies with the policy. Each branch will confirm a different spend of the same UTXOs, enabling duplicated spendability. The weaker policy branch can be liquidated on exchanges that list the BIP 444 token, allowing holders to extract value before (or unless) the policy branch gains majority support—which is economically unlikely given the miner revenue disadvantage.

This creates a negative feedback loop: liquidation reduces the value and mining incentives of the policy branch, further weakening it and making it more vulnerable. Importantly, every future update to the censorship policy (every new definition of "spam") can trigger a fresh fork event after its activation height, making this mechanism recurring and farmable.

---

## Understanding "forward-only" consensus changes

**Definition: "forward-only" soft fork (traditional model)**
- A rule change that activates at a known height or time.
- After activation, upgraded nodes reject future blocks that violate the new rule.
- The rule becomes part of permanent consensus: it is not expected to change frequently and does not depend on an external, continuously updated policy list.
- There is no separate authority layer that can, on an ongoing basis, decide which otherwise-valid blocks should be rejected.

**Key characteristics:**
- **One-time change:** The rule is introduced once, becomes consensus, and remains stable.
- **No ongoing governance:** There is no committee or authority continuously deciding what should be disallowed.
- **Protocol enforcement:** The rule is enforced purely by protocol code, not by external policy decisions.

Examples: BIP 16 (P2SH), BIP 141 (SegWit), BIP 340-342 (Taproot). Each introduced a permanent rule at activation and stopped there.

---

## BIP 444's model: a reactive policy/veto layer

**BIP 444 proposes a fundamentally different architecture:**
- BIP 444 introduces a layer that can tell nodes and miners: "From height H onward, if a block contains pattern X (e.g., >80-byte OP_RETURN / 'spam'), reject it—even though that block is valid under Bitcoin's base consensus rules."
- That pattern X is not baked in permanently. It is policy. The definition of what constitutes "spam" can be changed later as spam evolves.
- The layer is explicitly described as "temporary" and can be withdrawn or modified later.
- In other words, this is not a one-time, locked-in consensus rule. It is an ongoing censorship policy that sits on top of base consensus and can supersede it.

**Key differences from traditional soft forks:**
- **Mutable policy:** The censorship criteria can be adjusted over time without going through a full consensus upgrade process each time.
- **Higher-priority veto layer:** This layer declares additional disallowed content while base consensus would still consider those transactions valid.
- **Ongoing governance surface:** There must be some authority (developers, coordinators, UASF participants) who decides when to activate, update, or withdraw the policy layer.

**This is not about reorging history.** This is about creating a higher-priority, mutable veto layer above consensus that can continuously decide what should be censored next.

---

## Mechanism: post-activation divergence and duplicated spendability

After BIP 444's policy layer activates at height H, two validation paths exist:

1. **Legacy branch (base consensus only):** Accepts all transactions that satisfy Bitcoin's base consensus rules, including those with oversized data carriers (OP_RETURN > 80 bytes).

2. **Policy branch (BIP 444 enforcement):** Rejects blocks containing transactions with oversized data carriers, even though those transactions are valid under base consensus.

**How duplicated spendability works:**

Holders can create two conflicting transactions spending the same UTXOs:

- **Transaction A (oversized OP_RETURN):** Contains an OP_RETURN output with >80 bytes of data. Valid under base consensus, but violates BIP 444 policy.
  - Accepted on the legacy branch.
  - Rejected on the policy branch.

- **Transaction B (compliant or no OP_RETURN):** Either omits the OP_RETURN or includes one ≤80 bytes. Complies with both base consensus and BIP 444 policy.
  - Rejected as a double-spend on the legacy branch (if Transaction A is seen first).
  - Accepted on the policy branch.

**Result:** Each branch confirms a different spend of the same economic resource. This is duplicated spendability across the two branches.

**Miner incentives & chain weight:**

Because the legacy branch accepts a **superset** of transaction types (including high-fee transactions with oversized data carriers), miners on the legacy branch can collect more fee revenue per block than miners on the policy branch.

This creates a strong economic disincentive for miners to switch to the policy branch. The policy branch will likely remain the **lighter chain** (less cumulative proof-of-work) indefinitely, or until miners collectively decide to accept a structural pay cut—which is economically irrational under normal market conditions.

**Liquidity & monetization:**

If exchanges or markets list the BIP 444 token, holders can liquidate their duplicated coins on the policy branch. Because the policy branch offers lower miner revenue, such liquidation further reduces mining incentives (rewards become less valuable), creating a reinforcing negative feedback loop that weakens the minority chain's security and viability.

---

## Why this is dangerous

### 1. Governance centralization
BIP 444 formalizes an ongoing policy layer that decides which transactions—valid under Bitcoin's core consensus rules—miners should refuse to include in blocks. This introduces a new form of governance:
- Someone must maintain and update the policy layer.
- Someone must coordinate miners, exchanges, and node operators to enforce it.
- This creates a censorship committee with the power to continuously redefine what is "spam" and what gets censored next.

This is a significant departure from Bitcoin's design principle that consensus rules are the sole arbiter of transaction validity.

### 2. Superseding base consensus
BIP 444 normalizes the idea that core consensus is not the final word. A higher policy layer can declare additional disallowed content at any time, without going through a full consensus change process.

This sets a precedent: if the policy layer can ban oversized OP_RETURN today, what prevents it from banning other transaction types tomorrow? Inscriptions? Specific addresses? Coinjoin patterns? Once the precedent is established that a mutable policy layer sits above base consensus, the scope of censorship can expand without limit.

### 3. Miner economics: structural underpayment
The policy layer tells miners to exclude high-fee transactions (those containing oversized data carriers). Miners who follow the policy earn **strictly less** per block than miners who don't.

This creates a branch where miners are **structurally underpaid**:
- Less fee revenue per block.
- Lower value of block rewards (due to reduced market confidence in the policy branch).
- Result: The policy branch will have persistently lower hash power and security.

A mining branch that asks participants to work for less money is fundamentally unsustainable in a competitive, profit-driven mining industry.

### 4. Recurring extraction / farmable fork mechanism
Every time the policy layer is updated with a new definition of "spam," a fresh divergence between the policy branch and legacy branch can occur after the new activation height.

This means the duplicated spendability mechanism is not a one-time event—it is **recurring and farmable**:
- Policy update announced → holders prepare conflicting transactions.
- Activation height reached → branches diverge.
- Duplicated coins on the weaker policy branch can be liquidated on exchanges.
- This extraction can be repeated with each policy update.

This creates a perverse incentive structure where policy changes become opportunities for economic harvesting, undermining the policy branch's viability and security.

### 5. Attack surface and market manipulation
A chronically weaker policy branch (due to lower miner revenue and hash power) is more vulnerable to:
- 51% attacks and deep reorganizations.
- Market manipulation (pump-and-dump schemes targeting the policy branch token).
- Exchange exploitation (creating liquidity on exchanges before dumping extracted coins).

The combination of duplicated spendability, structural miner underpayment, and market listing creates a recipe for systemic instability.

---

## What BIP 444 normalizes

### Ongoing censorship layer
Traditional soft forks introduce a rule upgrade at activation and then stop. There is no permanent censorship committee.

BIP 444 introduces a **standing censorship layer** that can be updated whenever someone decides a new pattern of transaction is "spam," and expects miners and node operators to enforce it. This fundamentally changes Bitcoin's governance model.

### Policy above consensus
BIP 444 redefines Bitcoin governance: **consensus rules become the floor, and a socially coordinated policy layer becomes the ceiling.**

Transactions that are valid under consensus can still be censored by policy. This normalizes the idea that consensus is not final—there is always a higher authority that can override it.

### Structurally weaker "policy branch"
By asking miners to mine for less money (excluding fee-paying transactions), BIP 444 creates a branch that is always economically disadvantaged relative to the legacy branch.

This normalizes the idea that a significant portion of the network should voluntarily operate at a structural loss—which is unsustainable in a competitive mining environment.

### Recurring forks as a policy tool
By making the policy layer temporary and adjustable, BIP 444 normalizes recurring forks every time the policy is updated.

Each policy update can trigger a fresh divergence between the policy branch and legacy branch, enabling repeated extraction of value via duplicated spendability. This turns protocol governance into a recurring economic attack surface.

---

## Negative feedback loop (economic cascade)

1. **Duplicated spendability:** Holders create conflicting transactions (oversized OP_RETURN on legacy branch, compliant transaction on policy branch) and obtain duplicated coins on both branches.

2. **Liquidation:** Holders sell their BIP 444 policy branch coins on exchanges that list the BIP 444 token.

3. **Reduced value:** Liquidation reduces the market value of BIP 444 coins and exchange willingness to support them.

4. **Weakened miner incentives:** Reduced value of block rewards (in market terms) weakens miner incentives to secure the policy branch—**compounding the already-existing disincentive** from lower fee revenue (since the policy layer instructs miners to exclude fee-paying transactions).

5. **Lower hash power:** Fewer miners secure the policy branch, making it more vulnerable to attacks and reorganizations.

6. **Further devaluation:** Lower security further reduces confidence and value of the policy branch coin, accelerating the negative feedback loop.

7. **Abandonment or capture:** The policy branch either collapses from lack of support or becomes vulnerable to well-resourced attackers who can reorganize it at will.

**This loop can only be broken by:** Coordinated miner support (despite the structural pay cut), exchanges withdrawing BIP 444 markets, or direct subsidy of policy branch miners—none of which are economically rational under normal competitive market conditions.

---

## Demonstrating the mechanism: `444_airdrop.sh`

The `444_airdrop.sh` script in this repository demonstrates a concrete implementation of the duplicated spendability mechanism.

**How it works:**
- After BIP 444's policy layer activates at height H, the script constructs two conflicting transactions spending the same UTXOs.
- **Transaction A (legacy branch):** Includes an oversized OP_RETURN (>80 bytes). Valid under base consensus rules but violates BIP 444 policy.
- **Transaction B (policy branch):** Either omits the OP_RETURN or includes a compliant one (≤80 bytes). Valid under both base consensus and BIP 444 policy.
- Each transaction is broadcast to its respective branch.
- Once both transactions confirm, the holder has successfully spent the same UTXOs on both branches, obtaining duplicated coins on the weaker policy branch.
- Those duplicated coins can be sold on exchanges that list the BIP 444 token, extracting value from the policy branch.

**Key point:** This is not about "rewriting history" or "rolling back past blocks." This is about **post-activation divergence** between the policy branch (which enforces the additional censorship policy layer starting at height H) and the legacy branch (which continues to follow base consensus rules only). That divergence makes the fork economically exploitable.

---

## Obvious disclaimer

- Do not run the script in this repo unless you know what you're doing.
- I'm not liable for anything that happens as a result of using the code in this repo.
- This research is intended to illuminate the economic and governance implications of BIP 444's proposed architecture, not to encourage exploitation.
