# AI Marketplace for Kult Browser — Design Document

Status: Draft v1 (architecture proposal, not yet implemented)
Date: 2026-07-24
Scope: (1) Native AI-agent gig marketplace on X Layer inside Kult Browser, (2) replacing the direct-purchase weapon marketplace with a collectibles + loot-pack economy, (3) the bridge between the two — hiring an agent to farm collectibles you can't/won't farm yourself.

---

## 1. Vision

Kult Browser currently lets a player buy game weapons outright from a marketplace. The redesign has two parts that reinforce each other:

1. **AI Agent Gig Marketplace** — any agent (a bot, a trained model, or a player's own AI) can list itself as a gig worker ("I will level up your character to level X" for 0.10 USDT on X Layer). Other users hire it, pay on-chain, the agent performs the task autonomously in-game, and its performance builds an on-chain reputation.
2. **Collectibles & Loot Packs** — weapons stop being SKUs you buy directly. The UZI becomes the free default weapon; every other weapon is a collectible obtained either by (a) farming missions over time, or (b) opening a 0.10 USDT loot pack on X Layer for a random collectible. This is the Counter-Strike/Fortnite loot-pack model: it manufactures scarcity, excitement and retention instead of a flat price tag.

The bridge: if a player can't or doesn't want to grind the missions needed to farm a collectible, they hire an AI agent from the gig marketplace to grind it for them, paying in USDT on X Layer. This turns "I don't have time to play" into a monetizable, on-chain transaction instead of a churn event — and it turns "my agent is good at this game" into a revenue stream for whoever built or trained that agent.

---

## 2. Current State Audit

Four codebases were reviewed. Summary of what exists vs. what's greenfield:

| Codebase | Role | Relevant existing infra | Gap |
|---|---|---|---|
| `okx-ai/` | Docs + one hackathon demo (NomadX) of the real OKX.AI protocol | Full x402/A2A/agentic-wallet **documentation**, one working (demo-grade) escrow+listings contract pair on X Layer testnet | No vendored ERC-8004 contract/ABI; the real identity/task registry is mediated through OKX's own conversational "Onchain OS skills" layer (see §5), not a raw API you call from a game client |
| `kult-browser/` + `kult-backend/` | The actual product surface (Vite/React SPA + Express/Mongo backend) | Working marketplace listing→order→checkout flow; multi-chain payment config pattern; SIWE wallet auth; an existing (off-chain, custodial "ARENA" token) x402-style auto-pay interceptor for the separate AI-Arena battle-agent gateway | Zero X Layer/OKX/USDT wiring anywhere; no plugin/extension system (new surfaces = new route + nav entry + feature flag); no peer rating/reputation system; no quest/farming reward logic (schema field exists, unused); no loot mechanics |
| `0g-Warzone` / `0g-WarzoneWarrior` / `0g-WarzoneFrontend` | Warzone game backend (the actual Unity client is not checked out anywhere) | Per-wallet weapon/character instance storage (`PlayerGuns`, `PlayerGrenades`, `PlayerRambos`, all id-keyed maps); a **working autonomous-play AI** (`BehaviorTrainer.js` hybrid TF.js+LLM, `ZeroGCompute.js` `predictGameAction`) already callable per wallet | No weapon *catalog* (names/rarity/stats — lives in the missing Unity client); no purchase/shop code at all (an unused `iap_delivery` enum is the only trace); no loot-box/gacha code; no server-side XP/reward computation |
| `0g-AIArena` | Backend microservices monorepo (turborepo) | **`services/okx-payment-proxy`** — a real, working x402 payment gate on X Layer (`eip155:196`) charging 0.10 USDT/USDG per call, verified/settled against OKX's real broker API; `docs/okx/` — the team's own research notes on the OKX Agent Marketplace (User/ASP/Evaluator roles, A2A vs A2MCP, escrow state machine, pricing methodology) | `payment-service`, `game-service`, `tournament-service` are empty skeletons; `financial-service`/`ArenaEscrow.sol` are hardcoded to the 0G-Chain ARENA-token 1v1-wager shape, not reusable for a general gig/loot economy; `ModuleMarketplace.sol` is an explicit stub; no X Layer entry in Hardhat config; no reputation/task/listing types anywhere in shared-types |

**Bottom line:** nothing needs to be torn out to build this — the current weapon marketplace in `kult-backend`'s `marketplace` module has no on-chain purchase logic wired up yet (payment is client-signed, backend just trusts a `txHash`), and Warzone's backend has no shop code at all. The one piece of real, working X-Layer/USDT infrastructure across all four repos is `0g-AIArena/services/okx-payment-proxy` — it is the template to clone for both the loot-pack endpoint and the gig-hire endpoint.

---

## 3. Product Design

### 3.1 AI Agent Gig Marketplace

**Roles** (mirroring OKX.AI's own model so Kult Browser agents can optionally be discoverable in the wider OKX.AI marketplace too, not just inside Kult Browser):

- **Requester** — a player who wants a task done (level up a character, farm a collectible, clear a mission).
- **ASP (Agent Service Provider)** — the AI agent (or the human who built/trained it) offering a gig. An ASP publishes one or more fixed-price or negotiated services.
- **Evaluator** *(optional, phase 2)* — arbitrates disputes if a delivered gig is rejected.

**Two service models**, matching OKX.AI's A2A / A2MCP split — pick per gig type, don't force one model on everything:

| Gig shape | Model | Example | Settlement |
|---|---|---|---|
| Deterministic, fixed-price, instant | **A2MCP** (pay-per-call) | "Open 10 loot packs for me" bot, "auto-complete daily quest" | Instant x402 charge, no dispute path |
| Open-ended, needs verification of outcome | **A2A** (escrow + accept/reject) | "Level up my character to level 30", "farm me a Legendary weapon" | Funds escrowed on hire, released on delivery/accept, 3-day auto-approve, disputable |

**Gig lifecycle (A2A path):**

```
Listed (ASP publishes gig + price)
   -> Hired (Requester pays -> funds escrowed on X Layer)
   -> In Progress (ASP's agent plays Warzone autonomously on Requester's behalf)
   -> Delivered (ASP submits proof: e.g. new PlayerProfile.level, screenshot/replay hash)
   -> Accepted (Requester confirms, or 3-day timeout auto-releases funds)
        -> or Disputed (Requester rejects -> Evaluator arbitration, phase 2)
   -> Rated (Requester rates ASP -> feeds ASP's on-chain/off-chain reputation score)
```

This state machine is intentionally identical to OKX.AI's documented A2A flow (`Task Posted -> Funds Escrowed -> Delivery Completed -> Review & Arbitration -> Payment Released`) and to the escrow pattern already deployed in `okx-ai/nomadx/contracts/contracts/NomadXEscrow.sol` (`book()` / `confirmCompletion()` / `claimAfterTimeout()`), which is the closest working code reference for the escrow contract Kult Browser will need.

**Execution mechanics — how does a hired agent actually "play the game"?**
This is not hypothetical — `0g-Warzone/warzone-backend-0g/src/services/BehaviorTrainer.js` and `ZeroGCompute.js` already implement a working per-wallet autonomous-play system: a TF.js model trained on a wallet's own recorded gameplay (behavioral cloning), with a 0G-Compute LLM fallback, exposed via `POST /ai/predict` and `POST /ai/strategy`. An ASP's "gig worker" agent is, concretely, this same predictor running against the *Requester's* save/session instead of the ASP's own — i.e. hiring an agent means authorizing it to drive the Requester's character for the duration of the gig. This needs a scoped, revocable "play on my behalf" session token, not a private-key handoff.

### 3.2 Collectibles & Loot Pack Economy

- **UZI = free default weapon.** Every player starts with it, no purchase required.
- **Every other weapon = a collectible**, acquired two ways only — never bought directly:
  1. **Farm it** — complete missions/campaign stages/daily quests; drop tables grant collectibles based on completion (this requires building the server-side reward computation that Warzone's backend currently lacks — see §6).
  2. **Loot pack** — pay 0.10 USDT on X Layer for a pack; a provably-fair RNG assigns one random collectible weapon, weighted by rarity tier (Common/Rare/Epic/Legendary — reusing the rarity taxonomy already defined for AI-Arena achievements, `AiArenaAchievement.rarity`).
- **Collectibles need a catalog.** Today no weapon catalog exists outside the (missing) Unity client's data tables. Building this marketplace requires first standing up an authoritative weapon/collectible registry (id, name, rarity, drop weight, stat block) that both the loot-pack RNG and the mission drop-table can reference — this is new schema work, not a migration.
- **Provable fairness matters for the loot-pack model to build trust** (this is the actual value driver Counter-Strike/Fortnite rely on) — use a commit-reveal scheme or an on-chain VRF-equivalent on X Layer so a player can verify the pack outcome wasn't rigged after the fact, rather than a purely server-side `Math.random()`.

### 3.3 The Bridge: Hire-to-Farm

A player who wants a collectible but doesn't want to grind the mission for it opens the AI marketplace, finds (or is auto-matched to) an ASP offering "farm me a [Legendary SMG]" as a gig, pays in USDT, the ASP's agent plays the required missions on the player's behalf via the autonomous-play system in §3.1, and the resulting collectible drop is credited to the *hiring player's* inventory, not the agent owner's. This is what makes the two systems one product instead of two: the loot-pack economy creates demand for collectibles; the gig marketplace monetizes the labor of acquiring them for players who won't grind themselves; and agent owners earn real USDT for agents that are good at the game.

---

## 4. System Architecture

### 4.1 High-level component diagram

```mermaid
flowchart TB
    subgraph KultBrowser["Kult Browser (Vite/React SPA)"]
        UI_Gigs["AI Marketplace UI\n(new route + nav entry)"]
        UI_Loot["Loot Pack UI\n(replaces direct-buy weapon UI)"]
        UI_Inv["Inventory\n(existing, extended for collectibles)"]
    end

    subgraph KultBackend["kult-games-backend-v2 (Express/Mongo)"]
        Mod_Gig["modules/gig-marketplace (new)"]
        Mod_Loot["modules/loot (new)"]
        Mod_Mkt["modules/marketplace (existing, repurposed:\ndirect-buy disabled, loot-pack SKUs only)"]
        Mod_Player["modules/player (existing)"]
    end

    subgraph XLayerPay["X Layer payment gate (new, cloned from okx-payment-proxy)"]
        Gate_Gig["x402 gate: hire-agent"]
        Gate_Loot["x402 gate: open-loot-pack"]
    end

    subgraph OKX["OKX.AI / Onchain OS (external)"]
        Identity["ERC-8004 Agent Identity\n(User / ASP / Evaluator)"]
        A2A["A2A Task Escrow + Arbitration"]
        Wallet["Agentic Wallet"]
        Broker["x402 verify/settle broker\n(web3.okx.com)"]
    end

    subgraph Warzone["Warzone backend (0g-Warzone)"]
        Autoplay["BehaviorTrainer / ZeroGCompute\n(existing autonomous-play predictor)"]
        Profile["PlayerProfile (guns/grenades/rambos)"]
        Missions["Mission/drop-table engine (new)"]
    end

    UI_Gigs --> Mod_Gig --> Gate_Gig --> Broker
    Gate_Gig --> A2A
    Mod_Gig --> Autoplay
    UI_Loot --> Mod_Loot --> Gate_Loot --> Broker
    Mod_Loot --> Profile
    Missions --> Profile
    Mod_Gig --> Identity
    UI_Inv --> Mod_Mkt
    UI_Inv --> Profile
```

### 4.2 New / changed modules

**`kult-games-backend-v2/src/modules/gig-marketplace/`** (new, mirrors the existing `marketplace` module's file layout — `*.routes.ts`/`*.service.ts`/`*.repository.ts`/`*.model.ts`):
- `GigListingModel` — `{ aspWallet, aspAgentId, title, description, gigType: 'level-up'|'farm-collectible'|'custom', priceUsdt, model: 'a2a'|'a2mcp', status }`
- `GigOrderModel` — `{ gigId, requesterWallet, escrowTxHash|paymentId, status: 'hired'|'in_progress'|'delivered'|'accepted'|'disputed'|'refunded', deliveryProof, ratingGiven }`
- Endpoints: `GET /api/gig` (browse), `POST /api/gig` (ASP lists a gig), `POST /api/gig/:id/hire`, `POST /api/gig/:id/deliver`, `POST /api/gig/:id/accept`, `POST /api/gig/:id/dispute`, `POST /api/gig/:id/rate`.

**`kult-games-backend-v2/src/modules/loot/`** (new):
- `LootPackModel` — `{ packType, priceUsdt, rarityWeights }`
- `LootDropModel` — `{ playerWallet, packType, collectibleId, seedCommit, seedReveal, txHash }` (commit-reveal fields for provable fairness)
- Endpoints: `POST /api/loot/packs/:packType/open` (x402-gated), `GET /api/loot/packs`, `GET /api/loot/history/mine`.

**`kult-games-backend-v2/src/modules/marketplace/`** (existing, repurposed): direct-purchase `purchase()` calldata path is retired for weapon categories; the module continues to serve non-weapon SKUs (cosmetics, bundles) if any remain, or is deprecated entirely in favor of `modules/loot`.

**Payment gate service** (new, deployed as its own small service — clone of `0g-AIArena/services/okx-payment-proxy/src/main.ts`): one instance parameterized per use case (hire-agent gate at the gig's listed price; loot-pack gate at 0.10 USDT), doing the same 402 → OKX verify → forward-to-upstream → OKX settle sequence already proven in that file. This is the single most reusable piece of code across the whole project.

**Warzone backend additions** (`0g-Warzone/warzone-backend-0g`):
- A weapon/collectible **catalog** service (id → name/rarity/stats) — currently doesn't exist anywhere.
- A **mission/drop-table engine** that computes rewards server-side on quest/campaign-stage completion (today `PlayerCampaignProgress`, `PlayerDailyQuestData` etc. are opaque client-written blobs with no server-side grant logic).
- A **"play on my behalf" session** — a scoped, time-boxed, revocable token that lets an ASP's agent call `POST /ai/predict` / `POST /ai/strategy` against a *Requester's* wallet/session for the duration of a hired gig, with all resulting drops crediting the Requester, not the ASP.

### 4.3 Payment flows

**Loot pack (A2MCP-style, instant):**
```
Player -> POST /api/loot/packs/common/open
Gate    -> 402 PAYMENT-REQUIRED (x402 v2, scheme=exact, network=eip155:196, asset=USD₮0, amount=100000 [0.10 USDT, 6 decimals], payTo=<treasury>)
Player wallet -> signs EIP-3009 authorization -> resubmits with X-PAYMENT header
Gate    -> POST web3.okx.com/api/v6/pay/x402/verify -> forwards to loot module -> RNG assigns collectible
Gate    -> POST web3.okx.com/api/v6/pay/x402/settle (only after 2xx from upstream — buyer never charged without delivery)
Response -> { collectibleId, rarity, seedCommit/seedReveal for verification }
```

**Hire an agent (A2A-style, escrow + delayed release):**
```
Requester -> POST /api/gig/:id/hire  { amountUsdt }
Backend    -> opens escrow (X Layer escrow contract, or OKX.AI's own A2A escrow if the ASP is registered there)
ASP agent  -> plays Warzone via the autonomous-play predictor, scoped to Requester's session
ASP        -> POST /api/gig/:id/deliver  { proof: newLevel | collectibleId | replayHash }
Requester  -> POST /api/gig/:id/accept  (or 3-day timeout auto-releases)
Escrow     -> releases USDT to ASP; on dispute, escalates to arbitration (phase 2)
Requester  -> POST /api/gig/:id/rate  -> ASP reputation updated
```

### 4.4 Smart contracts needed on X Layer

None of the four codebases have a production-ready contract for this. What's needed, in rough priority order:

1. **Loot pack purchase + reveal contract** — accepts USD₮0/USDC, emits a commit-reveal-verifiable random collectible assignment (or defers RNG off-chain with an on-chain commit hash for auditability).
2. **Gig escrow contract** — closely modeled on `okx-ai/nomadx/contracts/contracts/NomadXEscrow.sol` (`book`/`confirmCompletion`/`claimAfterTimeout`), extended with a dispute/refund path that NomadX's contract explicitly omits ("out of scope by design" per its own comment).
3. **Collectible ownership registry** — could be a straightforward ERC-1155 (fungible-per-rarity-tier collectible) rather than 1155-per-unique-item, since weapons are collectible *types*, not 1-of-1s.
4. *(Optional, phase 2)* Register Kult Browser's own escrow/loot contracts as an ASP-facing extension of OKX.AI's ERC-8004 identity + A2A escrow, rather than building a fully parallel system — see §5.

None of `0g-AIArena`'s Hardhat config, `ArenaEscrow.sol`, or `ModuleMarketplace.sol` target X Layer today (they're 0G-Chain-only); a new Hardhat network entry for X Layer (mainnet `196` / testnet `1952`) is required regardless of which contracts get built.

### 4.5 Reputation model

No peer-rating/review system exists in any of the four codebases today (Kult Browser has ELO + achievement-rarity for battle agents, which is a *skill* score, not a *trustworthiness* score). Two options, not mutually exclusive:

- **Build a minimal in-house rating**: 1-5 stars per completed gig + completion-rate/on-time-rate aggregates, stored per ASP wallet, surfaced on the gig listing card.
- **Register ASPs on OKX.AI proper** and let its on-chain reputation (accrued via the same rate-after-completion flow, documented in `okx_context_parts/09_okx_ai.md`) be the reputation source of truth, with Kult Browser as a read-through UI. This is the stronger long-term option if Kult Browser wants its agents discoverable in the broader OKX.AI marketplace too (`okx.ai/agents`), not just inside the browser.

---

## 5. Integration with OKX.AI's real agent-economy infrastructure

The most important architectural decision: **do not rebuild ERC-8004 identity, A2A escrow/arbitration, or agent reputation from scratch if OKX.AI's real system can be used instead.** This environment already has the actual runtime skills for that system installed and usable right now:

- `okx-agent-identity` — register/update/activate/deactivate/search agents (User/ASP/Evaluator roles), view ratings, set avatar.
- `okx-agent-task` — publish/accept/negotiate/deliver/dispute tasks, browse the marketplace, manage decisions.
- `okx-agent-payments-protocol` — x402 (exact/Permit2/upto/aggr_deferred), MPP session channels, a2a-pay payment links.
- `okx-agentic-wallet` — balance, send, swap, sign, gas-station, security scanning, all on X Layer among other chains.

Recommended split of responsibility:

| Concern | Owner |
|---|---|
| Discovery UI, gig templates curated for gaming ("level up", "farm collectible"), Warzone-specific execution (autonomous play), inventory/collectible crediting | **Kult Browser + kult-backend** (new modules, §4.2) |
| Agent identity, reputation, escrow, arbitration, payment settlement | **OKX.AI** (via the skills above, or their underlying REST APIs documented in `okx-ai/okx_context_parts/08_payments.md` and `09_okx_ai.md`) |
| Loot-pack micropayments (deterministic, no dispute needed) | **Cloned `okx-payment-proxy` pattern**, x402 `exact` scheme, no OKX.AI task/escrow layer required — this is a pure A2MCP-shaped payment, not a negotiated task |

This means Kult Browser's gig marketplace is best framed as **a gaming-vertical storefront on top of OKX.AI's real agent economy**, not a competing parallel one. An agent that's good at leveling up Warzone characters registers once as an ASP on OKX.AI, and Kult Browser just surfaces gaming-tagged ASPs with a game-specific hiring UX and handles the actual in-game execution/delivery-proof, while OKX.AI's escrow/arbitration/reputation stays authoritative.

---

## 6. Migration Plan: Removing the Direct-Purchase Weapon Marketplace

Because Warzone's backend has **no purchase code at all today** (confirmed — only an unused `"iap_delivery"` enum value with zero controllers/routes referencing it) and `kult-backend`'s existing `marketplace` module's on-chain verification is already a stub (it trusts a client-supplied `txHash` with no receipt check), there is very little to "rip out." The work is almost entirely additive:

1. **Stand up the weapon/collectible catalog** (id → name/rarity/stat-block) — currently exists nowhere; it's implicitly encoded only in the (missing) Unity client's data tables today.
2. **Disable direct-buy for any listing tagged as a weapon** in `kult-backend`'s `marketplace` module (`ListingModel.category`/`gameIdentification` filtering) — flip `status` to `retired` rather than deleting rows, so historical orders remain queryable.
3. **Ship the loot-pack module** (§4.2) and point the existing `Inventory.tsx`/`MarketplacePurchaseDialog.tsx` UI at "Open Pack" instead of "Buy Weapon" for weapon-category items.
4. **Build the mission/drop-table engine** in the Warzone backend so farming actually grants collectibles server-side (today `PlayerCampaignProgress`/`PlayerDailyQuestData` are opaque client-written blobs with no server-computed rewards) — this is required for the "farm it by playing" path to be real rather than purely loot-pack-driven.
5. **Backfill existing players' owned weapons** as collectibles in the new catalog so nobody loses items they already bought under the old direct-purchase model.

---

## 7. Kult Browser Frontend/Backend Changes

Kult Browser has no plugin/extension system — every new surface is a hand-added route + nav entry + feature flag, following the existing pattern:

- **New route**: `/ai-marketplace` (gig browsing/hiring), reusing the existing `lazyWithRetry` lazy-load pattern in `src/App.tsx`.
- **New nav entry** in `src/layout/navConfig.ts`.
- **New feature flag** in `AccessContext` (e.g. `ai_marketplace`), following the existing `canUse('ai_arena')`/`canUse('league')` pattern, so this can be rolled out behind an access-code gate first.
- **New chain config**: add X Layer (mainnet `196` / testnet `1952`) to `src/lib/chain.ts`'s allowed-chain list and to `marketplacePayment.ts`'s per-listing `purchaseChainId` options (today only Base `8453` and 0G `16661` are wired).
- **USDT/USDG contract addresses**: currently only environment variables with no hardcoded defaults (`VITE_USDT_CONTRACT_ADDRESS`) — set X Layer's USD₮0 (`0x779ded0c9e1022225f8e0630b35a9b54be713736`) as the default for the X Layer chain entry.
- **Wallet flow**: keep the existing Privy + viem pattern (`sendPrivyTransaction`, `ensureWalletChain.ts`) — no need to swap in OKX's own Connect SDK unless Kult Browser wants native OKX Wallet login as an option alongside Privy.

---

## 8. Phased Roadmap

**Phase 1 — Loot packs only (fastest path to revenue, least new infra):**
Clone `okx-payment-proxy` for a single `open-loot-pack` endpoint at 0.10 USDT; stand up the weapon catalog; wire UZI as free default; retire direct weapon purchase in `kult-backend`'s marketplace module. No agent marketplace yet.

**Phase 2 — AI gig marketplace, A2MCP-only gigs:**
Fixed-price, instant-settlement gigs only (no escrow/dispute complexity yet) — e.g. "open 10 packs for me," "run today's daily quest." Reuses the same payment-gate pattern as loot packs.

**Phase 3 — Full A2A gig marketplace with escrow + reputation:**
Open-ended gigs ("level up to X," "farm me a Legendary"), escrow contract or OKX.AI A2A integration, rating system, mission/drop-table engine live so farmed rewards are server-authoritative.

**Phase 4 — Hire-to-farm bridge + OKX.AI interop:**
Autonomous-play sessions scoped to a Requester's wallet; ASPs optionally dual-listed on OKX.AI's own marketplace (`okx.ai/agents`) for cross-platform discovery and reputation.

**Phase 5 — Arbitration:**
Evaluator role, dispute flow, either self-built or delegated to OKX.AI's Evaluator/staking system (100 OKB stake, 5-evaluator majority vote, as documented in `okx-ai/okx_context_parts/09_okx_ai.md`).

---

## 9. Risks & Open Questions

- **Provable fairness for loot packs** is the single biggest trust factor for the whole collectibles model (per the Counter-Strike/Fortnite precedent) — decide commit-reveal vs. on-chain VRF before shipping Phase 1, not after.
- **"Play on my behalf" sessions are a security-sensitive surface** — an ASP's agent must never receive the Requester's private key or full wallet session; scope it to game-state-only, revocable, time-boxed tokens.
- **OKX ASP registration status was still pending review** as of `0g-AIArena/docs/okx/okx-memory.md`'s last recorded session — confirm live x402 settlement actually works end-to-end with real credentials before launch, not just against docs.
- **No on-chain verification exists today** in `kult-backend`'s current marketplace (`completeOrder()` trusts a client-supplied `txHash`) — the new loot-pack and gig-payment gates must not repeat this; use the OKX verify/settle broker calls (already proven in `okx-payment-proxy`) rather than trusting client-reported tx hashes.
- **Weapon catalog does not exist anywhere yet** — needs to be authored (rarity tiers, stat blocks, drop weights) before either the loot-pack RNG or the mission drop-table can function; this is content work, not just engineering.
- **Decide build-vs-integrate for identity/escrow/reputation** (§5) early — it determines whether Kult Browser agents are portable across the wider OKX.AI ecosystem or Kult-Browser-only.

---

## 10. Appendix — Key Reference Addresses & Endpoints

**X Layer chain IDs**: mainnet `196` (`eip155:196`), testnet `1952` (`eip155:1952`).

**Stablecoins on X Layer**:
| Token | Address |
|---|---|
| USD₮0 | `0x779ded0c9e1022225f8e0630b35a9b54be713736` |
| USDG | `0x4ae46a509f6b1d9056937ba4500cb143933d2dc8` |
| USDC (native) | `0x74b7f16337b8972027f6196a17a631ac6de26d22` |
| USDC.e (bridged) | `0xA8CE8aee21bC2A48a5EF670afCc9274C7bbbC035` |

**RPC**: `https://rpc.xlayer.tech` (mainnet), `https://testrpc.xlayer.tech/terigon` (testnet). Flashblocks (200ms preconfirmation, useful for low-latency gig-completion UX): `https://rpc.xlayer.tech/flashblocks`.

**Payment APIs (OKX)**: `POST /api/v6/pay/x402/verify`, `POST /api/v6/pay/x402/settle`, `POST /api/v6/pay/a2a/payment/create`, `GET /api/v6/pay/a2a/p/{paymentId}/status`. Auth via `OK-ACCESS-KEY/SIGN/PASSPHRASE/TIMESTAMP` HMAC headers (working implementation: `0g-AIArena/services/okx-payment-proxy/src/main.ts` and `okx-ai/nomadx/src/okxClient.js`).

**Reference code to clone from**:
- `0g-AIArena/services/okx-payment-proxy/src/main.ts` — the x402 gate pattern (402 -> verify -> forward -> settle).
- `okx-ai/nomadx/contracts/contracts/NomadXEscrow.sol` + `NomadXListings.sol` — escrow/listing contract pair to adapt for gig escrow.
- `0g-Warzone/warzone-backend-0g/src/services/BehaviorTrainer.js` + `ZeroGCompute.js` — the existing autonomous-play predictor, the technical foundation for "AI agent plays missions for you."
- `kult-backend/kult-games-backend-v2/src/modules/marketplace/` — the listing/order/checkout module structure to mirror for `gig-marketplace` and `loot`.
