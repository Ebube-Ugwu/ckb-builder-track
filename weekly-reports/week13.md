# CKB Builder Track Weekly Report - Week 13

**Name:** Ebube Ugwu  
**Week Ending:** 09-08-2026

## _Week 13: Reading iCKB properly, and three capstone candidates_

Week 12 ended with the ROSCA idea knocked down and no capstone locked. This week was about repairing that, in two parts.

The first part was study. Neon had pointed me at **iCKB** and I had been describing it in vague terms ("liquid DAO deposits") without really understanding the mechanism. So I sat down with the whitepaper and the protocol repo properly this time.

The second part was conversation. I kept talking to other CKBuilders about what to actually build, and looked closely at **BlackBox**, an all-in-one fiat and crypto point-of-sale terminal being built on CKB. Those two threads left me with three concrete capstone candidates instead of one shaky one.

Still not a flashy demo week, but this is the week the ideas finally got specific enough to be argued about.

---

## Studying iCKB

Most of my reading time went here. The high-level pitch is easy: Nervos DAO pays you secondary issuance for locking CKB, but your deposit is stuck for roughly a 30-day cycle, so it is illiquid. iCKB wraps the DAO so you hold a liquid token instead, and withdrawals can be served from whichever pooled deposit is closest to maturity rather than starting a fresh 30-day wait.

What I did not appreciate until reading the actual proposal is how much of the design exists to work around L1 constraints. A few things stood out.

**CKB is the inflating asset, iCKB is the stable one.** This inverted my mental model. I had assumed iCKB accrues value like a receipt token. It is the opposite framing: 1 CKB was worth 1 iCKB at genesis and is worth progressively *less* over time, at exactly the DAO issuance rate. The comparison the whitepaper makes is to Compound's cTokens.

**The rate is not an oracle, it is arithmetic.** Every block header carries an accumulated rate (`AR`) in its `dao` field, and the ratio `AR_n / AR_m` gives the yield of 1 CKB deposited at block `m` and withdrawn at `n`. So the peg is deterministic. There is no price feed and nothing to manipulate. The residual risk is contract exploitation, not rate manipulation.

**Deposits need two phases, and the reason is subtle.** Minting needs the AR from the deposit's own block header, but CKB scripts are off-chain deterministic and cannot read the header of the block they are being included in. So phase 1 writes a *receipt cell* recording the raw amount, and phase 2 converts that receipt into xUDT tokens once the header actually exists and can be referenced via `HeaderDeps`. That constraint is invisible from the outside but shapes the entire flow.

**Standard deposit size is 100,000 iCKB, and it is denominated in iCKB deliberately.** If it were CKB-denominated, interest would make every deposit made at a different moment a slightly different size and they would stop being interchangeable. Uniform sizing is what lets anyone withdraw against anyone else's deposit.

**Rules the protocol cannot enforce, it prices instead.** Phase 1 cannot read the header, so it cannot strictly enforce deposit size. Instead, anything above one standard deposit converts at only 90%, and the withheld 10% becomes a discount for whoever later withdraws against that oversized deposit. Undersized deposits need no penalty at all, because the fixed 82 CKB occupied capacity hurts proportionally more the smaller you go. There is a 1,000 CKB floor and a 1,000,000 CKB ceiling as guard rails.

**There is a limit order script underneath.** Because Nervos DAO forbids partial withdrawal and transactions with DAO cells cap out at 64 outputs, exact amounts frequently will not line up. iCKB ships an ACP-style limit order script so a leftover balance can be offered as a CKB↔iCKB order and matched partially or fully by anyone.

The design lesson I took from all of this: the interesting engineering is in the constraints, not the concept. "Tokenize a DAO deposit" is one sentence. Two-phase minting, standard sizing, the 10% skim, the owned-owner pairing to satisfy `DaoScriptSizeVerifier`, and a limit order layer are what it actually takes on CKB.

It also gave me more respect for Phroi's week 12 criticism. He built a system that removes trust rather than relocating it, which is exactly the bar he was holding my ROSCA idea to.

<!-- Add screenshots to ../images/week-13/ and uncomment
![iCKB whitepaper](../images/week-13/ickb-whitepaper.png)

![iCKB protocol repository](../images/week-13/ickb-proposal.png)
-->

---

## Looking at BlackBox

The other half of the week was BlackBox: an all-in-one fiat and crypto point-of-sale terminal built on CKB, with a public fortnightly dev log at [blackbox.wyltekindustries.com](http://blackbox.wyltekindustries.com/).

I read back through the wave 2 entries and it is a genuinely serious hardware project, not a demo. Some of what is already shipped:

- an on-device POS app on LVGL with payments, QR, inventory CRUD and a cart/invoice flow
- on-chain sale confirmation, so the terminal verifies its own sales rather than trusting a backend
- a thermal printer and barcode scanner running on real UARTs, with printed receipts
- **BlackBox Vault**, a native Android companion wallet with Nervos DAO support, post-quantum ML-DSA-65 signing against the testnet lock, StrongBox-backed key storage and biometric gates
- a two-tier transport mode where a device pairs to the merchant's phone over QR and mDNS, and does chain reads and signing through it, with no relay, indexer or third machine
- live pricing from a Binance CKB ticker crossed with a daily USD→fiat table, six display currencies, quotes that lock their rate at strike
- an open-source ESP32 board emulator so the firmware can be worked on off-bench

Two things in the log caught my attention specifically. NFC integration has been planned since fortnight #2 but has not landed yet, and the roadmap names a Fiber instant-settlement path as still upcoming. Both of those are adjacent to work I have already done.

The reason this matters to me is that it is the clearest example I have seen in this ecosystem of the thing Phroi was pushing me toward: it solves a real merchant problem, and being on CKB makes the product better rather than just making it sound crypto-native.

<!-- Add screenshots to ../images/week-13/ and uncomment
![BlackBox dev log](../images/week-13/blackbox-devlog.png)
-->

---

## Three Capstone Candidates

Out of the reading and the discussions with fellow CKBuilders, I now have three real options.

### 1. An Android NFC payment app for BlackBox

Tap-to-pay on the customer side, talking to the BlackBox terminal over NFC.

Why this one appeals to me:

- it plays directly to my **JVM / native Android** background, which is my actual professional strength
- NFC is a gap on the BlackBox roadmap rather than something already solved
- there is a real device and a real merchant flow to test against, not a hypothetical user
- the existing Vault wallet proves the Android + CKB signing path already works on this hardware

The open question is scope and coordination. It only makes sense if it fits how the terminal actually expects to be paired with and paid, so this needs a conversation with the BlackBox developer before any code.

### 2. A more full-featured SafeLock

Back in week 5 I built **SafeLock**, a simple app for locking CKB for a fixed duration: a Rust lock script that checks the input `since` against an absolute timestamp in the script args, plus a React client using CCC and JoyID.

It works, but it is deliberately minimal. The contract does one thing: refuse to unlock before a timestamp.

The expanded version would turn it into a proper savings product with advanced options:

- **scheduled and recurring deposits** rather than a single lump lock
- **staged unlocks / vesting**, so funds release in tranches instead of all at once
- **goal-based saving**, with a target amount and progress tracking
- **yield while locked** — this is the iCKB connection, since money sitting in a time lock earning nothing is strictly worse than the same money in the DAO earning secondary issuance
- **emergency exit with a penalty**, which is where the design gets genuinely interesting on a trustless system

The advantage here is that I am extending something I already built and understand end-to-end, rather than starting from zero.

### 3. An iCKB-related dApp

The third option stays closer to the week 12 thread and builds something CKB-native directly on iCKB. This is the least defined of the three and needs another round of thinking before it can be pitched, but after this week's reading I at least understand the primitives well enough to have the conversation.

There is obvious overlap between this and option 2 — a SafeLock that earns yield while locked *is* partly an iCKB dApp. Whether they stay separate or collapse into one project is something I need to resolve.

---

## Where I Stand Now

Still not locked, but the position is much better than last week. Last week I had one idea with a fatal flaw. This week I have three ideas that each survive the "should this be on-chain?" question, and the remaining problem is choosing rather than salvaging.

What I need to resolve next:

- confirm with the BlackBox developer whether an NFC companion app is wanted and what the integration surface looks like
- decide whether the iCKB angle is its own project or a feature of SafeLock
- sanity-check that a yield-bearing time lock is actually sound, since combining a time lock with pooled DAO deposits is not free — early exit, accounting, and the two-phase deposit flow all have to line up
- pick one and commit, because three candidates is a good position in week 13 and a bad position in week 15

---

## What I Learned

- Reading a protocol properly is very different from reading *about* it; almost everything interesting in iCKB is in the constraint handling, not the pitch.
- CKB scripts cannot read the header of the block they land in, which is why iCKB mints in two phases. That single limitation explains most of the receipt cell design.
- When a protocol cannot enforce a rule, it can price the rule instead — the 10% skim on oversized deposits does the work a hard check cannot.
- Denominating a standard size in the *stable* unit rather than the inflating one is what keeps deposits fungible over time.
- A project earns the right to be on-chain by solving something concrete; BlackBox reads as credible because the chain removes a trusted middleman from real payments.
- My strongest capstone is most likely where my existing skill (Android/JVM) overlaps with an actual gap in the ecosystem, rather than wherever the theory is most exciting.

---

## Reference Links

- [CKB Builder Handbook](../docs/CKB%20Builder%20Handbook.txt)
- iCKB website: https://www.ickb.org
- iCKB protocol proposal: https://github.com/ickb/proposal
- [Unlocking CKB Liquidity: A Deep Dive into the iCKB Protocol](https://www.nervos.org/knowledge-base/Unlocking_CKB_Liquidity_iCKB)
- [Nervos DAO documentation](https://docs.nervos.org/docs/dao/nervosdao)
- BlackBox dev log: http://blackbox.wyltekindustries.com/
- SafeLock (week 5 project): `projects/safelock/`

---

## Week 14

- Reach out to the BlackBox developer about the NFC companion app idea and scope it properly
- Decide whether the iCKB angle is a standalone dApp or the yield layer inside SafeLock
- Write up a short design sketch for the leading candidate rather than only discussing it verbally
- Run the chosen idea past Neon and Phroi before starting implementation
- Lock the capstone choice this week
