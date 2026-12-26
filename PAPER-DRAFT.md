# Guardrails Before Grants: Capped Delegation for AI Agent Payments on Open, Interoperable Payment Networks

**Agung Premana** — independent practitioner-researcher, Indonesia
GitHub: [agungvg](https://github.com/agungvg) · Prototype: [OrbitPay](https://github.com/agungvg/orbitpay-agent) · Live demo: https://orbitpay-agent.vercel.app

*Working draft prepared for the Interledger Foundation Call for Papers (Phase 1 abstract selection, deadline 17 January 2027). If selected, this draft will be developed into the 6,000–8,000-word full paper for the 15 July 2027 first-draft deadline. Traction is honestly zero: no production users, no mainnet volume. Evidence is a reproducible public testnet run.*

---

## 1. Introduction: agents can pay; who says how much?

AI agents increasingly need to spend: API credits, datasets, compute, creator tips, supplier invoices. The naive design — hand the agent a hot wallet key or card credential — makes every prompt injection, buggy tool call, and runaway loop a potential drain. The opposite design — a human approves every payment — destroys the point of delegation at machine speed and micropayment scale.

The missing primitive is **capped delegation**: an owner authorises an agent to pay, inside limits the owner wrote, to destinations the owner approved, for purposes that are recorded and verifiable, with an instant off-switch and an auditable receipt. This paper asks how far open, interoperable payment standards already take us toward that primitive, what a working prototype teaches about the gaps, and what a minimal standards profile should add.

The stakes are inclusion-shaped. The World Bank Global Findex 2025 finds about 1.3 billion adults still lack a financial account, with roughly half concentrated in eight economies including Indonesia [1][2]. For an Indonesian *warung* (micro-shop), creator, or freelancer, payments are a patchwork: cash, bank transfer, e-wallets, QR acceptance, and increasingly digital-asset rails. An agent confined to one closed platform deepens platform dependence. An agent that pays across networks under owner limits could let a micro-merchant delegate routine purchasing without surrendering the till. That is precisely the future open payments standards exist to enable — if delegation is safe.

**Research questions.**
RQ1. What guardrails does agent payment delegation require, derived from a concrete threat model?
RQ2. Which of those guardrails are already expressible in Open Payments / GNAP grants, and which are not?
RQ3. What minimal, optional *capped-delegation profile* of Open Payments would close the gap without forking the standard?
RQ4. What would adoption require in a low-value, mixed-connectivity micro-merchant context such as Indonesia?

## 2. Background: the open stack

**Interledger Protocol (ILPv4, IL-RFC-27)** routes packets of value across independent ledgers via connectors; **STREAM (IL-RFC-29)** is the transport protocol that chunks a payment into packets with flow control and two-phase prepare/fulfil semantics [3][4][5]. ILP deliberately does not negotiate payment terms; that is the application layer's job.

**Open Payments**, stewarded by the Interledger Foundation, is that application layer: wallet addresses identify accounts, *incoming payments* and *quotes* set terms, and *outgoing payments* instruct the sender's account-servicing entity (ASE) to move funds [6][7]. **Rafiki** is the open-source reference implementation packaging an ILP connector, accounting, admin APIs, and the Open Payments API for ASEs [6][7].

**Authorisation is GNAP** (Grant Negotiation and Authorization Protocol, IETF RFC 9635), not OAuth, with requests signed via HTTP Message Signatures (RFC 9421) [8][9]. The detail that matters for agents: an outgoing-payment grant can carry **`limits`** — a maximum `debitAmount` or `receiveAmount`, optionally over a repeating **`interval`** (ISO-8601 repeating interval, e.g. monthly for three months) — and the resource server must enforce those limits on every outgoing-payment creation [10][11][12]. A client can thus be authorised to spend up to a ceiling per period *without* interactive consent per payment. Web Monetization already uses this pattern for continuous micropayments to websites [11].

That is capped delegation in embryo. The question is whether amount-and-interval is enough. Practitioner evidence says no.

## 3. Threat model and derived guardrails

| # | Threat | Example | Guardrail derived |
|---|---|---|---|
| T1 | Prompt injection | Web page instructs agent to pay attacker | Destination allowlist; purpose requirement |
| T2 | Runaway loop | Retry bug pays 1,000× | Per-transaction cap **and** period cap; kill switch |
| T3 | Honest-but-wrong agent | Pays 10× intended amount (decimal slip) | Per-transaction cap in exact minor units; quote binding |
| T4 | Credential/tool compromise | Stolen agent key used directly | Bounded blast radius: caps + allowlist limit loss; instant revocation |
| T5 | Purpose laundering | Payment later re-described as something else | Cryptographic binding of intent (payee, amount, purpose, invoice) to settlement |
| T6 | Audit vs privacy tension | Owner must prove one field, not expose all | Selective-disclosure receipts |
| T7 | Owner loss of control | No way to stop delegation now | Kill switch / grant revocation, observable to owner |

Two design principles follow. **Evaluate before signing:** a denied intent must never become a signed transaction — denial is a decision, not a failed payment. **Exact money arithmetic:** caps computed in integer minor units (stroops, cents), never floats, so boundary cases cannot drift.

## 4. Practitioner evidence: OrbitPay

OrbitPay is the author's open-source guardrailed agent wallet (Stellar testnet by default; mainnet only by explicit config) [13]. An agent (via CLI or Model Context Protocol tools) proposes an intent `{to, amount, asset, purpose, invoice}`; a declarative owner policy is evaluated before signing:

- per-transaction cap and daily cap (exact integer-stroop arithmetic),
- destination allowlist, allowed-asset list, mandatory purpose, expiry,
- kill switch halting all payments,
- machine-readable denial codes (`PER_TX_CAP`, `DAILY_CAP`, `NOT_ALLOWLISTED`, `KILL_SWITCH`, …),
- allowed intents canonically SHA-256 hashed, digest bound as the transaction memo hash,
- receipts committing each field as `sha256(salt | field | value)` with independent 128-bit salts for selective disclosure — honestly labelled salted commitments, **not** zero-knowledge proofs.

![Figure 1 — OrbitPay evaluate → bind → settle → receipt flow](figures/fig1-flow.svg)

*Figure 1. Denied intents are never signed. Allowed intents are hash-bound into settlement; receipts disclose field-by-field.*

### 4.1 Reproducible testnet run

Policy: 25 XLM per transaction, 30 XLM per day, one allowlisted vendor. Accounts generated locally, friendbot-funded. Full record: `evidence/testnet-evidence.json` in the prototype repo; re-verified read-only against Horizon on 26 Dec 2026 (`allOk: true`) [13].

| Step | Intent | Decision | Settlement |
|---|---|---|---|
| 1 | Pay vendor 5 XLM, "API credits for research agent", inv-2026-001 | ✅ OK | Ledger 6432239, tx `738aa699…4918110`, memo binding verified |
| 2 | Pay vendor 40 XLM | ⛔ `PER_TX_CAP` | Never signed |
| 3 | Pay non-allowlisted account 5 XLM | ⛔ `NOT_ALLOWLISTED` | Never signed |
| 4 | Pay vendor 5 XLM, kill switch on | ⛔ `KILL_SWITCH` | Never signed |
| 5 | Pay vendor 12.5 XLM, "Dataset license", inv-2026-005 | ✅ OK | Ledger 6432240, tx `7ec8854c…63d68c`, memo binding verified |
| 6 | Pay vendor 20 XLM (17.5 spent) | ⛔ `DAILY_CAP` (37.5 > 30) | Never signed |

*Table 1. Two settled, four denied-before-signing. Explorer: stellar.expert/explorer/testnet/tx/\<hash\>.*

Selective disclosure demo: amount, asset, purpose, tx hash, ledger, network revealed and verified (`valid: true`); payer, payee, invoice, intent hash, timestamp stayed hidden [13].

### 4.2 Honest limits

Testnet XLM only; **zero production users, zero mainnet volume, zero revenue**. Policy/spend state is a local JSON file — right for a single-host agent, not a multi-writer treasury; production enforcement should anchor policy in the ASE (Open Payments grant) or a smart account so the counterparty side enforces it too. Receipts are salted commitments, not ZK. Guardrails bound a misbehaving agent using a working key; a compromised host is out of scope beyond blast-radius limits. This is mechanism evidence, not adoption evidence — which is why the paper's contribution is a standards profile and adoption analysis, not a traction claim.

## 5. Gap analysis: prototype guardrails vs Open Payments grants

![Figure 2 — Where each guardrail lives today](figures/fig2-gap.svg)

*Figure 2. Amount/interval limits are standard; allowlist, purpose binding, kill switch, and selective receipts are not.*

| Guardrail | In Open Payments / GNAP today? | Notes |
|---|---|---|
| Period spending ceiling | ✅ Yes | Grant `limits.debitAmount`/`receiveAmount` + `interval`; resource server enforces [10][12] |
| Recurring delegation without per-payment consent | ✅ Yes | Future-payments grant pattern; Web Monetization precedent [11] |
| Signed, scoped client identity | ✅ Yes | GNAP + RFC 9421 HTTP Message Signatures [8][9] |
| Per-transaction ceiling distinct from period ceiling | ⚠️ Convention only | A single-payment grant can bound one payment, but a standing grant's limit is per-interval aggregate; no distinct per-tx field in the guides reviewed |
| Destination allowlist | ❌ No standard expression | Grant `identifier` scopes the *sender* wallet; no payee allowlist in reviewed guides |
| Purpose / invoice binding | ❌ No | Incoming-payment metadata exists, but no verifiable binding of purpose into settlement proof |
| Owner kill switch | ⚠️ Partial | Token/grant revocation exists in GNAP lifecycle; no owner-facing, observable "halt all agent delegation now" semantics specified |
| Selective-disclosure receipt | ❌ No | Payment resources are readable by authorised clients; no field-level commitment/disclosure format |
| Machine-readable denial codes | ⚠️ Partial | API errors exist; no agent-oriented denial taxonomy (`PER_TX_CAP` etc.) for agent self-correction |

*Table 2. Mapping as of the Open Payments guides reviewed December 2026. "No" means no standard expression found in those sources, not impossibility.*

The pattern is clear: Open Payments already solved *how much per period*. Agent safety additionally needs *to whom, for what, at most how much at once, stoppable now, and provable afterwards*.

## 6. Proposal: a capped-delegation profile for Open Payments

An optional profile — implementable by an ASE once, usable by any compliant agent, on any ledger ILP reaches — adding five elements to the outgoing-payment grant:

1. **`limits.perTransactionAmount`** alongside existing debit/receive + interval limits, enforced by the resource server (T2, T3).
2. **`limits.allowedReceivers`**: list of wallet addresses (or address patterns) the grant may pay; empty = unrestricted, preserving today's behaviour (T1, T4).
3. **Purpose binding**: outgoing payment carries `purpose` + optional invoice reference; ASE returns a settlement proof committing to the canonical intent hash, verifiable by anyone holding the intent (T5). On ILP, the STREAM/condition machinery already binds fulfilment to terms; the profile standardises the *intent* commitment exposed to owners/auditors.
4. **Delegation kill switch**: a grant-level `suspended` state, owner-toggleable via the ASE, immediately failing new outgoing payments with a distinct error, and queryable by the agent so it stops retrying (T2, T7).
5. **Selective-disclosure receipt**: standard field-commitment format (salted hashes as in OrbitPay, upgradeable to ZK later) issued per outgoing payment, with a verify operation (T6).

Plus a small **denial-code taxonomy** so agents can self-correct (`PER_TX_CAP`, `PERIOD_CAP`, `RECEIVER_NOT_ALLOWED`, `DELEGATION_SUSPENDED`, …) instead of retrying blindly.

None of this forks ILP or GNAP: it is grant `limits` vocabulary + resource-server enforcement duties + a receipt format — exactly the layer Open Payments already standardises. The alternative — every agent platform inventing private guardrails inside a closed wallet — recreates silos and leaves micro-merchants choosing between unsafe delegation and no delegation.

## 7. Indonesia: where this would actually be used

Three grounded use cases, all low-value and high-frequency: (a) a warung agent reordering stock from allowlisted suppliers under a daily cap, paying across e-wallet/bank/QR-accepting endpoints via interoperable rails; (b) a creator's agent paying for editing tools, datasets, and collaborator splits under a monthly grant, with receipts for tax/audit; (c) a freelancer's agent settling small software invoices in the currency the vendor accepts, quote-bound so the receive amount is exact [10].

Adoption requirements, honestly stated: an ASE/wallet provider in-market implementing Open Payments (the binding constraint — standards without a local ASE are paper); agent platforms speaking GNAP-signed Open Payments instead of proprietary wallet APIs; cap-setting UX a non-technical owner can understand ("at most Rp50.000 per purchase, Rp300.000 per day, only these three suppliers, stop anytime"); and regulatory clarity on delegated machine spending — who is liable when an agent pays wrongly inside its caps, and what records satisfy consumer-protection and AML obligations when the payer is software. Offline/low-connectivity work matters too: a kill switch and cap check must degrade safely when the owner is offline but the agent is not, which argues for ASE-side enforcement (the profile above) over device-side policy files (OrbitPay's current, honestly limited design).

## 8. Research agenda and evaluation plan (full paper)

If selected, the full paper will: (1) formalise the threat model and profile specification with worked grant examples; (2) implement the profile against a local Rafiki/Open Payments test setup and report conformance-style tests (each guardrail: allowed case, denied case, denial code); (3) run a small cap-setting usability study with Indonesian micro-merchants/creators (comprehension of per-tx vs period caps, allowlist mental model); (4) analyse liability/record-keeping questions for delegated machine payments with Indonesian and comparative regulatory sources; (5) publish all artefacts open-source under CC BY-compatible terms, per program rules [1].

Success criteria are deliberately modest and checkable: a specification an ASE engineer could implement without asking the author questions; tests that fail when a guardrail is removed; usability findings reported whether flattering or not.

## 9. Conclusion

Open Payments' grant limits are the right foundation for agent payments — amount-and-interval delegation, GNAP-authorised and signature-bound, over ILP's ledger-agnostic routing. But agents need five more words in the vocabulary: *to whom, for what, at most how much at once, stop now, prove it later*. A capped-delegation profile supplying those words would let a warung owner, a creator, or a freelancer delegate spending to software without delegating away control — on open rails, not inside one platform's walls. Guardrails first; then grants.

## References

[1] Interledger Foundation. *Call for Papers.* Applications 4 Dec 2026–17 Jan 2027, 23:59 ET; $5,000/paper; abstract 1,000–1,500 words + bibliography, cover letter, CV; no academic affiliation required; full paper 6,000–8,000 words, CC BY. https://www.interledger.org/grant/call-for-papers/
[2] World Bank. *Global Findex Database 2025* (79% account ownership 2024; ~1.3B adults without an account; Indonesia among eight economies concentrating half). Via [1].
[3] Interledger Foundation. *Interledger Architecture*, IL-RFC-1. https://interledger.github.io/rfcs/0001-interledger-architecture/
[4] *Interledger Protocol version 4*, IL-RFC-27. https://interledger.github.io/rfcs/
[5] *STREAM*, IL-RFC-29. https://interledger.github.io/rfcs/
[6] Interledger Foundation. *FAQ* (ILPv4, Open Payments, Rafiki). https://www.interledger.org/faq/
[7] Interledger Foundation. *Simple Rafiki Integration Guide*, 26 Mar 2026. https://interledger.org/blog/simple-rafiki-integration-guide/
[8] Richer & Imbault. *GNAP*, IETF RFC 9635, Oct 2024.
[9] *HTTP Message Signatures*, IETF RFC 9421, Feb 2024.
[10] Open Payments. *Send recurring remittances with a fixed debit amount* (`limits.debitAmount` + `interval`). https://openpayments.dev/guides/recurring-remittance-fixed-debit/
[11] Open Payments. *Get an outgoing payment grant for future payments.* https://openpayments.dev/guides/outgoing-grant-future-payments/
[12] Open Payments. *Resource server* (grant-limit enforcement duties). https://openpayments.dev/implement/resource-server/
[13] Premana, A. *OrbitPay — guardrailed agent payments on Stellar* (open source, MIT). Repo https://github.com/agungvg/orbitpay-agent · demo https://orbitpay-agent.vercel.app · testnet evidence `evidence/testnet-evidence.json`, re-verified 26 Dec 2026.
[14] Interledger Foundation. *The Lifecycle of an Interledger Packet*, 5 Feb 2025. https://interledger.org/blog/ilp-packet-lifecycle/
[15] Open Payments. *Create an outgoing payment grant request.* https://openpayments.dev/sdk/grant-create-outgoing/

*All web references verified 26 December 2026. No reference is cited for a claim it does not support; gap-analysis "not found" statements are scoped to the guides reviewed.*
