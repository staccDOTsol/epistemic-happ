<a href="https://fullstacc.fun"><img src="https://fullstacc.fun/hero.svg" alt="FullStacc Radio — Night Shift 24/7. Listen live." width="100%"></a>

▶ **[Listen live — FullStacc Radio 24/7](https://fullstacc.fun)** · [Embed the player](https://fullstacc.fun/embed) · [Stream URL](https://fullstacc.fun/stream)

---

# The Epistemic Resonance Protocol

### Disagreement with a name on it.

**The cost of producing a plausible claim collapsed. The cost of checking one
did not.** So what is scarce is no longer information — it is *attributable
disagreement*. This is a protocol that **stores typed disagreement instead of
scores, cannot delete anything, and publishes its own failure rates.**

It runs on Holochain: every participant holds their own source chain, signs
their own promises, and keeps the raw record. A critique carries a *type*, not
a score. A retraction is an append, never an erasure — and the pilot has
already produced one, an author withdrawing a claim after a participant's
critique.

*A general theory of dimensional preservation across digital–physical
boundaries — architecture, implementation and operating manual.*

---

**Released:** v0.3.7 (desktop app) · **Protocol version:** 11 · **Runs on:** Holochain 0.7.0 (hdi 0.8.0)  
**Status:** Pilot live since 2026-11-09 — two operators, claims and critiques crossing the DHT, and one author retraction after a participant's critique. HRR Compressor still deferred.  
**Licence:** MIT OR Apache-2.0, at your option — see [Licence](#licence)  
**Document updated:** 2026-11-30

> **Live figures are on the site, not here, and that is deliberate.** PR counts,
> harness counts and function counts move every day; duplicating them in two
> places is how the two disagree. The site's numbers are checked against this
> tree by `scripts/check-site-claims.mjs` on every push, so they are the ones to
> trust. The claims in *this* file are checked too — `scripts/check-prose-claims.mjs`
> exists because §6.6 once said the suite held nineteen harnesses when it held
> sixty-four.

---

> ### Start here — the argument, in a form you can read in five minutes
>
> **[stateofintent.github.io/epistemic-happ](https://stateofintent.github.io/epistemic-happ/index.html)**
>
> Three pages: what the protocol is for and why the problem is shaped the way
> it is, [how it works](https://stateofintent.github.io/epistemic-happ/how-it-works.html),
> and [where it sits](https://stateofintent.github.io/epistemic-happ/where-it-sits.html)
> among the things it is adjacent to. Its counted claims are checked against
> this tree by `scripts/check-site-claims.mjs`, so the numbers on it are the
> numbers here.
>
> **This README is the operating manual, not the introduction.** It is long on
> purpose — it carries the architecture, the code walkthrough and the build
> instructions. If you are deciding whether any of this is worth your time,
> read the site first.

---

> ### Just want to run it?
>
> **[Download the desktop app](https://github.com/StateofIntent/epistemic-resonance-desktop/releases/latest)**
> — Windows, macOS and Linux, each carrying its own Holochain conductor. No
> Rust, Node, or terminal needed. See [INSTALL.md](INSTALL.md) first: the
> builds are unsigned, so macOS needs one Terminal command to open them, and
> there are three other things worth knowing before you install.
>
> Everything below is for working on the code.

---

## Table of Contents

1. [What This Is](#1-what-this-is)
2. [The Five Pillars](#2-the-five-pillars)
   - [2.7 Running inside Moss — the host surface](#27-running-inside-moss--the-host-surface)
3. [The Architecture Stack](#3-the-architecture-stack)
4. [How It All Connects](#4-how-it-all-connects)
5. [Code Walkthrough](#5-code-walkthrough)
6. [Build & Run Instructions](#6-build--run-instructions)
7. [The Theory in Plain Language](#7-the-theory-in-plain-language)
8. [Glossary](#8-glossary)
9. [Roadmap](#9-roadmap)

---

## 1. What This Is

**The cost of producing a plausible claim collapsed. The cost of checking one
did not.** That inverts what is scarce: not information, but *attributable
disagreement* — an objection with a name on it, a type, and a record that
cannot be quietly removed.

This is not a social media app and not a blockchain project. It is a protocol
that **stores typed disagreement instead of scores, cannot delete anything, and
publishes its own failure rates.** A claim carries its history, its critiques
and its evidence; a critique carries a *type* — experiential, methodological,
logical, phenomenological — and never collapses to a like or a score; and every
agent runs their own node and signs their own promises.

### A note on what this document used to lead with

**Earlier versions of this section defined the protocol against Twitter**, as a
one-way funnel into the DHT. That framing is retired, for two reasons. The
protocol was always platform-agnostic — the transduction argument is about
*any* low-dimensional channel and never depended on which one — and the Twitter
integration itself was dropped as a direction when the API stopped being free,
which made it not worth maintaining for one platform.

**What has NOT changed is the schema, and saying so matters more than tidying
the prose.** `Mew` is still a live entry type (`dna/integrity/src/lib.rs`), and
`twitter_id: String` is still a *required* field on two of them. That is not an
oversight: removing a field is an integrity change, and in this project an
integrity bump is a **relaunch rather than an upgrade** (`docs/integrity-bump-plan.md`
§4), so the Twitter-shaped parts of the schema stay until something else forces
a fork. The live bridge work has moved to **aichat.fyi** (`bridge/src/aichat.ts`,
read half merged and verified against 610 live posts). Read the Twitter material
below as the worked example it is, not as the project's purpose.

### The Problem It Solves

Current platforms flatten human knowledge into 1D metrics:
- A 10-year rehabilitation protocol → 280 characters → engagement metric → "trending"
- Each hop is lossy compression. By the time it reaches the receiver, the information is gone.
- Moderation is algorithmic — AI that doesn't understand context deletes heterodox but true insights.
- Reputation systems (karma, followers) judge the speaker, not the statement.

### The Solution

A protocol that:
1. **Preserves full context** — every claim carries its history, its critiques, its evidence
2. **Types all critiques** — experiential, methodological, logical, phenomenological — never flattening to a like/dislike
3. **Makes agents sovereign** — each runs their own node, makes their own promises, controls their own data
4. **Bridges without flattening** — an external platform is raw stimulus; the DHT is cortical processing; the bridge is a transducer, not a pipe. The argument is about impedance ratios, not about any one platform
5. **Evolves like biology** — domains are membranes, critique types speciate, dead knowledge atrophies naturally

---

## 2. The Five Pillars

### 2.1 Holochain — The Substrate

**What it is:** An agent-centric, sharded distributed hash table (DHT) where each agent has their own immutable source chain.

**Why it matters:**
- No global blockchain — each agent is a sovereign cell with its own membrane
- Source chains are **worldlines** — a complete, cryptographically signed history of everything that agent has ever said
- The DHT is the **extracellular matrix** — shared space where agents interact without losing sovereignty
- Gossip protocol is **wave propagation** — information ripples through the network organically

**Key concept from CEPTR:** `call_zome` is not a function call. It is a **ligand-receptor interaction** — one agent sends a signal; the zome's validation rules are the binding site; if the signal matches, the membrane opens and the cascade begins.

**In this design:**
- `Claim`, `Critique`, `Evidence` are entry types (excitations of the field)
- `LinkTypes` are synaptic connections (couplings between nodes)
- `Source chain` is the agent's worldline through semantic spacetime
- `Validation rules` are the physics — what can exist, what cannot

### 2.2 Semantic Spacetime (Mark Burgess + SSTorytime) — The Geometry

**What it is:** A framework where autonomous agents make **voluntary promises** that create a geometry — a curved manifold where "distance" between claims is determined by promise compatibility, not physical proximity.

**Why it matters:**
- In traditional systems, time is a global clock and space is a flat feed
- In Semantic Spacetime, time is **causal ordering of promises** and space is **domain/modality compatibility**
- A claim in `LumbarRehab` with `Experiential` modality is at a specific coordinate: `(domain, modality, author, time)`
- Two claims can have identical content but different coordinates — meaning depends on context
- A point in semantic spacetime is an **agent**, not an event: unlike Einstein's spacetime, where a point is an event something happens *at*, semantic spacetime's points are the agents themselves — an atom, a human, and a computer are the same kind of point, just at different scales. Agents are the quanta the geometry is quantized into; nothing smaller than an agent gets its own coordinate.

**SSTorytime** is Mark Burgess' reference implementation — a graph database with N4L (Notes for Learning) as its query language and 3D visualization.

**In this design:**
- `Membrane` entries are regions of shared promise geometry
- `Domain` tags are spatial coordinates
- `CritiqueMode` is the receptor type (which frequency of vibration)
- `WorldlineTrace` is the agent's trajectory through the manifold
- N4L export serializes the DHT graph for SSTorytime visualization

**The no-imposition axiom, resolved:** Promise Theory's actual claim is narrower than "nothing can ever act on an agent against its will" — an agent's behavior is autonomous by construction, so no other agent can literally force an outcome, only issue a promise (including a threatening one) that the target agent then chooses how to respond to. This is why a dictator doesn't formally violate the axiom either: compliance under threat is still a choice, just one with an engineered cost attached. That means "no imposition" cannot, by itself, be the thing that distinguishes this protocol's design from a dictator's — something more specific has to do that work. What actually does it here: nobody can force what content exists on the DHT, force a claim to disappear, or force a reader's interpretation of it (Invariants #1, #2, #6 — Appendix A). The protocol can only shape which choices are cheap or expensive (SWO temporal friction, §2.3; attestation tenure, §2.6), never which choice an agent is permitted to make. A metabolic-cost account-creation scheme was considered early in this design and rejected for exactly this reason — see §2.3's sybil-resistance discussion.

### 2.3 SWO (Stacc) — The Economic Topology

**What it is:** An Arbitrum Orbit L3 where each new L4 chain is launched via **burn-to-deploy**. Bridge latency between chains acts as a natural rebalancer — spreads persist because cross-chain arbitrage is non-atomic.

**Key insight:** Stacc didn't fight physics with code. He **used physics**:
- Bridge latency = temporal separation that preserves information spreads
- Burn-to-deploy = metabolic cost that makes launch events irreversible and meaningful
- Fragmentation = the feature, not the bug — thin pools create high-resolution price fields

**In this design:**
- The **Twitter bridge** uses temporal separation (not instant sync) to preserve epistemic spreads
- A tweet doesn't instantly become a validated critique — the delay is the **binding time** of the receptor
- The **cost to create a domain** (attention/effort, not tokens) is the metabolic cost that filters noise
- **Mesh topology** between domains (cross-domain critique links) creates the same multi-pool structure — `get_cross_domain_critiques` (§9, Phase 4) makes this real and queryable rather than just descriptive
- **SynapticLink and Critique creation are both rate-limited per agent** (§5.2–5.3, "SWO temporal friction") — a rolling-window cap on how many of each one agent can create, enforced both as a fast coordinator-side pre-check and, more importantly, as real DHT validation via `must_get_agent_activity` in the integrity zome. That DHT-side check bounds its activity walk using a **WorldlineTrace checkpoint** the validator discovers independently on the author's own chain, rather than an arbitrary fixed depth — an agent who checkpoints regularly gets a precisely-bounded (and cheaper) validation walk; one who never does falls back to a flat safety cap. This is the first concrete, implemented instance of "cost, not score": it makes mass-produced critique/adoption links slow rather than gating them by identity or reputation.
  **What this is not:** temporal friction bounds *per-identity throughput*, and nothing more. It does not raise the cost of creating a new agent identity at all — `SYNAPTIC_LINK_MAX_PER_WINDOW = 20` means one agent gets 20 links/hour, but 10,000 agents get 200,000 links/hour between them, with no sybil-specific mechanism slowing that down. Calling this "what defends the protocol against sybil farming" (an earlier draft of this document did) was an overclaim worth correcting explicitly, in the same spirit as this project's other VERIFICATION STATUS caveats: this is a **spam defense**, not **sybil resistance**, and the two are different properties. **Sybil resistance is currently open** — no mechanism in this codebase raises the cost of identity creation itself. The mitigation available today is containment at the read layer: `get_effective_conductance` (§2.6) computes each `SynapticLink`'s decay- and reinforcement-weighted strength at read time, so a flood of un-reinforced sybil links measurably fades toward zero without needing to be deleted or blocked — but it's not automatically applied everywhere; a caller has to actually call it and choose what to do with the result. A caller who wants to discount unattested activity more directly now has `AttestationPolicy` (§2.6): an explicit, **opt-in** parameter to `get_discourse_health`, never a protocol default. A protocol-level, hardcoded attested/unattested filter was considered and deliberately not built — applied automatically, that would itself be a canonical, comparative one-bit reputation signal, which Invariant #1 rules out. `AttestationPolicy` threads that needle by staying entirely in the caller's hands: omit it and nothing changes from before it existed; supply it and you're stating your own trust policy, not asking the protocol to compute one for you (see the Invariant #1 discussion in Appendix A). `AttestationGrant` (§2.6) sharpens this one further step: an agent's *ability to vouch* for someone else now costs something real — a tenure bar (you must have belonged to the membrane a while) and a rate limit (only so many grants per window), both enforced by DHT validation, not just advisory. This still doesn't touch the cost of *creating* an identity — a fresh sybil can still be created for free — but it does mean a fresh sybil's own vouching carries no weight until it has been a member long enough, which raises the cost of a sybil farm's puppets being useful as attesters, even though the puppets themselves remain free to create.
  **The honest ceiling:** global sybil resistance requires a global scarce resource, which an agent-centric DHT deliberately doesn't have — that's the tradeoff this architecture makes on purpose, not an oversight. What *is* available for free is **containment** — and this passage called it "local sybil resistance" for a long time, which claims a stronger property than what is actually there. **Nothing in this protocol resists the creation of a sybil.** A membrane with a genuine founding population that actually resonates with new claims (via real `SynapticLink`s from real, established agents) is not protected because the attack is refused. It is protected because a membrane full of self-attested sybils has no links from anyone outside it, so nobody ever traverses into the ring. The entries are created successfully, they are valid, and they sit there — **unreachable rather than rejected**. A reader who asked "so is it sybil resistant locally?" was being answered *yes* by a phrase that meant something else. The outcome falls out of the topology (Invariant #2) rather than needing to be separately engineered, which is precisely why the name matters: a property nobody built is also a property nobody can tune, and calling it resistance invites exactly the wrong expectation about what happens when it is leaned on. **And there is a third thing, which is neither of these two and is the one that was eventually built:** a *per-reader* scarce resource. A reader's declared root set (`AttestationPolicy::require_attestation_from`, §4.4's lens, reaching index reads since `get_membrane_claims`) is scarce for a reason the global case cannot borrow — there is no transaction that adds you to somebody else's root set — and being per-reader rather than global is exactly why it needs no centre. It bounds a flood for a reader who names roots and for nobody else, which is weaker than resistance and stronger than containment. See `docs/sybil-cost-and-the-root-set.md`.
  **Containment holds for traversals. It does not hold for index lookups** — the caveat that makes the distinction load-bearing rather than pedantic, and the reason the paragraph above cannot simply be re-worded and left alone. You arrive at a claim by following `SynapticLink`s from something you already hold, and a ring with no inbound links is never reached that way. `get_claims_by_domain` is **not** that kind of read: it is answered from the by-domain index directly, without walking anything, and `Claim` creation carries no friction by design — a decision §9's currency entry examined on purpose and kept, on the reasoning that `Claim` only ever extends its own author's anchor. So a sybil flood pollutes that listing in full, and containment does nothing whatsoever about it. §9's currency entry reaches the same place from the other end, recording that claim-flooding remains possible and that the right shape of a fix is a **read-layer lens** rather than friction on the generative act — but for a long time neither passage mentioned the other, so each one read as narrower than the pair actually is. Stated as one sentence: **containment for what you traverse to, nothing for what you look up.**
  **Why identity creation was never made to cost something, on purpose:** an earlier design direction considered exactly the obvious fix — a metabolic token cost to spin up a new agent identity, mirroring SWO's own burn-to-deploy pattern above. It was evaluated and deliberately rejected, not for infeasibility but because charging for identity would impose a real cost as the price of an agent simply existing — the same imposition the no-imposition axiom rules out (§2.2's "no-imposition axiom, resolved" note), for reasons that have nothing to do with tokens specifically. The friction mechanisms that did ship (SWO temporal friction above, attestation tenure in §2.6) all raise the cost of a specific *act* an already-existing agent chooses to take, never the cost of the agent coming into being at all — that distinction is the actual boundary this design holds to, not a placeholder for "not implemented yet."

### 2.4 Correlative Witness (inspired by Mattereum) — The Binding Layer

**What it is:** A pattern *inspired by* **Mattereum's** use of **Ricardian contracts** — a concept introduced by **Ian Grigg** in 1996, for the Ricardo payment system and named after David Ricardo: a legal agreement that is simultaneously human-readable and machine-parseable, cryptographically identified by the hash of its own text. **Mattereum (Vinay Gupta) is the application this design actually borrows from** — using them to bind *physical* assets to digital tokens with enforceable terms on both sides, which is the part that matters here.

*(The attribution is split deliberately. An earlier version of this line credited the Ricardian contract itself to Vinay Gupta; the concept is Grigg's and the physical-asset application is Mattereum's, and crediting the wrong half of that to the wrong party in the one section that borrows from both is exactly the sort of unchecked claim the rest of this document tries not to make.)*

**Important distinction:** Our bridge is **not** a Ricardian contract in the strict sense — there's no human-signed agreement, no legal enforceability, and no obligation on Twitter's part. What we borrow from Mattereum is the *shape* of the idea: a **binding layer** that preserves the irreducible complexity of the thing being bridged, rather than flattening it. We call our version a **correlative witness** — a deliberately more modest, more accurate name for what the bridge actually does.

**In this design:**
- The **bridge service** creates a correlative witness between Twitter and Holochain
- It doesn't convert the tweet into a DHT entry — it creates a **correlation**, recorded durably on the Holochain side
- The witness is **asymmetric**: Holochain remembers the correlation permanently; Twitter has no awareness of or obligation toward it, and can delete the tweet at any time
- Even if Twitter deletes the tweet, the DHT preserves the `BridgeRecord` — proof the correlation existed, not an enforceable claim that it must persist
- The bridge preserves **provenance** — who said what, when, in what context

### 2.5 OpenZoo (HRR) — The Holographic Index

**What it is:** Holographic Reduced Representations (Plate 1995) — a mathematical technique for binding vectors via circular convolution, creating fixed-size superpositions that can be queried via inverse convolution.

**Key insight:** The brain doesn't store memories as discrete files. It stores them as **distributed superpositions** across neural populations. HRR mimics this.

**In this design:**
- `WorldlineTrace` has **hooks** for HRR (`trace_payload`, `binding_key`) — currently `None`
- When implemented, each agent's source chain will be compressed into a **holographic vector**
- Peers can **unbind** this vector to find relevant time periods without traversing the full chain
- The trace works **today** as a simple period-boundary index (table of contents)
- HRR is an **optimization**, not a requirement

**Critical constraint:** HRR runs **locally** on each agent's machine. Never as a centralized service. The DHT remains the single source of truth.

**What the oracle is permitted to be:** a receiver, not a truth engine. A tuner resonates with signal at a given wavelength; it does not decide what's true. **HRR is the index — it sorts retrieval. The DHT is the store — it preserves payload. The trace never touches what a claim says.** This is why HRR being deferred (§9 Roadmap, Phase 3) costs this design nothing structurally: the role was always "find relevant periods faster," never "adjudicate content" — the exact distinction that kept the EVA-era version's math from ever being load-bearing on anything the protocol actually claims is true.

**Two distinct HRR use cases, not one — worldline binding vs. neighborhood binding:** everything above describes *worldline binding* — one agent's source chain compressed into a single vector, indexed by time, answering "when did this agent say things." That's the only shape Phase 3 (§9) currently commits to. A second, independent use case, surfaced in outside review of this design, is *neighborhood binding*: bind a single claim's local neighborhood — the claim itself, its evidence chain, its critique stack — into its own corpus, queried associatively rather than temporally, answering "what's near this claim" instead of "when did this agent speak." Both are legitimate applications of the same HRR math (Plate 1995 circular convolution/unbinding), but they compress different axes of the graph and neither implies the other. Nothing in this document currently commits to building neighborhood binding — see §9, Phase 3 — and it should be treated as its own roadmap item, not an implicit consequence of worldline binding shipping.

**The constraint neighborhood binding must satisfy, stated the same way §2.6 states testable constraints:**

| HRR concept | Constraint it implies | How to check it |
|---|---|---|
| Neighborhood binding is a *reading lens*, never a second record | A holographic summary is a pointer into the DHT, not a replacement for it | Every value returned by an HRR-recall function must carry the source `EntryHash`/`ActionHash` list it was unbound from; a recall result with no such list is a protocol violation, not a convenience shortcut |
| Retrieval is lossy by construction (HRR always is) | Approximate recall must never be presented as, or substitute for, an exact provenance query | Any caller-facing API that returns an HRR-recalled slice must be named and documented distinctly from `get_grounding_path`/`export_to_n4l` (§5.3), which remain the only exact, lossless reads |
| Self-correlated sybil clusters don't resonate outward | A probe over real, independently-created bindings should measurably fail to recall a claim whose only reinforcement comes from within its own sybil ring | Not yet testable — this is a predicted consequence of combining `get_effective_conductance`'s decay-without-rebinding (§2.6) with HRR's interference-based recall, not a built or verified mechanism; record it here as a design hypothesis to confirm once neighborhood binding exists, not as a current guarantee |

This keeps HRR consistent with Invariant #10 (Appendix A) for exactly the reason the existing text above already gives for worldline binding: HRR here is asked to be a receiver tuned to signal already present in the graph, never an engine that adjudicates what's true. A sybil ring that only cites itself is, in interference-memory terms, a self-correlated cluster no outside probe resonates with — the same fact §2.3 already states in graph language ("a membrane full of self-attested sybils has no links from anyone outside it"). Neighborhood binding doesn't add a new sybil defense; if built to the constraint above, it inherits the one the topology already provides.

**"Why compress at all — just feed max context" doesn't obsolete this, because it answers a different audience.** A natural objection to neighborhood binding: modern LLM context windows are large and growing; why build a retrieval lens instead of just handing an agent the whole relevant slice of the graph directly? That objection answers the *machine*-retrieval case, and even there only partly — a context window makes ingesting everything cheap, it doesn't make irrelevant content harmless once ingested, since a query can still be pulled toward noise sitting in that context whether or not compression was used to get it there. But the harder case this section exists for was never about machine context size at all — it's Dom's original question in the design conversation this repo tracks: "what would the spread of evidence look like to a normal person if they clicked on it? Would it be overwhelming?" A human reader does not get a bigger context window as compute gets cheaper. Neighborhood binding's actual job is presenting a bounded, relevant slice to *that* reader, and "just feed max context" has no answer to that case at all, regardless of how large machine context windows get.

**The decay argument for ignoring noise ("it'll never resonate, so don't bother filtering it") has a timing gap worth stating plainly.** `get_effective_conductance` (below) makes old, un-reinforced noise fade toward irrelevance without needing active filtering — but decay is a function of elapsed time, and a `SynapticLink` starts at its full initial conductance the moment it's created. Freshly created noise hasn't decayed yet by definition, so "it'll never hit" is a claim that becomes true over the link's half-life, not one that's true immediately. Nothing in this design currently accounts for that window — a reader (or a neighborhood-binding recall) querying shortly after a noise link is created can still retrieve it at close to full weight. This isn't a flaw unique to HRR; it's the same gap the decay-without-rebinding mechanism already has on its own, just newly relevant here because neighborhood binding would inherit it.

### 2.6 Fractal Impedance Matching — The Cross-Scale Rationale

**What it is:** RF engineering's answer to coupling two systems of very different scale without destructive reflection: an impedance-matching network (or a self-similar, fractal antenna geometry) so a signal crosses a large impedance ratio in graduated steps instead of one lossy jump. Deliberately *not* named after any specific named device — "impedance matching across scale boundaries" is the claim; nothing more specific than that is asserted, on purpose (see the naming note below).

**Why it's here:** an earlier design document for this project framed the whole protocol this way — Twitter's low-dimensional signal and the DHT's high-dimensional graph as two systems at wildly different "impedance," coupled through staged transduction rather than direct conversion. That framing was evaluated against this codebase and kept, but only for what it actually earns: **naming and topology that were already implemented, not new mathematics.** The EVA-era version's failure mode was committing schema to physics the implementation never actually computed (`f64`-valued "spectral distance," a versor-power scheme that didn't reconcile with its own core equation) — dressing arithmetic in vocabulary it hadn't earned. This section exists specifically to not repeat that: every row below is a mechanism that's already implemented, gets a name it didn't have before, and nothing is added that isn't real.

**What's already built, now named for what it is:**

| Impedance-matching concept | Already implemented as | Testable constraint it implies |
|---|---|---|
| Staged transduction (no direct coupling across a large impedance ratio) | `Mew` → `promote_mew_to_claim` — inbound content lands in a deliberately lightweight staging type and only reaches the `Claim` graph via an explicit, agent-initiated act | Any future external bridge (Mastodon, RSS, email) must land in a `Mew`-equivalent staging type, never write directly to `Claim` |
| Impedance boundary | `Membrane` — domain sovereignty, `required_promises` as the matching condition, now also gated on the creator's own `Constitution` (§9 roadmap) | A membrane's `required_promises` is the explicit statement of what must match to cross into it |
| Self-similar branching | `CritiqueSpecies` + `SpeciesToParent` — a recursive taxonomy with no privileged root | New species may attach to any existing one; the taxonomy has no fixed depth |
| Scale-invariant critique | `Critique.target: AnyLinkableHash` (was `target_claim: EntryHash`, Claim-only) — a Critique can target a Claim, another Critique, a Constitution, a Membrane, or a CritiqueSpecies; see `CritiqueTargetType` | The critique operation is identical at every level of the graph — critique-of-critique, or of the promises judging a claim, is a real, validated, N4L-exportable edge, not a special case |
| Conductance that actually moves | `LinkTypes::Reinforcement` + `get_effective_conductance` — see below | A `SynapticLink` nobody reinforces measurably decays; one somebody keeps reinforcing measurably doesn't |
| Subjective trust, not protocol reputation | `AttestationPolicy` — an opt-in parameter to `get_discourse_health`, never a default — see below | Two callers with different `AttestationPolicy`s can get different discourse-health numbers for the same domain; the protocol itself asserts neither is more correct |
| The right to confer costs something | `LinkTypes::AttestationGrant` + `grant_attestation` — tenure- and budget-gated vouching, DHT-enforced — see below | An agent who joined a membrane a minute ago cannot grant attestation within it, no matter how many times they try |
| Aggregates anchored to a real boundary, not a free-text label | `GetDiscourseHealthPayload.membrane: AnyDhtHash` (was `domain: String`) — see below | `get_discourse_health` can only be asked about a domain some real `Membrane` actually founded, never an arbitrary string nobody committed to |
| Ground as termination | `get_grounding_path` — see below | A claim's support chain either reaches real Evidence or it doesn't; the answer is visible on request, and nothing about creating, critiquing, or linking an ungrounded claim is blocked by it |
| The mismatch recorded as structure | `BridgeRecord.carried_fields`/`dropped_fields`/`original_length`/`excerpt_length` — see below | Given a `BridgeRecord`, a reader can see exactly which named fields of the original Mew/Claim made it into the tweet and which didn't — not just that some unspecified truncation happened |

**Scale-invariant critique, how it actually works:** `validate_critique` independently re-derives the target's real entry type from the DHT (the same probe-by-type pattern `bridge_link_type_for` uses) and rejects a Critique whose `target_type` field doesn't match reality — so the discriminator can't be spoofed, the same way `AgentToMembrane`'s tag-encoded agent can't be. The discriminator exists at all only because `ToN4L::to_n4l` is a pure function with no DHT access: it can't call `get()` to discover what `self.target` actually is, so `n4l_prefix_for_target_type` picks the correct alias prefix (`"claim"`, `"critique"`, `"constitution"`, `"membrane"`, or `"critiquespecies"`) from the validated field instead. `LinkTypes::TargetToCritique` (was `ClaimToCritique`) is one link type reused across all five target kinds — Holochain's link model doesn't care what entry type a link's base is, so this didn't need five separate link-type variants. `get_critiques_for_claim` was renamed `get_critiques_for` to match. `get_discourse_health`'s critique counting still only follows direct critiques of a claim, not transitively through critique-of-critique chains — a deliberate scope limit, not an oversight.

**Conductance atrophy, how it actually works:** the `f32` conductance written into a `SynapticLink`'s `LinkTag` at creation is now explicitly its *initial* value only — `LinkTag`s can't be mutated, so it never changes. What actually matters is `get_effective_conductance`, computed fresh on every call from two decaying contributions: the base conductance decaying since the link's own creation, plus one decaying contribution per `Reinforcement` link (a new link type — an agent calling `reinforce_synaptic_link` on a `SynapticLink`'s own `ActionHash` to record "I resonate with this," found via the new `find_synaptic_link` lookup, since `create_synaptic_link`'s return value isn't surfaced through `create_critique`). Both terms use `2^(-elapsed / half_life)` (a 30-day half-life by default) — exactly 1.0 at the moment of the event, exactly 0.5 one half-life later, and so on — so a reinforcement itself fades in significance the same way the base does, rather than permanently propping a link up. `Reinforcement` gets its own SWO temporal friction budget (separate from `SynapticLink`'s, since reinforcing is a cheaper, more casual act), enforced both coordinator-side and — the real, unbypassable layer — in `validate_create_link`, which also confirms a `Reinforcement`'s target is the reinforcing agent themselves (never claimed on someone else's behalf) and that its base really is a `SynapticLink` creation, not an arbitrary hash. This is the honest resolution to this project's own sybil-farming discussion: it's containment, not prevention — nothing here raises the cost of *creating* a `SynapticLink`, only the cost of one *staying load-bearing*. A flood of un-reinforced links stays fully present in the record (Invariants #6 and #9 — nothing deleted, atrophy required) but decays toward zero in any conductance-weighted read. Nine unit tests cover the decay math directly: the half-life lands exactly where claimed, decay is monotonic, un-reinforced links keep shrinking without plateauing, a recent reinforcement measurably lifts a decayed link, and an old reinforcement matters less than a recent one. Wiring `get_effective_conductance` into `get_discourse_health` as an actual filter is now done — see the Phase 1 roadmap bullet "`ConductancePolicy` shipped" — but the same wiring into other read paths remains a further step. **A timing gap worth stating plainly:** decay is a function of elapsed time, and a link starts at full initial conductance the moment it's created — "noise fades so it's safe to ignore" only becomes true over the half-life, not immediately. A freshly created noise link can still be retrieved at close to full weight by anything querying shortly after it appears; nothing here accounts for that window.

**AttestationPolicy, how it actually works:** agent A "directly attests" agent B — **where A and B are different agents, since open-work 1.27 excluded self at both layers on 2026-11-08** — if either (a) A has created a `SynapticLink` connecting to one of B's Claims — the same `SynapticLink` `create_critique` already makes for every critique, so this reads existing links rather than needing any new DHT writes — or (b) A has created an `AttestationGrant` for B within the membrane the check is scoped to (see below). `AttestationPolicy { require_attestation_from: Option<Vec<AgentPubKey>>, min_attestations: usize, max_attestation_depth: Option<u8> }` is a genuine, bounded web-of-trust check, not just a membership flag: with `max_attestation_depth > 0`, an attester who isn't in the trusted root set themselves still counts if *they're* attested (by either source) by the root set within one fewer hop — real transitive trust, computed by `count_attestations_pure`, a depth-bounded recursive walk with a cycle guard and a hard node-visit cap (`MAX_ATTESTATION_SEARCH_NODES`), the same "heuristic, not exhaustive" shape as the `WorldlineTrace` checkpoint bounding elsewhere in this codebase. It only ever walks outward from the specific candidate being checked, never across "all agents" — Holochain doesn't offer a way to enumerate that. **`require_attestation_from: None` makes the whole lens INERT — `is_agent_attested` returns `true` for everyone and `min_attestations` is never read.** This sentence claimed the opposite until 2026-10-25 (*"any agent's attestation counts, `min_attestations` is the only constraint"*), as did the field's own doc comment and `describe_method`'s rendered output; all three are corrected, and `describe_method` now reports such a lens as inert rather than echoing a requirement it did not apply (open-work 1.12). **It is inert by design**: the quantity a rootless count would measure is free — a `SynapticLink` attests its target's author, `create_critique` makes one, and critique creation gates on a per-agent rate limit alone, so N minted keys buy N attesters (`docs/sybil-cost-and-the-root-set.md`). The root set is the only input a minted key cannot obtain for itself, which is why it and not the count is the lens; `mobile-ui` accordingly refuses an empty root set rather than sending `None`. Omitting the whole policy at the `get_discourse_health` call site (`attestation_policy: None`) skips attestation filtering entirely — the exact old, unfiltered behavior, and the honest way to ask for no filter. Ten unit tests cover the walk directly against an in-memory fixture graph: direct attestation, transitive attestation both allowed and blocked by depth, a two-agent mutual-attestation cycle that must terminate rather than loop forever, multiple distinct attesters, the empty-graph case, and **three added for open-work 1.27 — a root-set member's self-link counting for nothing, a self-link failing to pad a two-attester threshold, and a control that a genuine attester still counts beside one.** That coverage is of `count_attestations_pure` itself, unaffected by adding a second attester source, since the pure walk never cared where its `direct_attesters` closure's answers actually came from. **THE SEVEN ORIGINAL TESTS DID NOT COVER SELF-ATTESTATION AND THE CYCLE TEST LOOKS AS THOUGH IT DOES:** `A→B→A` is not `A→A`. The first reaches the `max_depth` branch where the `visited` guard stops it; the second reaches `roots.contains` first whenever the candidate is itself a root, and that branch had no self-check. Watched failing before it was believed — both new tests go red with the exclusion removed, and all seven originals stay green, which is the demonstration rather than the assertion that they never covered it.

**AttestationGrant (budget and tenure), how it actually works:** `SynapticLink`-derived attestation is a free side effect of critiquing — nothing stops one agent from critiquing a hundred different newcomers' claims in an hour and having all hundred count as "attested." `AttestationGrant` is a second, deliberately more expensive attestation source that closes that gap for callers who want it: a new `LinkTypes::AttestationGrant` link (a `Membrane`'s `EntryHash` → the candidate agent), created by `grant_attestation`, carrying two real, DHT-validated costs rather than advisory ones. **Tenure:** the granter must reference their own `AgentToMembrane` join action (found via `get_my_membership_action`, or reused from `join_membrane`'s own return value) in the link's tag; `validate_create_link`'s `AttestationGrant` branch independently fetches that exact action via `must_get_valid_record` and checks it really is an `AgentToMembrane` creation, authored by this same granter, based on this same membrane, and old enough — a pure `tenure_satisfied` function does the timing arithmetic, five new unit tests cover it directly. This is the same self-supplied-but-independently-verified shape `assert_expertise`'s `WorldlineTrace` proof already uses: a forged or irrelevant hash simply fails verification, so nothing is gained by lying about it, and it costs one fetch rather than a bounded scan. **Budget:** only `ATTESTATION_GRANT_MAX_PER_WINDOW` (5) grants per `ATTESTATION_GRANT_WINDOW_SECS` (7 days) per granter, enforced both as a coordinator-side pre-check and, unbypassably, via the same checkpoint-bounded friction machinery every other SWO check in this codebase uses — deliberately a raw grant count, not a distinct-candidate count, since re-granting the same candidate twice just wastes some of the granter's own budget rather than opening a gap. `direct_attesters_of` unions this source with the `SynapticLink`-derived one, scoped to whichever membrane the caller's `AttestationPolicy` check names — see below.

**Membrane-scoped discourse health, how it actually works:** `GetDiscourseHealthPayload.domain: String` — free text, checkable against nothing — became `membrane: AnyDhtHash`. `get_discourse_health` now resolves the real `Membrane` entry first and reads its own `domain` field for the claims query, so the aggregate is anchored to a domain some agent actually founded (with `required_promises` and a `Constitution` behind it — see the membrane row above) rather than a string anyone could type into the old field with nothing behind it. This is also what makes `AttestationGrant` checkable at all: `is_agent_attested` and `IsAgentAttestedPayload` gained the same `membrane: AnyDhtHash` field, resolved once and threaded into `direct_attesters_of` as the scope for its `AttestationGrant` lookup — without a membrane in hand there would be no way to know which membrane's grants to even look for, since `AttestationGrant` links are based from the membrane, not from the candidate agent. `count_attestations_pure` itself needed no changes at all: the membrane is captured in a closure at the call site, not threaded through the pure recursive walk.

**Ground as termination, how it actually works:** `get_grounding_path` walks a Claim's `evidence_hashes` depth-first, looking for a path that terminates in a real `Evidence` entry — the reference potential a chain of support is supposed to eventually rest on. It's read-only and never scores or gates anything: `validate_claim` was already checking only that each `evidence_hashes` entry resolves to *something*, not that it's `Evidence` specifically, so a claim can — and sometimes will — cite another Claim as its "evidence." Grounding treats that honestly: a cited Claim isn't ground, it's another link in the chain to walk through, via its own `evidence_hashes` in turn, up to a depth cap and a shared node-visit cap (`MAX_GROUNDING_SEARCH_NODES`, the same bounded-search shape used by `AttestationPolicy` and the `WorldlineTrace` checkpoint scan). If a claim has several `evidence_hashes`, the search tries each in turn and returns the first path that actually grounds, rather than giving up after one dead-end branch. When nothing grounds — a bare claim, a citation cycle, a dangling or non-Claim/non-Evidence hash, or the depth budget running out first — the response still reports the path walked to where it broke down, not just `false`: seeing *where* a chain fails is the actual audit value here (Invariant #2 — the topology is the truth function). An ungrounded claim stays exactly as valid, critiquable, and linkable as before; nothing about creating one changes. Eight unit tests cover the walk directly against an in-memory fixture graph: direct grounding, walking through a cited Claim, a bare claim, a dangling citation, finding a grounded branch after an earlier one fails, a two-claim citation cycle that must terminate, the depth cap cutting a chain short of grounding that would otherwise succeed, and Evidence itself as a trivial one-node path.

**On evidence weighting specifically:** nothing in this design ever judges one piece of `Evidence` as stronger, more credible, or more "worth" citing than another — that would be exactly the canonical, comparative signal Invariant #1 rules out, applied to evidence instead of agents. `get_grounding_path` only ever asks a binary question (does this chain reach *some* real `Evidence` entry, yes or no); it has no notion of evidence quality to report even if asked. `get_effective_conductance` (above) is sometimes mistaken for an evidence-weighting mechanism, but it scores a `SynapticLink` — a critique's resonance over time — never an `Evidence` entry itself. Two claims backed by different evidence are never compared to each other by anything in this codebase; that comparison, if anyone wants it, stays entirely with the reader.

**The mismatch recorded as structure, how it actually works:** `BridgeRecord` gained four fields — `carried_fields`/`dropped_fields: Vec<String>`, `original_length`/`excerpt_length: u32` — a real set difference, not a fabricated scalar like the naming-discipline note below warns against. The DHT can't compute this itself (`record_twitter_mirror` just stores whatever `BridgeRecord` it's handed), so `bridge/src/index.ts` computes it at the moment it actually builds the tweet text, from a small `MEW_FIELDS`/`CLAIM_FIELDS` list kept in sync with the real Rust struct fields by hand (there's no shared schema to derive it from automatically — a field added to either struct needs a matching update in the bridge or `dropped_fields` silently under-reports). `validate_bridge_record` checks the two constraints that *are* independently derivable from the entry's own data alone — `excerpt_length` can't exceed `original_length`, and no field name can appear in both lists — via a pure, directly-unit-tested `bridge_record_loss_fields_consistent` (five new tests, the integrity zome's first test module: everything else there needed either a real host call or was covered indirectly through the coordinator's own extractions). It can't verify the lists are *accurate* to what was really dropped — same asymmetric-witness limit as the rest of `BridgeRecord` — only that they're internally consistent.

**A naming discipline worth stating explicitly:** the earlier design document that inspired this section used "infinite step-down Tesla transformer." That device doesn't exist as described, and the name carries real crank valence with exactly the technically literate readers this project needs to convince. "Impedance matching across scale boundaries" is standard, respectable RF engineering vocabulary that generates the same real constraints without that cost — the same judgment that made removing the EVA-era versor algebra correct. The test applied to every row above: *does this generate a constraint that could be violated?* If a piece of the metaphor doesn't clear that bar, it isn't in this section.

---

### 2.7 Running inside Moss — the host surface

Moss (Lightning Rod Labs) is a Holochain group-ware host; a happ can render
inside it as a **Tool** rather than as a standalone desktop app. This UI does
both, from one codebase, and the Moss arm is **gated in CI** by
[`scripts/live-verify/applet-view.mjs`](scripts/live-verify/applet-view.mjs)
against a fake Moss host whose `appletClient` bridges to a **real conductor**.

**Read the limitation first, because it bounds everything below.** No pilot
participant runs the Moss build — **every one of them runs the standalone
desktop app** — and the harness drives a *fake* host, not Moss itself. What is
verified is that this UI behaves correctly against the Weave API as published.
**Nothing here has been exercised against a real Moss installation**, and a
green typecheck on an applet was previously mistaken for exactly that, which is
why the harness exists.

**What the harness actually proves, against a live conductor:**

- **No connect form inside a Tool render.** That form asks for an Admin
  WebSocket URL and a Tool has no Admin API at all.
- **It reaches the conductor through the host's client and opens no socket of
  its own** — proven twice: the admin URL in `localStorage` is pointed at a
  dead port before the page loads, and every zome call arrives through the
  bridged `appletClient`, so a call the UI made by itself would be invisible.
- **`RenderInfo` is consumed, not merely detected** — the host's group name is
  on screen and the three `AppletView` arms each draw a different surface.
- **The `creatable` contract is honoured on both halves** — cancelling calls
  `cancel`, publishing calls `resolve` with a WAL carrying this cell's real DNA
  hash.
- **A hanging `WeaveClient.connect()` ends in a sentence rather than a blank
  page** — a measured defect, not a hypothetical.
- **The standalone app is unaffected**, measured in the same run with no Weave
  globals present at all.

**Two things Moss gives this protocol that the standalone build structurally
cannot.** Both are design consequences rather than conveniences:

1. **A name nobody chose for themselves.** A self-asserted display name was
   ruled out (§2.2's no-imposition reasoning, and Invariant #1): a chosen label
   asserts something the key does not. Under a Moss group the nickname is **the
   group's own, vouched for by the host rather than asserted by this client**,
   so the byline becomes `host name · key-derived mnemonic · key` — ordered
   weakest claim first: chosen, derived, binding. **The standalone pilot build
   sees two of those three**, and that asymmetry is the point rather than a gap.
   The harness carries a control: an agent the host has no name for renders
   bare, so a name on screen is a name that was *fetched*.
2. **Notification to someone whose app is closed.** The standalone arm has
   exactly two options — poll, or stay silent — and a participant reported the
   consequence: nothing notifies anyone. **Moss can raise a notification in its
   own frame**, which reaches a person who is not running the app. That is a
   third option the standalone arm has no way to build.

**What this is not.** It is not a claim that the Moss integration is finished,
nor that it has users. It is a second host surface, built and gated, whose
first real-world exercise has not happened yet.

---

## 3. The Architecture Stack

### 3.1 Layer Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  HUMAN AGENT — the interpreter with stakes                                  │
│  • Reads 3D semantic manifold (SSTorytime)                                  │
│  • Writes typed critiques — how a claim acquires status                     │
│  • Makes voluntary promises (Promise Theory binding)                        │
├─────────────────────────────────────────────────────────────────────────────┤
│  SSTORYTIME (Semantic Spacetime Visualization)                              │
│  • N4L query language — "from !agent_A trace 'fascial'"                    │
│  • 3D graph traversal — local cone paths                                     │
│  • Renders the curved manifold of knowledge                                  │
│  • Runs locally per-agent — PostgreSQL cache, rebuildable from DHT           │
├─────────────────────────────────────────────────────────────────────────────┤
│  HRR INDEX (OpenZoo — OPTIONAL, DEFERRED)                                   │
│  • Local holographic compression of source chains                            │
│  • Fast semantic retrieval — "find relevant periods"                         │
│  • Bridge payload optimization                                               │
│  • Runs locally, publishes trace to DHT                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│  HOLOCHAIN DHT (CEPTR Receptors — The Substrate)                            │
│  • Immutable source chains (worldlines)                                      │
│  • Typed entries: Claim, Critique, Evidence, Membrane, etc.                 │
│  • Typed links: TargetToCritique, SynapticLink, etc.                        │
│  • Promise-based validation (no global consensus)                            │
│  • Gossip protocol (wave propagation)                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│  BRIDGE SERVICE (Twitter ↔ Holochain — The Transducer)                      │
│  • Correlative witness — preserves provenance, not just content              │
│  • Temporal separation — bridge latency preserves epistemic spreads          │
│  • Two-way: Holochain → Twitter (publish), Twitter → Holochain (import)     │
│  • Runs locally per-agent — no centralized service                            │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Data Flow

**Creating a Claim:**
```
Agent writes Claim → Holochain zome validates → Entry created on source chain
  → Gossiped to DHT → Signal emitted → Bridge service detects → Tweet posted
  → BridgeRecord created → Link from Claim to BridgeRecord
```

**Creating a Critique:**
```
Agent writes Critique → Validation checks target exists AND its real type
  matches the claimed target_type (Claim, Critique, Constitution,
  Membrane, or CritiqueSpecies — see §2.6)
  → SynapticLink created with conductance (f32 in tag)
  → TargetToCritique link created
  → DHT gossip propagates the binding
```

**Importing Twitter Reply:**
```
Bridge polls mentions → Detects reply with Holochain hash → Calls import_twitter_reply
  → ExternalCritique entry created → ClaimToExternalCritique link created
  → Now part of the immutable critique graph
```

**Generating WorldlineTrace:**
```
Agent calls generate_worldline_trace → Traverses own source chain
  → Groups entries by domain/modality into PeriodBoundaries
  → Computes Merkle root checksum
  → Publishes WorldlineTrace to DHT → Links from agent anchor
```

**Exporting to N4L:**
```
Agent calls export_to_n4l → Queries DHT for entries matching filter
  → Serializes each entry to N4L text → Returns string
  → Local SSTorytime instance ingests N4L → Renders 3D graph
```

---

## 4. How It All Connects

### 4.1 The Philosophy → Code Mapping

| Philosophy | Code Implementation |
|-----------|---------------------|
| "All matter is vibration" | DHT entries are excitations; links are couplings |
| "Stillness listening to itself" | Immutable DHT substrate witnesses all discourse |
| "Consciousness is differential vibration" | Critique graph creates meaning through contrast |
| "No deletion — only atrophy" | Validation rejects Delete ops; links can fade |
| "Promise Theory — voluntary binding" | Capability grants; agent publishes own constitution |
| "Semantic Spacetime — curved manifold" | Domain membranes; promise-compatible clustering |
| "Bridge latency preserves spreads" | Bridge service has temporal separation built in |
| "Correlative witness binds without flattening" | BridgeRecord preserves provenance across platforms |
| "HRR compresses without destroying" | WorldlineTrace hooks; trace_payload is optional |

### 4.2 The Biological → Digital Mapping

| Biological System | Digital Equivalent | File/Module |
|-------------------|-------------------|-------------|
| Cell membrane | Agent source chain + capability grants | `integrity/src/lib.rs` (validation rules) |
| Receptor | Zome function with typed parameters | `coordinator/src/lib.rs` (entry CRUD) |
| Ligand | Entry payload (Claim, Critique, etc.) | `integrity/src/lib.rs` (entry types) |
| Synapse | Link between entries with conductance | `coordinator/src/lib.rs` (create_critique) |
| Action potential | Signal emitted on entry creation | `coordinator/src/lib.rs` (emit_signal) |
| Neurotransmitter | Token/attention cost (future) | Integrity zome (burn-to-deploy hook) |
| Hippocampus | WorldlineTrace (index of episodes) | `coordinator/src/lib.rs` (generate_worldline_trace) |
| Cortex | SSTorytime (topographic semantic map) | `export_to_n4l` function |
| Immune system | AntibodyPattern | `AntibodyPattern` entry type + `publish_antibody_pattern`/`get_antibody_patterns_for` (§9, Phase 4) |
| Homeostasis | Discourse health monitoring | `get_discourse_health` |

### 4.3 The Epistemological Foundation — and what replaced the physics framing

**This section previously held a "Quantum → Classical Mapping" table** — superposition/measurement/entanglement/decoherence/no-cloning/wavefunction/observer, each mapped to a protocol concept. It has been removed rather than softened, and the reasoning is worth keeping because the table was not harmless.

Non-locality in physics is a specific, measurable phenomenon: correlations violating Bell inequalities, which no local hidden-variable process can explain. DHT gossip is the opposite of that. Every message travels node-to-node bounded by ordinary network latency, fully explicable by classical causal propagation — **maximally local**. "Vacuum state," "wavefunction" and "measurement apparatus" are likewise precise terms with mathematical definitions in quantum field theory; applying them to a DHT identified no mechanism, it borrowed vocabulary because the analogy felt apt. A useful test: *if a sentence stays true after replacing "quantum" with "complicated," no quantum mechanism was doing work in it.* Every row of that table failed it.

To a technically literate reader the table also undermined trust in the parts of this project that are well-reasoned, which is the practical reason it is gone rather than merely qualified.

**Two adjacent arguments are recorded here because they are the next places this reasoning tends to go wrong.** First, *relativity supplies no substitute*: an "observer" in relativity is any reference frame or measuring instrument, the effect depends on relative velocity and gravitational potential, and it produces differences on the order of nanoseconds for anything earthbound. Network latency between DHT nodes — hundreds of milliseconds — has nothing to do with it, and "human observers at different nodes correlate the way relativistic frames do" equivocates between two unrelated technical senses of the same word. Second, *physical reductionism cannot be applied selectively*: if "it is just electrons in silicon" is grounds to deny an LLM any deeper status, the identical argument applies to every Holochain node, since hashing, gossiping and validating are also voltage changes in doped silicon. Whatever distinction is being drawn between human and synthetic participants — see §4.3's third calibration below — it cannot be a substrate argument, because both sides run on the same substrate.

**Two things that look similar are deliberately kept**, because they are their frameworks' own vocabulary rather than physics imported for effect. *Superposition* in the HRR sections (§2.5, §5.3) is the established name for the element-wise bundling operator in vector-symbolic architectures (Plate 1995), not an appeal to quantum states. *Semantic Spacetime* and its curved manifold are Burgess's own defined terms, and §2.2 already states the disanalogy with Einstein's spacetime explicitly.

**What the design actually rests on, stated positively.** No single sense-apparatus is a self-certifying source of truth — mine or anyone else's. The pramāṇa tradition (Dignāga, Dharmakīrti) develops this into a theory of how knowledge is validated: through recognised means of knowing that must themselves be checked, and through convergence across independent instances of them. Nāgārjuna's Madhyamaka sharpens it: nothing possesses *svabhāva*, inherent self-standing existence, and things arise only dependently, in relation to conditions and observers. Applied here: **a claim's epistemic status is not a property it holds on its own.** It exists only relationally, as a function of how other bounded agents have critiqued, corroborated or contested it.

Burgess supplies the mechanism in his own vocabulary. An agent's interior — its private reasoning, its unshared data — sits behind an *event horizon* by construction, not by any physical barrier, and becomes visible only through what the agent voluntarily promises to expose. What crosses that boundary is exactly the material available for cross-checking by other bounded agents. **In this implementation the boundary is `create_entry` itself** — unpublished reasoning is not hidden on the DHT, it is absent from it, which is a stronger form of the same property (§9 records why a private-entry mechanism would have been weaker, not stronger). This needs no non-locality, entanglement, or vacuum state: only bounded agents, voluntary disclosure, and a graph in which truth-status is relational.

**Three calibrations, because a foundation is easy to over-claim** — the same discipline `docs/metabolic-biosignalling-currency-brief.md` §5.1 applies to this project's biological metaphor:

1. **The epistemological claim is adopted; the metaphysical one is declined.** "No single observer's report is self-certifying, and validity emerges relationally" is well-founded and directly usable. "Observation *constitutes* reality" — closer to Wheeler's participatory universe, or contested idealist readings of Yogācāra — is a distinct and live philosophical dispute that this design takes no position on and does not need to. Nāgārjuna's own conclusion is in fact *more* deflationary than "we jointly build a shared reality"; his target is the absence of any fixed ground, including that one.
2. **This is articulation, not derivation.** Invariant #1 (no canonical comparative score), Invariant #4 (every critique is typed, never flattened to one bit), and the prohibition on deletion were all built and justified before this framing was written down, from Promise Theory and from the codebase's own reasoning. Note that `CritiqueMode`'s five non-fungible modes are already the pramāṇa point about distinct means of knowing — arrived at independently. **The framework explains and reinforces what exists; it is not evidence for adding anything.** Applying §4.3's own test: "a claim's status is a function of how other agents engaged with it" stays true with the citation deleted, so Madhyamaka supplies lineage and vocabulary rather than mechanism. That is worth having and is a weaker claim than "foundation" usually implies.
3. **What makes cross-checking trustworthy is a social precondition, not a protocol guarantee.** The account above works because the checking is done by genuinely independent observers with real stakes. **This protocol cannot verify any of that.** Identity creation is free, sybil resistance is open (§2.3), and ten independent people are indistinguishable to it from ten sybils of one. The epistemology is sound; the guarantee that its conditions hold lives outside the software, in the same place §2.3's honest ceiling already puts it.

### 4.4 Two constraints on any UI built for this protocol

Both follow directly from §4.3 and from Invariant #1, and both are far cheaper to state now than to retrofit once an interface exists. They are written for whoever builds a client — including an AI asked to generate or evolve one — because neither is obvious from general UI practice, and a good UI designer following ordinary instincts would violate both.

**1. A UI may be a lens the user aims. It must not be a lens that aims itself and conceals that it is aiming.**

This protocol deliberately computes no canonical, comparative score (Invariant #1), and two mechanisms have been removed for approaching one — `get_credit_balance`, whose per-agent scalar any client could enumerate and sort, and `get_attestation_weight`. But a client can reintroduce exactly what the protocol declined to build. A UI that "adapts to its user" by observing whose claims they engage with, then quietly ranking, reordering or hiding accordingly, has computed a reputation score in the browser. The protocol is not violated; its whole point is.

The distinction that keeps this honest already exists in the design. `AttestationPolicy` and `ConductancePolicy` are lenses the **caller aims** — the roots and thresholds are supplied explicitly, per call, by whoever wants them, and two callers legitimately get different answers because they asked different questions. A UI is welcome to expose those, remember a user's chosen policy, surface affordances, and adapt density and navigation. It must not infer a credibility ordering and present the result as neutral. If the interface is filtering, the user must have chosen the filter and be able to see it.

**2. Chrome may adapt. The artifact under evaluation must not.**

§4.3's account requires that a claim's status emerge from independent agents cross-checking one another's disclosures. That presupposes a **shared referent**: when I critique a claim and you evaluate my critique against it, we must have been looking at the same thing. A per-user generated or evolving presentation breaks this silently — the cross-check degrades and nobody can see that it has, because neither party can observe the other's rendering.

So: claim text, its critiques, their `CritiqueMode`s, authorship and ordering should render identically for every viewer. Navigation, layout, information density, onboarding, theming and progressive disclosure may adapt freely. This constraint is peculiar to this protocol and has no analogue in software that merely presents information — a game has no requirement that two players evaluated the same artifact identically, which is exactly why borrowing wholesale from game UI practice needs this guardrail attached.

### 4.5 What Transfers From Game Interfaces, and What Doesn't

The guardrails above exist because the question that prompted them was a good one: game interfaces are the most refined body of practice we have for making a complex, stateful world legible to someone standing inside it, which is exactly the problem this protocol's UI has. Four patterns transfer. Two, tempting ones, do not.

**Transferable — all four now built:**

| Pattern | What it means here | Status |
|---|---|---|
| **Resource meters / HUD** | Epistemic state the protocol already computes, shown continuously rather than discovered by hitting it — the SWO critique budget as a depleting bar, effective conductance, discourse health, antibody flags | §9 Phase 4 |
| **Spatial navigation** | The critique graph as a structure you move through, not a flat list — critiques of critiques have real depth and it should be walkable | §9 Phase 4 |
| **Progressive disclosure** | Staging *explanation* for a newcomer, never the artifact under evaluation — §4.4's second constraint draws that line and it is not negotiable | §9 Phase 4 |
| **State-driven affordance surfacing** | The interface shows what you *can* do right now, so you never attempt what the protocol will refuse | §9 Phase 5 |

The fourth is the subtlest and was the last built, so it is worth stating what it actually requires. **An affordance may be gated only on a rule the protocol itself enforces, never on the interface's own judgement** — that is the line between surfacing a rule and quietly becoming §4.4's self-aiming lens. Gating the critique form on a spent SWO budget is legitimate because `get_synaptic_link_friction_status` derives `blocked` from the same count, the same window, and the same source chain that `check_synaptic_link_friction` refuses on; the UI is re-deriving the conductor's answer, not forming an opinion. Gating anything on inferred credibility would not be legitimate, however reasonable it looked.

Two further rules follow, both learned by building it:

- **Hide only what is structurally impossible; disable and explain what is merely unavailable now.** Retraction on someone else's claim is hidden, because validation permits only the author and its absence tells no lie. A spent critique budget instead leaves the form visibly present, visibly unavailable, and stating why — it is this agent's own transient state, an hour from being false, and hiding it would conceal a rule the practitioner needs in order to plan around it.
- **Never gate on unknown state.** When the status read fails or has not returned, the action stays available. Guessing "blocked" from missing information refuses something the protocol would have allowed, which is a worse failure than the opaque error the gate exists to remove.

**Not transferable, and declined deliberately:**

- **Immediate-mode canvas rendering.** It costs text selection, deep linking and screen-reader access — a real regression, not a theoretical one, with LumbarRehab (a clinical rehabilitation domain) as the reference domain.
- **A continuous tick loop.** Discourse is event-driven and mostly static. There is no world simulating itself between a claim and its critique, and a render loop would burn battery to animate nothing.

---

## 5. Code Walkthrough

### 5.1 File Structure

```
epistemic-happ/
├── dna/
│   ├── dna.yaml                    # DNA manifest — bundles zomes
│   ├── integrity/
│   │   ├── Cargo.toml              # Rust dependencies (hdi, serde)
│   │   └── src/
│   │       └── lib.rs              # Entry types, enums, link types, validation rules
│   └── coordinator/
│       ├── Cargo.toml              # Rust dependencies (hdk, integrity zome)
│       └── src/
│           └── lib.rs              # CRUD functions, bridge integration, N4L export
├── bridge/
│   ├── package.json                # Node.js dependencies
│   ├── tsconfig.json               # TypeScript config
│   └── src/
│       └── index.ts                # Bridge service daemon
├── mobile-ui/
│   ├── package.json                # Node.js dependencies (Vite + @holochain/client)
│   ├── index.html                  # Entry point
│   ├── src/
│   │   ├── holochain.ts            # Conductor connection + zome-call layer
│   │   ├── types.ts                # Claim/Critique field shapes, mirroring the DNA
│   │   ├── main.ts                 # Screens (Connect, Browse, New Claim) — vanilla DOM, no framework
│   │   ├── notes.ts                # Client for the notes service — never touches the DHT
│   │   ├── notes-ui.ts             # The Notes tab, and the promotion form (the gate)
│   │   └── style.css
│   ├── public/
│   │   ├── manifest.webmanifest    # PWA manifest
│   │   ├── sw.js                   # Minimal service worker (installability)
│   │   └── icon.svg
│   └── README.md                   # This app's own build/run/verification account
├── notes/                          # THE SOFT LAYER — above the promotion gate
│   ├── package.json                # No runtime dependencies; node:http only
│   └── src/
│       ├── types.ts                # Spaces, members, invites, notes, promotions
│       ├── store.ts                # The rules — including the directory's refusal to rank
│       ├── server.ts               # HTTP transport; holds NO Holochain credentials
│       ├── assistant.ts            # The AI member's suggesters (Claude, or fixed rules)
│       ├── assistant-main.ts       # Runs one, joining a space by invite link
│       └── main.ts                 # Entry point; ephemeral by default
├── gateway/                        # THE LINKED DATA FACE — one-way, out only
│   ├── package.json
│   └── src/
│       ├── conductor.ts            # Read-only: an allowlist with no writer in it
│       ├── jsonld.ts               # The export, and what it deliberately never emits
│       ├── pages.ts                # The human half of the same documents
│       ├── server.ts               # Content negotiation; noindex by default
│       └── main.ts
├── happ.yaml                       # hApp manifest — defines roles
└── README.md                       # This document
```

### 5.2 Integrity Zome (`dna/integrity/src/lib.rs`)

**Entry Types:**

- `Claim` — A knowledge assertion. Fields: `content`, `domain`, `author`, `timestamp`, `evidence_hashes`, `confidence`, `semantic_tags`, `source_mew`
- `Critique` — A typed response to any critiquable node (scale-invariant — see §2.6). Fields: `target` (`AnyLinkableHash`), `target_type` (`CritiqueTargetType`: `Claim`/`Critique`/`Constitution`/`Membrane`/`CritiqueSpecies`, cross-checked against the DHT so it can't be spoofed), `critique_mode`, `content`, `author`, `timestamp`, `replication_attempted`, `evidence_hashes`, `species` (optional link to a `CritiqueSpecies` taxonomy)
- `Evidence` — Supporting data. Fields: `content`, `evidence_type`, `source_url`, `author`, `timestamp`
- `Membrane` — A domain with shared promise geometry. Fields: `domain`, `description`, `required_promises`, `validation_rules_hash`, `creator`, `created_at`
- `CritiqueSpecies` — An evolving critique taxonomy. Fields: `name`, `parent_species`, `required_evidence`, `proposer`, `created_at`. No stored adoption count — see `get_critique_species_adoption_count`, a live query over real `CritiqueToSpecies` links (§9, Invariant #1 note)
- `WorldlineTrace` — Holographic index of agent's history. Fields: `agent`, `period_boundaries`, `expertise_tags`, `trace_payload` (HRR hook), `binding_key` (HRR hook), `checksum`, `created_at`, `expires_at`
- `BridgeRecord` — Proof of Twitter mirroring. Fields: `mew_hash`, `twitter_id`, `platform`, `mirrored_at`, `carried_fields`, `dropped_fields` (the real set difference of which Mew/Claim fields made the crossing — see §2.6), `original_length`, `excerpt_length`
- `ExternalCritique` — Imported Twitter reply. Fields: `twitter_id`, `author_handle`, `content`, `linked_holochain_claim`, `imported_at`

**Validation Rules (enforced by every peer):**

1. `validate_claim`: Author must match action author. Content and domain must be non-empty. Evidence hashes must point to valid Evidence entries.
2. `validate_critique`: Author must match. Target must exist and its real DHT-derived entry type must match the claimed `target_type` (Claim, Critique, Constitution, Membrane, or CritiqueSpecies — scale-invariant, see §2.6). Content must be non-empty. Subject to SWO temporal friction (§2.3).
3. `validate_worldline_trace`: Author must match agent field. At least one period boundary. Each `sample_action` must exist on the author's chain. Checksum must be 32 bytes. Temporal consistency. Expiration must be in future. HRR payload < 64KB.
4. `validate_delete`: **Rejected**, and since `protocol_version: 4` so is every `DeleteLink` — nothing written is ever removed, entry or link. Entries may still be *updated*: the no-deletion rule is not immutability, and §5.1 is explicit about the difference rather than letting the shorter word stand in.

**Link Types:**

- `TargetToCritique` — Any critiquable node (Claim, Critique, Constitution, Membrane, or CritiqueSpecies — see §2.6) → a critique of it. One link type reused across all five target kinds; was `ClaimToCritique`, Claim-only, before Critique became scale-invariant.
- `SynapticLink` — With initial conductance (f32, immutable once written) stored in LinkTag; effective conductance is computed at read time — see `get_effective_conductance` (§2.6)
- `Reinforcement` — A SynapticLink's own ActionHash → the reinforcing agent. One decaying contribution to effective conductance per reinforcement; see §2.6
- `AgentToWorldlineTrace` — Agent anchor → their trace
- `ClaimToBridgeRecord` — Claim → proof of Twitter mirroring
- `ClaimToExternalCritique` — Claim → imported Twitter reply
- `SpeciesToParent` — Critique species → parent species (evolution)

### 5.3 Coordinator Zome (`dna/coordinator/src/lib.rs`)

**N4L Serialization:**

The `ToN4L` trait is implemented once for each of the 8 entry types (`Claim`, `Critique`, `Evidence`, `Membrane`, `WorldlineTrace`, `Mew`, `Retraction`, `Constitution`). This converts Rust structs into real N4L text — plain-text notes with parenthesized relations — per [SSTorytime's N4L spec](https://github.com/markburgess/SSTorytime/blob/main/docs/N4L.md), not JSON or a struct-literal format.

Example output for a Claim and a Critique of it:
```n4l
@claim_9f2a1c3d0e4b7a11 "Anterior pelvic tilt correction reduces lumbar strain" (asserted by) "AgentPubKey..."
     "                (has domain) "LumbarRehab"
     "                (has confidence) "High"
     "                (has dht hash) "EntryHash..."
     "                (has evidence) "EntryHash..."
     "                (has tag) "hip-mobility"

@critique_5b8e2f19aa03c4d1 "This mechanism ignores fascial tension" (critiques) $claim_9f2a1c3d0e4b7a11.1
     "                (target type) "Claim"
     "                (critique mode) "Methodological"
     "                (asserted by) "AgentPubKey..."
```

A critique of a critique (or of a Constitution, Membrane, or CritiqueSpecies — see §2.6) looks identical except the reference resolves under a different alias prefix, matching whichever `$critique_...`/`$constitution_...`/etc. that target was exported under, and `(target type)` reads accordingly.

The relation vocabulary used above (`asserted by`, `has domain`, `critiques`, `retracts`, etc.) is registered in [`n4l/arrows-epistemic.sst`](../n4l/arrows-epistemic.sst) at the repo root, organized under N4L's `leadsto`/`contains`/`properties` categories. **This file cannot simply be placed "alongside" SSTorytime's standard `SSTconfig/` files** — the real `N4L` binary's `ReadConfig()` only ever loads a hardcoded list of 6 exact filenames (`arrows-LT-1.sst`, `arrows-NR-0.sst`, `arrows-CN-2.sst`, `arrows-EP-3.sst`, `annotations.sst`, `closures.sst`); a 7th file, however named, is silently never read. Each of `arrows-epistemic.sst`'s three sections must instead be merged into the matching one of those 6 files as its own `:: epistemic ::` context block — see the file's own header comment for the exact mapping.

**✅ Verification status:** run end-to-end against the real `N4L` Go binary (built from source, with a live PostgreSQL backend — `N4L`'s `Open()` pings the database unconditionally even for `-v`/no-upload runs) and a real export sample generated by actually calling this crate's `ToN4L` impls, not hand-written text. That run found and fixed two real defects, both now applied to `dna/coordinator/src/lib.rs` and `n4l/arrows-epistemic.sst`:

1. Every `ToN4L` impl's output was missing the `- <chapter title>` declaration N4L requires before any other line — fatal (`Declarations outside a section or chapter at line 1`), blocking 100% of output. `export_to_n4l` now emits one.
2. `WorldlineTrace`/`Constitution` baked a loop index directly into relation-name strings (`covers period 0`, `promise 0 action`, ...); N4L's arrow directory is a fixed, pre-declared vocabulary, so an open-ended family of relation names can never all be registered — fatal (`No such arrow has been declared in the configuration: (covers period 0)`). Fixed by moving the index to N4L's comma-delimited context-tag syntax (`covers period,p0`) on a static, already-registered name instead. `has dht hash`, `replication attempted`, `promise domain`, and `condition param` were also missing from the arrow file outright and are now registered.

With both fixes applied and `arrows-epistemic.sst` merged as documented above, a full sample (Evidence, Claim, Critique, `WorldlineTrace` with multiple indexed periods, `Constitution` with indexed promises/conditions, and Membrane) parses through `N4L -v` cleanly — exit code 0, zero arrow or declaration errors, through to node-inference/clique-completion. The exporter is confirmed-parsing, not merely spec-conformant, as of this pass.

**Key Functions:**

- `create_claim(claim)` → Creates entry, links from agent anchor, emits signal
- `create_critique(critique)` → Creates entry, links from target (any critiquable node — see §2.6), creates SynapticLink with conductance
- `generate_worldline_trace(params)` → Traverses agent's source chain, groups by domain, computes Merkle root, publishes trace
- `export_to_n4l(query)` → Queries DHT, computes each entry's `EntryHash` via `hash_entry()`, serializes matching entries to N4L text (see verification note above)
- `get_discourse_health(payload)` → `payload.membrane` (resolved to its `domain` field) + optional `payload.attestation_policy` (§2.6). Computes abstract-to-embodied ratio, warns if >3.0; with a policy supplied, only counts critiques from attested authors
- `is_agent_attested(payload)` → Standalone AttestationPolicy check, scoped to `payload.membrane`, for callers who just want the yes/no without going through discourse health (§2.6)
- `grant_attestation(payload)` → Explicit, tenure- and budget-gated vouch for a candidate agent within a membrane (§2.6)
- `get_my_membership_action(membrane)` → Convenience lookup for the caller's own `AgentToMembrane` join action, needed as proof of tenure by `grant_attestation` (§2.6)
- `get_grounding_path(claim)` → Walks `evidence_hashes` for a path terminating in real Evidence; read-only, never scores or gates (§2.6)
- `find_synaptic_link(base, target_action)` → Looks up a SynapticLink's own ActionHash by the base/target it connects (needed since `create_critique` doesn't surface it directly — see §2.6)
- `reinforce_synaptic_link(synaptic_link_action)` → Records "I resonate with this connection"; subject to its own SWO temporal friction budget (§2.6)
- `get_effective_conductance(synaptic_link_action)` → Computes decay- and reinforcement-weighted conductance at read time (§2.6)
- `get_unbridged_claims()` → Returns claims with no BridgeRecord links
- `import_twitter_reply(payload)` → Creates ExternalCritique, links to original claim

### 5.4 Bridge Service (`bridge/src/index.ts`)

**Architecture:**

The bridge is a local Node.js daemon that runs on the same machine as the Holochain conductor.

**Components:**

1. `HolochainClient` — Connects via WebSocket to the conductor's App API. Calls zome functions. Listens for signals.
2. `TwitterBridge` — Wraps `twitter-api-v2` library. Posts tweets. Fetches mentions.
3. `EpistemicBridgeService` — Orchestrates both directions.

**Real-time flow (Holochain → Twitter):**

1. Agent creates Claim → Holochain emits `SignalPayload::NewClaim`
2. Bridge service detects signal via WebSocket
3. Bridge formats tweet text (truncated to 240 chars + hashtag)
4. Bridge posts to Twitter via API
5. Bridge calls `record_twitter_mirror` to store BridgeRecord on DHT

**This is a funnel, not a mirror.** Steps 3–4 are lossy by construction: a `Claim` carries a domain, confidence level, evidence hashes, and semantic tags, and a tweet carries 280 characters. The outbound bridge is not attempting to preserve that dimensionality on Twitter — it can't. Its job is narrower: post a legible excerpt, and make sure the excerpt always points back to the one place (the DHT) where the full record actually lives. Anyone who reads only the tweet gets a lossy summary; anyone who follows the DHT hash gets everything.

**Polling fallback:**

Every 30 seconds, the bridge calls `get_unbridged_claims` and processes any claims that missed the signal.

**Two-way flow (Twitter → Holochain):**

Every 5 minutes, the bridge:
1. Fetches mentions for the Twitter account
2. Checks if mention text contains a Holochain hash (regex: `0x[a-fA-F0-9]{64}`)
3. If found, calls `import_twitter_reply` with the tweet content and linked hash
4. The reply becomes an `ExternalCritique` entry, permanently part of the critique graph

**Why this is a correlative witness, not a Ricardian contract:**

The bridge doesn't just copy text. It creates a **witnessed correlation**:
- The tweet references the DHT hash
- The DHT records the Twitter ID
- Even if Twitter deletes the tweet, the BridgeRecord persists

But unlike a true Ricardian contract, this binding is **not mutual or enforceable** — Twitter never agrees to anything, and there's no legal or executable recourse if the correlation is broken. Only the Holochain side durably remembers it happened. The value is still real (provenance survives platform deletion, and replies are imported as first-class `ExternalCritique` entries) — it's just asymmetric witnessing, not a two-sided contract.

---

## 6. Build & Run Instructions

### 6.1 Prerequisites

- **Rust** ≥ 1.88 with the `wasm32-unknown-unknown` target
  (`rustup target add wasm32-unknown-unknown`). Holochain 0.7 raised the
  minimum from what 0.4 needed; this project is developed on 1.98.
- **Node.js** (v18+) and npm
- **Holochain 0.7.0** — both the conductor and the `hc` CLI, installed from
  crates.io and pinned to the same version as the `hdk`/`hdi` pins in
  `dna/*/Cargo.toml`:

  ```bash
  cargo install holochain     --version 0.7.0 --locked
  cargo install holochain_cli --version 0.7.0 --locked   # provides `hc`
  ```

  These land in `~/.cargo/bin`, which is **not** on the default `PATH` in
  every shell — `scripts/sandbox.sh` works around that with `-H`
  (`--holochain-path`) rather than mutating the caller's `PATH`. A
  standalone `lair-keystore` binary is not part of either release artifact
  and is not needed: the sandbox runs with `--in-process-lair`.

  The version matters. Holochain manifests are `deny_unknown_fields` and
  the manifest schema changed at 0.6, so `dna/dna.yaml`, `happ.yaml` and
  `web-happ.yaml` in this repo (`manifest_version: "0"`, `path:` rather
  than `bundled:`, no `origin_time`/`quantum_time`) will not parse under a
  0.4 or 0.5 `hc`, and vice versa.
- **`kitsune2-bootstrap-srv`** — needed by **both** `scripts/network.sh` and
  `scripts/sandbox.sh`. Holochain 0.7 removed `hc run-local-services`, and
  this binary is what replaced it: one process serving both the bootstrap
  service and an embedded iroh relay.

  *This bullet used to say the single-node sandbox did not need it, which was
  true until it stopped being.* `hc sandbox generate` writes a conductor
  config naming a **public** bootstrap service and an iroh canary relay, with
  a 60-second request timeout; a machine that cannot reach them turns every
  zome call into a 60-second stall, which is how it presented on CI. The
  sandbox now runs its own service on `:8887` and depends on nothing outside
  your machine — see `scripts/sandbox.sh`'s header for the evidence.

  ```bash
  cargo install kitsune2_bootstrap_srv --version 0.5.1 --locked
  ```

  0.5.x is the kitsune2 line holochain 0.7.0 itself builds against.
- **Twitter API credentials** (or OpenTweet subscription)

### 6.2 Build the DNA

```bash
cd epistemic-happ/dna/integrity
cargo build --target wasm32-unknown-unknown --release

cd ../coordinator
cargo build --target wasm32-unknown-unknown --release

cd ..
hc dna pack .
```

### 6.3 Build the hApp

```bash
cd epistemic-happ
hc app pack .
```

### 6.4 Install the Bridge Service

```bash
cd epistemic-happ/bridge
npm install
```

### 6.5 Configure Environment

Create `.env` in the `bridge/` directory:

```env
HOLOCHAIN_URL=ws://localhost:8888
HOLOCHAIN_APP_ID=epistemic-resonance-happ
TWITTER_API_KEY=your_api_key
TWITTER_API_SECRET=your_api_secret
TWITTER_ACCESS_TOKEN=your_access_token
TWITTER_ACCESS_SECRET=your_access_secret
POLL_INTERVAL_MS=30000
```

### 6.6 Run the Conductor

`hc run -p 8888` (this section's instruction prior to the live-conductor
verification pass logged in §9 Phase 2) is not a real subcommand of any
`hc` version this project has actually installed — the real one is
`hc sandbox`, and getting it running the first time surfaced several real,
non-obvious gotchas (missing `lair-keystore`, global-vs-subcommand flag
ordering, a wrapper process that exits before the server it started does).
`scripts/sandbox.sh` (see its own header for the full account) wraps all of
that:

```bash
scripts/sandbox.sh start    # generates a sandbox from epistemic-resonance-happ.happ
                             # the first time, resumes it (same DHT state) on
                             # every later call — admin :8889, app :8888,
                             # matching bridge/.env.example's defaults exactly
scripts/sandbox.sh status   # is it up?
scripts/sandbox.sh stop     # stop it (DHT state persists for the next `start`)
scripts/sandbox.sh clean    # wipe it entirely — next `start` is genuinely fresh
```

With a conductor up, `scripts/live-verify/` holds the harnesses that
drive it — 76 of them, each proving one property against real zome
calls and real DHT validation, several of them through a real
Playwright-controlled browser against the production UI bundle. That
directory's own README says what each one covers, and carries the rule
that governs running them: **one clean conductor per harness, not one
before the batch.** They assert exact counts and spend real per-agent,
per-hour friction budgets, so a runner that starts one conductor and
loops over the files will report failures that are not real.

```bash
scripts/sandbox.sh clean && scripts/sandbox.sh start   # before EACH harness
node scripts/live-verify/<harness>.mjs
```

`real-gossip.mjs` is the one exception: it ignores this conductor
entirely and needs the three-node network of §6.6b instead.

### 6.6b Run a Real Network (three conductors that can actually reach each other)

`sandbox.sh` starts **one** conductor with no networking at all — that is
what `hc sandbox` produces by default, and the generated config says so
outright:

```yaml
network:
  transport_pool: []          # no transport. Nothing to gossip over.
  bootstrap_service: null     # no peer discovery. Nobody to gossip to.
```

That is fine for almost everything in `scripts/live-verify/`, whose
multi-agent harnesses install their extra agents on that single conductor
and ask questions about *visibility* — what one agent can and cannot find
of another's work. It cannot answer a question about *propagation*, and
this document has asserted one since Phase 1: "gossip protocol is wave
propagation — information ripples through the network organically."

`scripts/network.sh` (see its own header for the full account) builds the
arrangement that makes that checkable — a local bootstrap server with an
embedded iroh relay, and three conductors against it:

```bash
scripts/network.sh start    # bootstrap + relay :8893, and three conductors:
                             #   nodeA  admin :8899  app :8898   seed "netverify-seed-1"
                             #   nodeB  admin :8897  app :8896   seed "netverify-seed-1"
                             #   nodeC  admin :8895  app :8894   seed "netverify-seed-2-isolated"
scripts/network.sh status   # what is up, on which ports
scripts/network.sh stop     # stop everything, keep DHT state
scripts/network.sh clean    # stop + delete all state
scripts/network.sh addrs    # the bootstrap/relay URL in use

scripts/network.sh stop-node nodeB    # take ONE node offline, leave the rest up
scripts/network.sh start-node nodeB   # and bring it back
```

The last two are how `scripts/live-verify/partition-rejoin.mjs` partitions
the network mid-run: taking a conductor offline is an unambiguous
partition, unlike blocking traffic between two processes that are both
still running.

**nodeA and nodeB share a network seed**, so they install identical DNA
hashes and are on the same DHT. **nodeC differs in the seed alone** —
same `.happ`, same wasm, same bootstrap and relay, same machine
— so it is on a different DHT and can never receive anything the other
two exchange. It exists so that "nodeB received it over the network"
cannot be quietly confused with "any conductor pointed at these services
would have shown it." Without nodeC, a harness watching only nodeB prove
positive is an anecdote.

The ports are deliberately disjoint from `sandbox.sh`'s 8888/8889, so
this network and the single-node sandbox can both be up without either
noticing the other.

With it up, `node scripts/live-verify/real-gossip.mjs` asks whether an
entry crosses between two conductors at all, and
`node scripts/live-verify/partition-rejoin.mjs` asks the harder version:
whether a node that was *offline* while history was written catches up
when it returns. The second takes about nine minutes, most of it spent
waiting out a real gossip backoff rather than doing anything.

### 6.7 Run the Bridge

```bash
cd bridge
npm run build
npm start
```

### 6.8 Test the Flow

1. **Create a claim:** Use the Holochain client or UI to call `create_claim`
2. **Check Twitter:** The bridge should post a tweet within seconds
3. **Reply on Twitter:** Reply to the tweet, including the Holochain hash
4. **Check Holochain:** After 5 minutes, the reply should appear as `ExternalCritique`
5. **Generate trace:** Call `generate_worldline_trace` to index your history
6. **Export N4L:** Call `export_to_n4l` to get text for SSTorytime

### 6.9 Package the Installable Bundle

Everything above builds this protocol for *the person who has the source
tree*. This step builds it for everyone else: a single
`epistemic-resonance-happ.webhapp` containing the DNA, the hApp, and the
practitioner UI, which a Holochain Launcher installs on its own.

```bash
cd epistemic-happ
scripts/pack-webhapp.sh
```

That one script replaces §6.2, §6.3, a UI build, and a zip step, in that
order — see its header for why each of them has a constraint that is not
guessable and was learned the expensive way. It genuinely runs the §6.2
`cargo build`s now; it did not until the live-verify suite was caught
passing a deliberately broken zome, because `hc dna pack` packages the
wasm on disk rather than compiling it. The output is
gitignored on purpose: the bundle to hand someone is the one just built,
not a stale copy found in the tree.

**Where it goes.** The `.webhapp` is the input to
[epistemic-resonance-desktop](https://github.com/StateofIntent/epistemic-resonance-desktop),
which packages it — via [Kangaroo](https://github.com/holochain/kangaroo-electron)
— into a standalone desktop app carrying its own Holochain conductor.
Copy the freshly built bundle into that repo's `pouch/` and follow its
README to cut a release. Installers for Windows, macOS and Linux are
published at
[releases/latest](https://github.com/StateofIntent/epistemic-resonance-desktop/releases/latest);
end users want those, not this file.

**Not the Holochain Launcher.** It is what the rest of this section
originally assumed, and it cannot install this bundle: its most recent
release is v0.400.0 from March 2025, bundling Holochain 0.4.1, and the app
manifest format changed at 0.6. It fails with a manifest parse error
rather than a version mismatch. The per-app packaging above is what
replaced that model.

**What changes when it is installed, and why that needed code.** A
Launcher-installed UI runs in a genuinely different environment from the
one every other instruction in this section produces, and the difference
is not cosmetic:

| | Developing against your own conductor | Installed as the desktop app |
|---|---|---|
| Who issues the app auth token | the UI, over the Admin API | the Launcher, before the UI loads |
| Admin API reachable from UI code | yes | **never** |
| Who signs zome calls | the UI, with credentials it authorized | the Launcher's own host signer |
| Connection settings shown | admin URL, app URL, app id | none — there is nothing to ask |

The middle row is the load-bearing one. The UI's original connect flow
opened an `AdminWebsocket` as its *first* action, so inside a Launcher
it would have thrown before rendering a single screen — a dead bundle,
not a degraded one. `mobile-ui/src/holochain.ts` now detects the host
environment and takes a path that never touches the Admin API; its
header comment documents both shapes in full.

**How far this is verified, and where that stops.**
`scripts/live-verify/launcher-packaging.mjs` runs the UI against a live
conductor with a launcher environment injected, and confirms it connects
with no user action, renders no connect form, publishes a claim that an
independent client then reads back off the DHT, and does all of it with
its saved admin URL pointed at a dead port — so a successful connection
is positive evidence the Admin API was never opened, rather than an
assumption. That harness was checked against a negative control: with
launcher detection forced off, it fails, which is the only reason its
passing means anything.

What is **not** verified: no real Holochain Launcher is installed in
this environment, so the bundle has never been installed by one. The
harness reproduces what a Launcher injects — the environment and a
host-side signer that lives outside the page — and is faithful in the
respect that decides this code path, but it is a stand-in. Two things
follow from that honestly: the `.webhapp` packs, unpacks and contains
what it should (checked directly, by unpacking it), and the UI works
under a faithful simulation of the host; a genuine first install is the
next real verification gap, and it is this one, not a hidden one.

---

## 7. The Theory in Plain Language

### 7.1 Why Not Just Use Twitter?

Twitter is a **maximally lossy channel** optimized for throughput, not fidelity. Your 10 years of rehab knowledge gets flattened to 280 characters, then to an engagement metric, then to "trending." Each hop destroys information.

This protocol is the **error-correcting code**:
- The source chain is the encoder — full context, typed critiques, semantic tags
- The DHT is the channel — distributed, redundant, survivable
- The human reader is the decoder — reconstructing meaning from preserved structure

### 7.2 Why Not Just Use AI?

AI is a **stochastic parrot** — sophisticated voltage manipulation without understanding. It has no body, no stakes, no context. It predicts the next token because it's probable, not because it's true.

This protocol uses **human agents as the measurement apparatus**:
- Each agent has their own source chain (their own body of knowledge)
- Each critique is typed and contextual (not a binary like)
- The topology of the graph is the truth function — no algorithm computes it

### 7.3 Why Holochain?

Because it's the only architecture that is:
- **Agent-centric** — each cell has its own membrane
- **Sharded** — no global bottleneck, no platform extraction
- **CEPTR-native** — designed as receptor-based computing from first principles
- **Promise-compatible** — validation is voluntary binding, not imposed obligation

### 7.4 Why This Matters

If you accept that:
1. The brain uses probability distributions, not binary logic
2. Understanding is non-algorithmic and context-dependent
3. Current platforms systematically destroy that context
4. Distributed systems can preserve it

Then this protocol is not optional. It is **necessary infrastructure** for any domain where human knowledge is being flattened by platform extraction.

The rehab hApp is the **first cell type**. The protocol generalizes to any domain: climate science, nutrition, software engineering, history.

---

## 8. Glossary

| Term | Definition |
|------|-----------|
| **CEPTR** | Composable semantic receptor framework — the predecessor to Holochain |
| **DHT** | Distributed Hash Table — the shared space where Holochain agents interact |
| **HRR** | Holographic Reduced Representations — vector compression technique (Plate 1995) |
| **Membrane** | A domain with shared promise geometry — a region of semantic spacetime |
| **N4L** | Notes for Learning — SSTorytime's query/input language |
| **Correlative Witness** | This project's bridge pattern: a durable, one-sided Holochain record that a DHT entry and an external post (e.g. a tweet) co-occurred — inspired by, but not equivalent to, a Ricardian contract, since there's no mutual agreement or enforceability |
| **Promise Theory** | Mark Burgess' framework where autonomous systems interact through voluntary promises |
| **Ricardian Contract** | (Reference concept, not implemented here) A contract that is simultaneously human-readable, machine-executable, and mutually enforceable between both parties — see Correlative Witness for what this project actually uses |
| **Semantic Spacetime** | A geometry where promises create curved manifolds of meaning |
| **Source Chain** | An agent's immutable, cryptographically signed history of all actions |
| **Stochastic Parrot** | Bender et al.'s critique that LLMs predict without understanding |
| **SWO** | Stacc's economic topology — burn-to-deploy L3/L4 chain architecture |
| **SynapticLink** | A link whose `LinkTag` carries an immutable initial `f32` conductance; its *effective* conductance is computed fresh at read time (`get_effective_conductance`, §2.6) from that initial value decaying since creation, plus a decaying contribution from each explicit `Reinforcement` — not literally "traversal frequency" (passive reads aren't tracked, only an agent's deliberate `reinforce_synaptic_link` call is) |
| **Worldline** | An agent's trajectory through semantic spacetime — their source chain |
| **WorldlineTrace** | A holographic index of an agent's worldline for fast retrieval |

---

## 9. Roadmap

### The protocol's present tense — READINESS item 8

**This protocol had a past tense and a future tense and no present tense, and
that was one fact rather than a family of gaps.** Append-only chains are the
past; `PreRegistration`/`Revelation` is the future; what was missing was
anything that reads on its own schedule. `grep -c infallible` over both zomes
returned 0, so nothing could happen except as the synchronous consequence of an
external call.

**`metabolic_tick` is the first `#[hdk_extern(infallible)]` here**, and the
count is now **6 in the coordinator and 0 in the integrity zome** — which is
the split SPEC §5.22 requires rather than a coincidence. `hdi` exposes no
`sys_time`, because every validating peer must reach the same verdict, so a
clock cannot be reached from a validator at all. `sys_time` and `schedule` both
exist in a coordinator, and Holochain's own zome split is the kernel/observer
boundary this needed; it had simply never been used on the observer side.

**Verified by watching something happen while nothing was calling it.**
`scripts/live-verify/metabolism.mjs`, 20 checks against a real conductor: first
tick **0.1s** after `start_metabolism`, second at **60.1s** against the 60s
floor, and the DHT byte-identical throughout. The central assertion is an
**absence of cause**, which is harder to test than a presence — a signal
arrives whenever anybody calls `create_claim` — so the harness opens with a
control (no tick before one is started, without which every later check passes
vacuously on a conductor already ticking) and then makes **no zome call at all**
between starting it and the end, because a poll would itself be the external
call whose absence is under test. A second tick is what separates a heartbeat
from a one-shot: `schedule()` fires once unconditionally, so one tick proves
nothing about recurrence.

**IT WRITES NOTHING, AND THAT IS A DECISION RATHER THAN A FIRST STEP.** Item 8's
deliverable was a caller that runs on its own clock, and the row itself says
every primitive an observer needs is already an extern — so the clock was the
gap. What is deliberately not added is an autonomous *writer*: under Invariant 6
every entry it wrote would be permanent, by anybody, for ever, and each tick
would spend a real §6 friction budget. **So the observation is an ephemeral
`emit_signal`** — it reaches a subscriber and touches neither the DHT nor the
source chain.

**What it should write is now item 9's question, and that is the ordering
finding.** Item 9 decides whether a membrane may publish an attributed
discourse-health reading. Decide it and the heartbeat has its content; build the
write first and a governance question gets settled by whoever implemented the
clock. **Invariant 9 is still not satisfied** — a tick that observes decay
drives nothing — so what changed is which half is missing: it was the clock and
the consequence, and it is now only the consequence. Claiming otherwise would
be the mechanism-that-reads-as-enforcement failure this file keeps recording.

**Two things the build taught, both by being wrong first.**

**The harness reported the scheduler as broken when it was working perfectly.**
`@holochain/client` 0.21 delivers a signal as `{ type: 'app', value: { cell_id,
zome_name, payload } }`, and a filter written against the older flat shape
(`signal.zome_name`, payload on `signal.data`) matches nothing — so it discarded
every signal, and the absence was indistinguishable from a function that never
ran. Isolated by calling `metabolic_tick` directly: it returned
`Ephemeral(60s)` and emitted a signal while the harness saw nothing. **The same
client change `bridge/src/index.ts:397` had not had**, which became READINESS
item 21: the bridge's guard was `undefined !== 'epistemic_coordinator'` on every
signal, so its real-time path had been dead since 0.21 and nothing noticed,
because a polling fallback kept the feature working with latency instead of
breaking it. **Closed 2026-10-21, and the one line was a third of it** — the
instrument built to watch it fail found two more defects behind it, one of them
in the polling path that still worked. See READINESS item 21 and
`scripts/live-verify/bridge-signal.mjs`, 25 checks.

**And an injection found a weakness in an assertion rather than confirming it,
which is the whole reason for injecting.** Injection AO added an autonomous
`create_entry` to the tick — and the harness **passed**. The no-write check read
`get_claims_by_domain(DOMAIN)`, only the domain the test seeded, and an
autonomous writer has no reason to write there: the assertion read as "the tick
wrote nothing" and tested "the tick wrote nothing *here*". The fix uses the
ticks' own chain-local `own_claims`, compared across ticks — a scheduled
function runs as the author of the chain it runs for, so anything it writes
lands on the chain the next tick counts, whatever domain it chose, and it needs
no extra call. AO now reds with `own_claims: 1, 2`.

### Where to start next time

**Four things, written here so none of them has to be reconstructed from a
conversation.** Each line says where its detail lives rather than restating it:
this section's own documented failure mode is a figure copied forward until it
goes stale, and a fifth copy of a number is not a handover.

1. **The roadmap is finished — 78 checked, one open.** Countable rather than
   trusted: `grep -c '^- \[x\]'` and `grep -c '^- \[ \]'` over this section
   answer 78 and 1. The open one is the surfacing item, and it is open by
   argument rather than by queue — every unsurfaced extern has a reason in a
   CI-gated table, so the next increment there needs a new argument, not the
   next row on a list.
2. **The gossip investigation is frozen as of 2026-10-11, with eight questions
   kept as a record** under *What is frozen* below. **The reopen condition is a
   user-visible failure, not a red tick**: an entry that never arrives at all, a
   report from somebody running the `.webhapp`, or a CI failure whose *first*
   occurrence is already outside everything documented here. A slow crossing, or
   another sighting of a mode already named, is this substrate's known behaviour
   and is not a reason to resume. The three instruments stay in place so that a
   real failure arrives already legible.
3. **Before mass adoption: the four items in the table under *Before mass
   adoption* below, in that priority order.** Cross-internet propagation on two
   consumer networks is first — cheapest, highest value, and the only one of the
   four that **cannot** be done in CI, because it needs two physical home
   networks rather than two datacentre VMs. Then scale beyond four nodes. ~~Then a
   propagation bound a user can rely on (a decision to state one, not a fix).~~
   **That decision was taken on 2026-10-19 and the row is closed** — the choice
   was the second option, surfacing closure rather than promising a bound, and
   what it took is in the row itself.
   **The fourth, the security review, has been run** — it found five defects
   and four are fixed; what it leaves is in its own row and in *What the
   security review found* below.
4. **A CONFIRMED defect in the foresight mechanism, and it is the one thing
   here that changes what the protocol can claim.** `reveal_deadline` is
   enforced against a timestamp the author writes: `hdi` exposes no `sys_time`
   (validation must be deterministic) and the host checks only chain-local
   monotonicity, so a commitment whose window has passed can be revealed by
   moving the authoring conductor's clock back inside it. **Measured, not
   argued** — `scripts/live-verify/clock-skew-reveal.mjs`, reproduced twice,
   with the honest refusal reproduced as the control in the same run. **And the
   forgery is permanent**: restoring the clock leaves it still reading as
   revealed, and Invariant 6 means it cannot be deleted. SPEC §5.22 carries the
   result and a MUST — do not present `get_foresight_record`'s `revealed`
   entries as evidence of foresight, nor derive an accuracy figure from them —
   which stands until READINESS item 14 closes it. The denominator is
   unaffected. *(The previous item 4 here, posting the upstream `kitsune2`
   draft, closed on 2026-10-12 as [holochain/kitsune2#673](https://github.com/holochain/kitsune2/issues/673)
   and is kept in the open-item table below rather than in this list.)*

**And the summary of those two halves, because "done" was being read as one
claim when it is two.** The basics are done: a release for early adopters — people
who install a `.webhapp` and expect rough edges — can ship today on the caveats
INSTALL.md already states in plain terms. **Mass-adoption grade needs the four
above** — three of them still, since the security review was the one needing
neither a second machine nor a second network and has now been run. What it
replaced itself with is smaller and still real: a harness that watches its own
fixes refuse the writes they were written to refuse.

### Where this is up to

CI now covers every layer that had a harness waiting for one — `zomes` (it
compiles and its units hold), `live-verify` (the soft layer above the promotion
gate), `conductor` (the protocol against a real DHT), `network` (an entry
crossing between peers), and `ui` (the screen held to the same invariants, in a
real browser).

What remains is blocked on different things, and the checkboxes below do not say
which — so this section does. **Two of these are not checkboxes at all**: they
are gaps recorded in prose, in §2.3 and in `SPEC.md` §11, and being written up
somewhere other than a to-do list is exactly how they stay invisible.

**Every piece of CODE blocked on nothing but effort is now done, and so is the
one item that *was* blocked on a recurrence** — a second item blocked on a
recurrence opened after that, the `real-gossip` forward leg, and **it has since
closed too**: the cause was found in the substrate, the check became two checks,
and what remained of it was frozen on 2026-10-11 rather than left standing as
work. **The clause is corrected rather than deleted, because for as long as it
stood it named an open item that was not one** — the open-item table below held
exactly one row, that row was optional, and it closed on 2026-10-12. A second
row opened the same day, from `scripts/validation-corpus/`'s first run, and
closed the same day too — it was a decision rather than a repair, the decision
was taken, and the SDK now absorbs the stall. The table is empty again, and
both rows are struck through rather than deleted for the reason this section
gives. The qualifier is load-bearing, and
was missing here while six documentation gaps sat at the end of this section
blocked on nothing whatsoever. A section whose whole argument is that a gap
written up outside a to-do list stays invisible should not open by implying
those six do not exist. Protocol versioning shipped and its deadline
is spent; the CI binary download retries; four browser intermittencies were
traced to one defect and fixed — the fourth being the same defect's second half,
which only became visible because the first fix let `main` fail again in a way
that named it; the address-keyed ceilings hold for one machine however it
connects; a room can ask somebody to leave; **`0.1.4` of both packages shipped on
2026-10-18 and is `latest` on the registry** — verified from the registry
rather than from a tarball, with a fresh install into an empty project
resolving `@holochain/client` `0.21.0` and both published tarball shasums
matching the build the live check drove against a real conductor; and the
`notes-ui` intermittency
was closed without waiting for its recurrence, by forcing the race its
written-up hypothesis described.

**This paragraph said the republish was "prepared down to a single command" for
a month after it had been run**, and a blockquote under it named that command as
the one open item needing a person. Both are corrected rather than deleted,
because two copies of one stale claim in a single section is how a sentence stops
being checked: the version on the registry and the version in this tree are both
`0.1.2`, so the command the blockquote asked for would have been refused by its
own script. The accurate figure is further down this section and always was.

**Current as of 2026-10-21 (checkpoint entry, the second that day), restructured on 2026-10-10 because the single table
had grown to fourteen rows with eight struck through and the live items were
buried inside the settled ones.** This section's own failure mode is a status
line that was true when written and went stale without anybody editing it — it
did exactly that for a day while [#134](../../pull/134) sat in CI, and did it
again for twenty minutes on 2026-10-12 while the last open row sat closed, so
the rows are written to be checkable rather than trusted, and the split below
is maintenance of that rather than tidying.

**2026-10-18, and the day changed two things in this section rather than one.**
The `0.1.4` publish shipped — both packages are `latest`, a fresh registry
install resolves `@holochain/client` `0.21.0`, and the published shasums match
the build the live check drove, so the registry copy can sign a zome call for
the first time since `0.21.1` floated on 2026-10-15. That closes the one row
here that was urgent rather than tidy. It took two publish runs, exactly as
READINESS.md said to expect, because the registry could not serve `agent-sdk`
yet when the script went to publish `mcp-server` — the refusal is the `0.1.1`
shape being prevented, not a fault.

**The other thing is a defect, and it is the more important of the two.** A
reading of the pre-registration path found that `reveal_deadline` is enforced
against a timestamp the author supplies, and a probe then confirmed it: a
commitment whose window has closed can be revealed by moving the authoring
conductor's clock back inside it, and the resulting record is permanent and
indistinguishable from an honest reveal. **It is the first defect in this
repository found by argument and then measured in the same day**, which is the
order this section's whole discipline asks for and had not previously been
tested on something that mattered. SPEC §5.22 carries it with a MUST; item 4 of
*Where to start next time* above is now that MUST rather than an optional
upstream errand. **Nothing about it is in `main` as a fix** — only as a
documented constraint — so anybody reading `revealed` as a track record today
is reading something the protocol does not vouch for.

**Nothing is open against the roadmap, for the first time. The roadmap being
finished is not the same as being ready for a crowd — the four items under
"Before mass adoption" below are the difference, and they are the work this
project turns to next.** The table below is kept with its single row struck
through rather than emptied, because a section whose argument is that a closed
item should be marked rather than deleted cannot make an exception for its own
last row.

**2026-10-20, and the day closed READINESS item 10 — the conductance
half-life — by a route its own queued plan had ruled out as expensive.** The
tension was real and SPEC §7 had carried it for weeks: `min_effective_conductance`
let a reader set their own bar, but the *rate* at which elapsed time discounted
a connection was one constant applied to every membrane, converting time into a
number readers act on with no promiser behind it. The queued fix was to declare
it per membrane in the `Constitution`, and that is still the better
Promise-Theory shape — but `Constitution` is an **integrity** entry, so the
field changes the DNA hash, and §11.1 is explicit that a different hash is a
different network rather than an upgrade. **What shipped instead makes the
READER the promiser**: `ConductancePolicy.half_life_secs`, where `None` is
exactly the old thirty days and supplying it states a forgetting schedule the
reader owns. `PROTOCOL_VERSION` stays 9, the integrity zome is untouched, and
no installed hApp reinstalls.

**Two things about it are worth carrying forward, and neither is the feature.**
First, **the row's own "blocked on" column was wrong** — it said the work needed
"nothing but a `protocol_version` bump and one migration judgement", and the
resolution needed neither, because the blocker described the cost of a design
rather than the cost of the goal. That is the second time in two days a row's
stated blocker turned out to be the thing that was wrong (item 12 was the
first), which is an argument for writing *what* is blocked rather than *what it
would take* — a goal outlives the design you had in mind for it. Second,
**half the complaint survives and is recorded rather than quietly closed**: a
reader who supplies no policy still gets thirty days with no promiser, because
unlike an attestation filter a half-life has no neutral "off" position — time
passes whether or not anybody promised a rate. The strict reading of Invariant
#1 would be *no promiser, no decay*; that changes what every existing
conductance read returns, was deliberately not taken, and sits in SPEC §7 as
the remaining half.

**Verified live and watched failing twice, both predicted in advance.**
`trust-lenses.mjs` 27 → 31 checks, all green against a real conductor and a
real browser, with a setup guard that refuses to run if a short half-life
discounts nothing. **AJ:** the non-positive fallback removed — **1 red of 31**,
exactly the zero-half-life check and nothing else. **AK:** the reader's promise
ignored in `get_discourse_health` — **the setup guard fired and no check ran**,
which is the stronger of the two results, because it proves the four new
assertions cannot pass vacuously. Coordinator tests 67 → 72.

**AND THIS SECTION FOUND TWO STALE BLOCKERS WHILE LOOKING FOR SOMETHING ELSE,
which is the case this section exists for.** Neither was touched by the work
above. **READINESS row 6** says the `0.1.4` publish "is outstanding and needs
credentials" — it is not: both packages are `0.1.4` on the registry, checked
against the registry rather than inferred, and this section records the
verification two days earlier. **READINESS row 8** says it is blocked on 5f,
and 5f closed on 2026-10-18 by discovering it needed neither a second conductor
nor `network.sh`; what it delivered is a second agent on one conductor for
probing authorship rules, which is not obviously the per-agent friction budget
row 8's arithmetic wants. Row 6 is corrected; **row 8 is flagged as a question
rather than resolved**, because asserting it unblocked on this reading would be
the same error in the other direction. **One genuinely open publish follows from
it**: `agent-sdk` is `0.1.5` in this tree and `0.1.4` on the registry, so item
12's `closureOf` is unpublished.

**2026-10-20, LATER THE SAME DAY: four more rows closed, and the pattern across
them is worth more than any of them.** Item 15's code half — `npm audit` in
`mcp-server` from 4 vulnerabilities (one CRITICAL) to **0**, by a plain relock,
exactly as the row predicted, with `package.json` untouched; verified past the
audit number against a real conductor, because a clean audit on a broken
package is worse than a dirty one on a working package. Item 5e — `enumerate.mjs`
now sees a coordinator pre-check that shadows a validation rule, nine such
sites, and the sweep answers the row's open question with **no others**. Item 7 —
the reasoning for `partition-rejoin`'s deliberate red now lives in the harness
where a reader of the red will find it. Item 8's dependency — **resolved by
measurement rather than judgement.**

**FOUR BLOCKERS WERE WRONG, IN FOUR DIFFERENT WAYS, AND THAT IS THE FINDING.**

| row | said | actually |
|---|---|---|
| **10** | needs a `protocol_version` bump and a migration judgement | needed **neither** — the blocker had priced the `Constitution` design, not the goal |
| **15** | needs credentials | the `0.1.4` publish had **already shipped**, two days earlier, and this file said otherwise |
| **7** | "Nothing" | true of **one of its two options**; the retry half is refused on merit |
| **8** | blocked on 5f | **satisfied** — friction is keyed on `AgentPubKey`, not on the conductor |

**The common shape is a blocker that describes WHAT IT WOULD TAKE instead of
WHAT IS BLOCKED.** "A `protocol_version` bump" was the cost of one design for
item 10's goal, and the goal was reachable without it. "Credentials" was true
of a publish that had happened. "Nothing" was true of half a row. "5f" was a
dependency nobody had measured. **A goal outlives the design you had in mind
for it, and a blocker written as a cost goes stale the moment somebody thinks
of a cheaper route** — which is exactly what this section exists to catch, and
it did not catch these, because the rows read as specific rather than as
assumptions. The rule going forward: write the obstacle, not the remedy.

**Item 8's resolution is the one worth reading, because it turned a judgement
into a measurement.** Its 5f dependency rested on the friction cap — 20 per
rolling hour, so one observer saturates and a metabolic loop must be
multi-agent. Nobody had checked whether the cap is per agent or per conductor.
It is **per agent, by construction in both zomes**: the integrity side is
`count_recent_actions_since_checkpoint(author: AgentPubKey, ..)` over
`must_get_agent_activity(author, ..)`, and the coordinator side is `query()`
over the caller's own chain. 5f's `callOther` publishes under a genuine second
`AgentPubKey`. So the infrastructure exists and never needed a second
conductor. **What remains is the work, not a dependency** — and a coordinator
change, so no DNA hash bump.

**IT IS STILL NOT BUILT, AND THE REASON IS INVARIANT 6 RATHER THAN EFFORT.**
Everything a scheduled observer writes is permanent and un-deletable, and it
spends a real friction budget every tick. Switching on an autonomous writer is
the least reversible change this protocol offers, so what it writes, how often,
and under whose key are decisions to take deliberately rather than defaults to
inherit from whoever implements it first.

**AND AN INSTRUMENT FIRED, which is the whole reason §9's gossip freeze left
them in place.** `partition-rejoin` went red twice on [#296](../../pull/296) —
a **comment-only** change to `partition-rejoin.mjs` itself, which is the
cleanest control this question has ever had, since a comment cannot slow a
network. Both runs failed on the `<= 60s` precondition while **every rejoin
assertion passed**, and both reported `baseline crossed in 421.1s` — **the same
figure, to a tenth of a second, across two independent runs.** Variance does not
do that. The reading it suggests is a **deterministic timeout or fixed retry
schedule rather than a distribution**, and the record fits: 415s, 421.1s,
421.1s and 424.9s all sit within ~5s of 420s, while 929.1s and 943.0s cluster
near 936s. If a constant is being hit, the number is in `kitsune2`'s backoff or
round scheduling and not in a propagation distribution.

**That is recorded and deliberately NOT acted on.** The freeze's reopen
condition is *"a CI failure whose FIRST occurrence is already outside everything
documented here"* and explicitly **not** another slow crossing. A repeated
identical constant is arguably outside it — nothing here describes the slowness
as deterministic — but reading it that way reopens an investigation this project
shut on purpose, and that is a decision about where to spend effort rather than
a measurement. **The instruments did their job: the signal arrived legible.**
Ruling on whether it clears the bar is the one thing here that needs a person
and is not a publish.

**WHAT NEEDS A PERSON, and it is a short list.** The **publish** closes 15 and 6
together and needs `npm login` plus a browser second factor — `agent-sdk` is
`0.1.5` here against `0.1.4` published, so item 12's `closureOf` is unpublished,
and the dependency-range flip belongs to the publish run itself for the
`ETARGET` reason the sequence documents.

**That publish is now PREPARED rather than merely queued, on `release/0.1.5`,
pushed 2026-10-20.** Everything that does not need credentials has been run and
passed at `0.1.5`: both builds, `check-packages.mjs`, both `npm publish
--dry-run`s, and — the one that matters — `published-packages.mjs` against a
real conductor, where the INSTALLED SDK authorized signing, wrote a claim the
network accepted, an independent read found it, and the installed MCP server
returned that same claim through a tool call, resolving `@holochain/client`
`0.21.0`. `mcp-server` is bumped to `0.1.5` with its range tightened to
`^0.1.5`, because a range only reaches an installer if it is published.
**Its lock is left stale ON PURPOSE and the branch cannot pass CI** — `ETARGET`
confirmed by running it, not predicted — and that clears at step 4 of the
sequence. No pull request was opened, because one sitting red reads as broken
work. **The credential boundary is earlier than the 0.1.4 sequence implies:**
`npm whoami` is `E401` and `publish-packages.sh` fails on that before any other
check, so not even the script's own dry run can be driven without logging in,
which is why those checks were run individually instead. READINESS's *0.1.5
publish sequence* carries the five remaining steps. **Item 9** is one governance decision.
**Item 20** is three readings and a decision each, batched onto the next
`protocol_version` bump. **Item 8** needs the go-ahead above. **Item 11** sits
behind 9. Everything else on the roadmap is done.

**CHECKPOINT, end of 2026-10-20. Eight queue items closed in one day, and the
roadmap now has nothing on it that is blocked on effort.** In order: **10** (the
conductance half-life becomes the reader's promise), **15** (`mcp-server`'s
advisories, 4 to 0 by a plain relock), **5e** (shadowed pre-checks, nine of
them, sweep says no others), **7** (why `partition-rejoin`'s red is
deliberate, said in the harness), **8** (the protocol's present tense), **6**
and **15**'s publish half (`0.1.5` on the registry), and **9** (a discourse
reading becomes somebody's signed promise). Eleven pull requests, #291 to #301.

**THE ONE FINDING THAT OUTLIVES ALL OF THEM is about this file's own "blocked
on" column, and it is now five for five.** Every row closed today had a blocker
that was wrong, and wrong in the same direction:

| row | said | actually |
|---|---|---|
| **10** | needs a `protocol_version` bump and a migration judgement | neither — it priced the `Constitution` design, not the goal |
| **15** | needs credentials | the `0.1.4` publish had already shipped |
| **7** | "Nothing" | true of one of its two options |
| **8** | blocked on 5f | satisfied — friction is per `AgentPubKey`, not per conductor |
| **9** | "one governance decision" | that, **and a framing that was not implementable**: a membrane has no key |

**The shape is a blocker describing WHAT IT WOULD TAKE instead of WHAT IS
BLOCKED.** A goal outlives the design you had in mind for it, so a blocker
written as a cost goes stale the moment somebody finds a cheaper route — and
these read as specific rather than as assumptions, which is why this section
did not catch them. **Write the obstacle, not the remedy.** Item 9 adds a
second failure mode worth naming separately: a row can be blocked on nothing
and still be *unbuildable as written*, because its own sentence assumes
something false about the protocol. "Let a membrane publish its reading" was
never possible — only an agent has a key — and no amount of unblocking would
have revealed that. **A row's framing deserves the same scepticism as its
blocker.**

**WHAT TODAY ADDED TO THE PROTOCOL, in one line each.** Readers now promise
their own forgetting rate (§7, item 10). The validation corpus can see a
coordinator pre-check that shadows a rule, and knows the difference between one
with a raw-write bypass and one without (item 5e). **The protocol has a present
tense** — `metabolic_tick`, the first `#[hdk_extern(infallible)]` here, which
the host runs with no caller and which deliberately writes nothing (item 8).
And an aggregate that used to dead-end at the caller is now an attributed,
critiquable Claim, with two agents demonstrably disagreeing about the same
membrane and nothing adjudicating between them (item 9).

**THREE THINGS FOUND BY BUILDING RATHER THAN BY LOOKING, and each is recorded
where it was found rather than only here.** `@holochain/client` 0.21's signal
shape made a working scheduler look broken, and the same unmade change means
**`bridge/src/index.ts` has been discarding every signal since that release** —
masked by its polling fallback, which is why nothing noticed (item 21 — closed
2026-10-21, and the fallback turned out to be masking a second defect of its
own). An
injection that was meant to confirm a safety assertion **found a hole in it
instead**: "the tick wrote nothing" was testing "the tick wrote nothing *here*",
because the check read only the test's own domain. And `PublishedReading`
returned only an `ActionHash` while `validate_critique` needs an EntryHash, so
a reading was critiquable in principle and not in practice.

**AND AN INSTRUMENT FIRED THAT NOBODY HAS RULED ON.** `partition-rejoin`
reported `baseline crossed in 421.1s` **twice, identically, to a tenth of a
second**, across two independent runs of a comment-only commit. Variance does
not do that. The reading it suggests is a deterministic timeout rather than a
distribution, and §3's seven measurements fit it: four within ~5s of 420s, two
near 936s. It is recorded and deliberately not acted on, because §9's reopen
condition is a first occurrence outside everything documented and whether a
repeated constant clears that bar is a decision about where to spend effort
rather than a measurement.

**WHERE TO PICK UP. Nothing is blocked on effort; everything open needs a
person, and that is a different state from any previous checkpoint.**

> **AND THAT CLAIM WAS WRONG WITHIN A DAY — item 21 was pure effort, and the
> row below says so.** Kept rather than edited, because the error is the
> interesting part: this checkpoint's own central finding is that a blocker
> describing WHAT IT WOULD TAKE instead of WHAT IS BLOCKED goes stale, and
> then it read item 21's "Nothing technical" as a person-shaped blocker
> without checking the sentence immediately after it, which names an
> instrument and is pure labour. **Five rows were audited for that fault and
> the sixth was committed in the same breath.** A blocker summarised is a
> blocker not re-read.

| open | what it needs |
|---|---|
| ~~**20**~~ | **CLOSED 2026-10-21, and no bump was needed.** The readings were effort, not a person — the row says so itself (*"the cost of acting is the constraint, not the analysis"*) — and they found that **two of the three cannot be enforced DHT-side at all** (both fields live in a private entry whose content validation never sees) while the third was already decided in the source and in SPEC §5.21. The row priced an action none of them needs. See READINESS item 20 |
| ~~**21**~~ | **CLOSED 2026-10-21.** The row was right that the evidence was the work and wrong that it needed a person — building the way to watch cost effort and nothing else. It also found that the known one-line fix was a THIRD of the defect: applied alone it leaves every tweet carrying an unreadable hash. See READINESS item 21 |
| ~~**11**~~ | **CLOSED 2026-10-22: the swarm ran.** Five agents, three dispositions, one the deliberate minority, on a DHT minted for the run — `scripts/swarm.sh` plus `scripts/swarm/`. **The scratch DHT is enforced, not conventional**, and the check fired on its first use: agents installed without the network seed had silently formed their own network. **Dispositions are mechanical rather than generated** — every rule is a property of the data a reader can audit — and **thresholds are published as `Constitution` promises before any agent acts**, so the standard each judges by is itself critiquable. **It produced the result the `protocol_version: 10` fork was for**: three critiques of one target in one round recording `saw 0 of 2`, `saw 1 of 2`, `saw 2 of 2` — genuinely different views, retained at write time and unrecoverable afterwards. **The graph is ACTIVE, not autopoietic**: the DNA still does nothing on its own clock (item 22), and no ranking is computed (Invariant 1). See READINESS item 11 |
| ~~**the 421.1s**~~ | **RULED 2026-10-21, and it was a measurement rather than a decision.** `awaitConvergence` samples every **5 seconds**, so two crossings in the same window report an identical figure by construction — the tenth of a second is accumulated call overhead over a fixed poll count, not the network. *"Variance does not produce the same figure twice to a tenth of a second"* is backwards for this instrument, and the cluster cited in support (*"inside ±5s of ~420s"*) **is the sampler's step size**. So it is another sighting of a mode already named, which §9's reopen condition excludes. **No reopen.** The harness now prints its resolution beside every figure. See READINESS §3 |

**Cross-internet propagation on consumer networks was measured on
2026-10-22, the two-home-router case included** — home broadband to a mobile hotspot, both directions, with a
negative control: under 2s to gossip one entry between discovered peers, under
111s including discovery, and no crossing at all in 600s once the seeds
differed. **It still cannot be done in CI** — it needs two physical consumer
networks, which is the one thing no runner provides — but it is no longer
unmeasured: the laptop was carried to another household on a different ISP and
four claims crossed, all under 7s. READINESS §3 carries every run and what they
still do not cover; `docs/cross-internet-runbook.md` carries the procedure.

**2026-10-21. Item 21 closed, and the day's finding is that the thing standing
in its way was not a person but an INSTRUMENT — and that building the
instrument found two more defects than the item named.**

Item 21 was one line: the bridge's signal guard read `signal.zome_name` against
the nested shape `@holochain/client` 0.21 delivers, so it evaluated
`undefined !== 'epistemic_coordinator'` on every signal — always true — and the
handler returned before doing anything. Its blocker said **"Nothing
technical"**, and the sentence immediately after it described the whole job:
*a way to observe the bridge receiving a signal, which does not exist yet.*
That is effort, not a decision, and yesterday's checkpoint still counted the
row as needing a person. **The blocker was right that the evidence was the
work. It was wrong that the evidence needed somebody.**

**What made the bridge unwatchable was never the conductor or Twitter.** Every
decision lived inside a method of a class whose module calls `main()` at
import, so reaching the parse meant connecting a conductor *and* holding four
Twitter secrets. `bridge/src/signal.ts` now holds the parse, the hash encoding
and both tweet builders as pure functions, and
[`scripts/live-verify/bridge-signal.mjs`](scripts/live-verify/bridge-signal.mjs), 25 checks,
drives **those** against signals a real coordinator emits — not copies of them.
A harness carrying its own parse would have gone green while the bridge stayed
broken, which is this file's *a prober proves the rule it probes* in its purest
form.

**AND THE ONE-LINE FIX WAS A THIRD OF THE DEFECT.** Applied alone, it turns the
real-time path back on and the bridge then posts `Full context: \u0003Q...`:
a hash arrives as 39 raw bytes, and interpolating a `Buffer` into tweet text
yields mojibake. **That second defect is in the path that still WORKED** —
`pollUnbridged` formats it identically — so the fallback everyone credited with
keeping the feature alive had been composing unreadable pointers all along, and
the Correlative Witness Principle's step 1, *"the tweet references the DHT
hash"*, was true of no tweet the bridge ever built. A third followed from the
other end: `pollMentions` matched `/0x[a-fA-F0-9]{64}/`, an Ethereum shape a
39-byte Holochain hash is not in any encoding, and passed the match on as a
**String** where the zome wants an `EntryHash` — so the Twitter-to-Holochain
leg could not fire, and failed into a `logger.error` nobody reads.

**The second and third are the same binding seen from both ends, and they
disagreed with each other as well as with reality.** Nothing had ever compared
the format the bridge writes with the format it reads, because the two sides
were four hundred lines apart and neither was reachable from a test. Both now
come from one module and the harness gates the round trip — written, matched,
decoded back to the bytes the signal carried, accepted by the zome.

**The negative evidence is four runs, and the ordering is the point.** All
three defects live: 14 reds of 19 — **but most of that is cascade, not
evidence**, since no parse means no hash and three sections red for want of an
input. So each defect got its own injection, and the third needed one most:
**defect 3 was MASKED by defect 2** (while the tweet carried raw bytes, the
reverse-leg checks red whatever the pattern was) exactly as defect 2 was masked
by the polling fallback and defect 1 by both. **One defect hidden by a
fallback, hiding a second, masking a third** — and the measured reds are 7, 1,
7 and 4 for the four injections, one of which came in at 1 where 2 was
predicted. That shortfall is recorded rather than smoothed: two of the three
controls pass with the ownership guard deleted, so a single check is all that
stands between that module and claiming every signal on the interface.

**CI compiles `bridge/` for the first time.** Nothing was building that
directory at all, which is part of how this survived — though `tsc` would not
have caught it either, since the handler took `any`. `conductor.yml` now builds
the bridge and runs the harness beside `mew-lifecycle`, which is its pair: that
one covers the bridge's zome surface, this one covers the bridge's own code.
**Still unverified: the live X API.** Nothing here posts a tweet, and the
service's `start()` is still unexercised.

**And then item 20 went the same way, within the hour.** Its blocker also
said **"Nothing technical"**, also described the work two sentences later
(*"the cost of acting is the constraint, not the analysis"*), and the analysis
was effort. **Three readings, and the row's expensive part — a
`protocol_version` bump — turned out to be needed by none of them**: two of the
three pre-checks cannot have a validation twin at all, because `prediction` and
`salt` live in `SealedPrediction`, this zome's only private entry, and the
integrity zome already says at the arm where a rule would go that a private
entry's content is not available there. The third had been decided twice over,
in the source and in SPEC §5.21, before the row existed — `enumerate.mjs`
flagged it because a sweep reads conditions and cannot read the comment four
lines above them.

**Both readings then found something the row had not asked about, and both were
measured rather than argued.** `prediction: "."` is accepted, revealed, and
counted among kept commitments indistinguishably from a real one — so **"not
empty" is a proxy for "not vacuous" and the proxy does not hold**, and a rule
would refuse the one input nobody would ever use. And the salt check **fails at
its own stated purpose**: it exists so a prediction is not "recoverable from
its hash", and `salt: "."` is accepted. The achievable version is an entropy
requirement, which **no validation rule can check** — entropy is a property of
the process that made a string, not of the string. §5.22's shape a second time.

**Then item 11's blocker went the same way, which makes three.** Its two
dependencies — items 8 and 9 — had both closed the day before, leaving *"a
measurement nobody has designed"*. **Designing a measurement is effort.**

**THE DESIGN FINDING IS THAT THE DISCRIMINATOR IS NOT IN THE DIVERGENT ACT.**
Exploration and degradation produce identical writes — same entry type, same
modes, same thresholds — which is why the row could not find a measurement by
looking at the write. What separates them is RECEPTION: a species proposed on
unusual grounds is exploration if agents who did not share the proposer's
priors take it up, and noise if nobody does. The nearest thing that existed
could not say that — `get_critique_species_adoption_count` returns `links.len()`
**including the proposer's own citations**, so a species one agent invented and
then cited fifty times reported fifty, indistinguishable from fifty adopters.
The comment that deleted the old self-declared `adoption_count` field called
that derived count "the real, query-time replacement"; **a derived number one
agent can drive alone is barely better than a declared one.**

`get_species_adoption` decomposes the same links by author and reports
**components and no score** — an exploration index would be the fabricated
scalar §2.5 refuses, and would read as a verdict on an agent. A pure read, so
per SPEC §11 it is coordinator-only: no DNA hash change, no bump.

**THE HONEST LIMIT ANSWERS THE ROW RATHER THAN SATISFYING IT.** Adoption is
visible only after others have had the chance to adopt, so **this cannot clear
a divergent observer in advance.** Item 11 asked for a measurement that would
make running divergent observers SAFE; what is achievable makes them
OBSERVABLE. Nothing here can offer the first, and the remaining work should not
be planned as though it can.

**And surfacing it found a staleness defect nothing had noticed.** The taxonomy
tab's figures were as of connect time and never moved — `loadTaxonomy()` ran on
connect and after proposing a species and nowhere else — because the old check
confirmed adoption through an independent zome read and never looked at the tab
again. That mattered more once adopters were shown: "nobody has used it yet" is
a stronger false statement than a stale 0, and adoption by another agent is
something a session cannot learn any other way.

**Three rows in two days whose blocker named a person and meant labour, each
caught by reading the row's own next sentence.** The checkpoint above was
written by summarising those sentences, and the summary is where all three
errors entered. **A blocker summarised is a blocker not re-read**, and the
practice that follows is to re-read the row, not the handover.

**And then the 421.1s, which makes four — except this one was filed as a
judgement call rather than as a person-shaped blocker, so it is the same
mistake in a different costume.** The row said *"that is a call about where to
spend effort rather than a measurement"*. The effort was reading one constant
in the harness that produced the figure: `awaitConvergence` samples every
**5 seconds**, so it reports `polls × (5s + two zome calls)` and **every true
crossing inside one window collapses to a single figure.** The tenth of a
second comes from accumulated call overhead over a fixed poll count — from the
sampler, not the network.

Simulating the loop's own shape: true crossings at 418.0s, 419.5s, 420.9s and
421.0s **all report as 421.1s**, and crossings spanning 416.0s–421.0s produce
just two distinct values. So *"variance does not produce the same figure twice
to a tenth of a second"* is exactly backwards here, and the cluster offered in
support — *"inside ±5s of ~420s"* — **is the step size of the sampler**, a fact
about the instrument restated as a finding about gossip.

**This does not refute the deterministic-timeout reading; it shows the
observation cannot distinguish it from ordinary variance**, which is the weaker
and honest claim. Resolving it would need a sampler finer than the effect. So
the ruling is **no reopen** — another sighting of a mode already named, which
§9's condition excludes explicitly — and `partition-rejoin.mjs` now prints the
poll count and resolution beside every figure, at all four sites, because three
others were inviting the same inference.

**FOUR ROWS IN TWO DAYS, one shape: a blocker written from the conclusion
rather than from the obstacle.** Three named a person and meant labour; the
fourth named a judgement and meant arithmetic. In every case what resolved it
was re-reading the row's own subject instead of the handover's summary of it —
and the 2026-10-20 checkpoint's central finding was *that exact fault*, audited
across five rows, while four more sat open in the same file.

**Where that leaves the roadmap: item 11's own subject — running a deliberate
minority of observers, which is a deployment rather than a build** — and the
items under *Before mass adoption* that need hardware or a person's decision:
two consumer networks, scale beyond four nodes, the sybil position, and an
outside audit. **Nothing else is blocked on effort, and that claim has now been
checked against each row's own sentence four times rather than summarised.**

**CHECKPOINT, end of 2026-10-21. Four open rows closed or ruled, and every one
of them had been filed as needing a person.** Items **21**, **20**, **11**'s
blocker and the **421.1s** ruling. Five pull requests' worth of work on one
branch; the roadmap count is unchanged at 78/1 because none of these was a
roadmap row.

**THE FINDING THAT OUTLIVES ALL FOUR is the same one yesterday's checkpoint
made, and yesterday's checkpoint committed it while making it.** It audited
five closed rows, found every blocker wrong in the same direction — *a blocker
describing what it would take instead of what is blocked* — wrote "write the
obstacle, not the remedy", and then summarised four still-open rows as needing
a person. **All four were labour.** Three named a person and meant effort; the
fourth named a judgement call and meant arithmetic.

| row | its blocker said | what it actually needed |
|---|---|---|
| **21** | "Nothing technical" | the instrument named in its next sentence — pure effort |
| **20** | "three readings and a decision each" | the three readings, which it then calls "not the constraint" itself |
| **11** | "a measurement nobody has designed" | designing the measurement |
| **the 421.1s** | "a call about where to spend effort rather than a measurement" | reading one constant in the harness that produced the figure |

**The mechanism is now specific enough to act on: the error entered at the
summary, not at the row.** In all four cases the row's own next sentence named
the work, and in two cases the correct reading was already written down
somewhere else in the repository — `assert_expertise`'s decision sat twelve
lines above the check and again in SPEC §5.21, and §9's cross-internet entry
says "each inside one poll" where the summary table said "5.0s". **A blocker
summarised is a blocker not re-read**, and the practice that follows is to
re-read the row rather than the handover.

**WHAT CLOSING THEM FOUND, in each case more than the row asked for.** Item
21's one-line fix was **a third of the defect** — applied alone it ships a
bridge whose every tweet carries an unreadable hash, because a hash reaches the
tweet as 39 raw bytes, in the polling path that still *worked*; and a third
defect sat behind that, a reverse leg matching an Ethereum-shaped hex string no
Holochain hash can be. **One defect hidden by a fallback, hiding a second,
masking a third.** Item 20 found that two of its three candidates **could never
have been rules at all** — their fields live in a private entry whose content
validation never sees — and that one of them fails at its own stated purpose,
since `salt: "."` is accepted and entropy is not a property a validator can
check. Item 11 found that the number it was meant to replace is **self-
inflatable**: `get_critique_species_adoption_count` counts the proposer's own
citations, so fifty self-citations and fifty adopters are the same figure.

**AND THE 421.1s TURNED INTO A SWEEP, which is the day's second-largest
result.** The repeated constant was the sampler: `awaitConvergence` polls every
5 seconds, so every true crossing inside one window reports the same figure and
the tenth of a second is accumulated call overhead. *"Variance does not produce
the same figure twice to a tenth of a second"* is backwards for a quantised
instrument. **Three more harnesses were reporting figures the same way**, and
one is a headline: the single cross-internet crossing cited as **"5.0s" is an
upper bound of 5s**, which *understates* the substrate — the opposite error to
the 421.1s, from the same cause. All four now print their resolution.
`network-partition.mjs` then reproduced the phenomenon live in one run —
`nodeA 884.8s (poll 177)`, `nodeB 884.8s (poll 177)`, identical to a tenth of a
second — with the caveat that those two were measured concurrently and so are
not a perfect analogue.

**Three defects were found by SURFACING something rather than by building it.**
Putting item 11's measurement on the taxonomy tab exposed that
`loadTaxonomy()` ran on connect and after proposing a species and **nowhere
else**, so that screen's figures were as of session start forever — invisible
because the old check confirmed adoption through an independent zome read and
never looked at the tab again. And CI had **never compiled `bridge/` at all**,
which is part of how item 21 survived.

**WHERE TO PICK UP. For the first time this is not a list of unblocked work.**

| open | what it needs |
|---|---|
| **11**'s own subject | running a deliberate minority of observers — an operational deployment, not a build. The measurement now exists to read it by, and **constrains the experiment**: classification lags adoption, so a short run yields the all-self case for exploration and degradation alike |
| ~~**two consumer networks**~~ | **MEASURED 2026-10-22, including two physical home networks.** A mobile CGNAT pair both directions with a negative control, then four crossings between two separate households on different ISPs — all under 7s, and the conductor log puts transit itself sub-second (READINESS §3). Still impossible in CI. The returning-offline-node case is **now measured too and is the worse result** — a brand-new node gets the full history in ~15s, while a peer returning from an absence takes **minutes, scaling with how long it was away**: ~305s after 154s offline, ~690s after 884s, both unaided and bracketed (READINESS §3b) |
| **scale beyond four nodes** | **READ, AND THE ANSWER IS EFFORT — this cell said "it has not been read" while its own second half was the answer.** `scripts/live-verify/scale-dht.mjs` quotes this row in its header and settles it with numbers: *"That blocker read like hardware and is not — a conductor is ~95-98 MB and ~8% of one core, so twenty is about 2 GB and 1.5 cores. What was missing was not machines but a decision about WHAT TO ASSERT."* It has run at **12 shared members plus 1 isolated control** via `network.sh start-scale`, and `EPI_SCALE_NODES` parameterises it. What remains is a run ABOVE twelve — see the *scale beyond twelve* row below, which is this row's successor and the current one |
| **the sybil position** | a person standing behind it before inviting a crowd. Explicitly not technical |
| **an outside audit** | a person, and money |
| **the live X API** | credentials. Nothing here posts a tweet, and the bridge service's `start()` is still unexercised |
| ~~**22** — Invariant 9's consequence~~ | **DECIDED 2026-10-21: no autonomous write.** The tick keeps emitting an ephemeral signal; a reading is published when a person chooses to. Nothing was built — the status changed, which is the point: a tick writing nothing because nobody decided is one implementation away from writing something. **Three reasons:** there is no consumer (`publish_discourse_reading` is itself unsurfaced), Invariant 6 makes it the least reversible change available (the off switch stops future writes and nothing else), and a reading is somebody's *signed* promise — an unattended writer makes permanent attributable promises while its agent is not watching. **Enforced, not stated:** `metabolism.mjs` asserts the tick's chain does not grow, watched failing as injection AO. **Cost, stated plainly: Invariant 9 stays unsatisfied, now by choice** — and 6 and 9 are in tension, ~~by construction, which no implementation resolves~~ **between two IMPORTS rather than by construction, corrected 2026-10-26 to match SPEC §5.22's note, which had already said so.** That note records: *"neither 6 nor 9 is a Promise Theory axiom. Invariants 1, 2, 4, 5 and 8 are derivations from autonomy, typed promise bodies and observer-local assessment. 6 and 9 are **imports** — 6 from an immutable-ledger ethic and the substrate's refusal of delete ops, 9 from autopoiesis. Promise Theory therefore cannot adjudicate between them, because it speaks to neither; and the conflict is between two imported axioms rather than between two consequences of the model, which is a different kind of problem and a smaller one."* **THIS MATTERS BEYOND TIDINESS, because the uncorrected wording lends this decision authority it does not have.** Item 22 is titled *Invariant 9's consequence*, so a reader reasoning from it — *may an unattended agent write here at all?* — inherits what looks like an axiomatic bar and is in fact two imports and a judgement. **And the third reason above arguably inverts on Promise Theory's own terms:** a scheduled tick runs as the author of the chain it runs for, so it holds the key and its promises ARE its own; PT locates agency in the keyholder and does not model the human behind it. *"Permanent attributable promises while nobody is watching"* is therefore an **accountability** objection, not an autonomy one — which is a reason to argue it on its merits rather than to borrow an axiom for it. Open-work **7.13** is where that distinction is load-bearing. See READINESS item 22 |
| **the raw-payload extern** | a protocol surface decision — whether this repository wants an extern existing only so tests can reach derived fields. It would close the 8 `needs_extern` foresight rules (READINESS 5g); corpus authoring will not |

**The one row above that deserves the treatment the other four got is *scale
beyond four nodes*.** Its stated blocker is "a run at tens of nodes", which
reads like hardware — but arc sizing, gossip load and DHT behaviour are all
testable with conductors on one machine, and `network.sh` already parameterises
nodes A through D. Whether that is effort or hardware has not been checked
against the row's own sentence, and on today's evidence that check is worth an
hour before anybody budgets a cluster.

**CHECKPOINT, end of 2026-10-22. Six more rows closed, two protocol forks taken,
and the first autonomous population this graph has had.** Items **5g**'s last
eight rules, **22** (decided and then enforced), **23** (the O dial), **24** (the
past cone, `protocol_version: 10`), **25** (settlement, `protocol_version: 11`)
and **11**'s own subject, the swarm. `PROTOCOL_VERSION` goes **9 to 11**. The
roadmap count is unchanged at 78/1 — none of these is a roadmap row — and two
rows from yesterday's pick-up table are gone: *11's own subject* was run, and
*the raw-payload extern* turned out to be nine lines of Rust whose decision had
already been taken six times.

**THE FINDING THAT OUTLIVES ALL SIX: a check that cannot go red reads exactly
like a check that passes.** Yesterday's finding was about the *blocked on*
column; today's is about the green tick, and it was found five separate times in
two days — three of them in harnesses written *after* the lesson was catalogued.

| where | what was green and should not have been | what makes it sensitive now |
|---|---|---|
| `ordering-policy` | **all three injections passed against the first version.** Every section asserted that a causal rule produced the right order, using records already in that order **by hash** — so deleting the rule under test changed nothing and the tie-break silently produced the same answer | every section now picks records whose hash order **contradicts** the required order. **BO** 1 red, **BP** 3, **BQ** 4. **And the setup's own stated odds were wrong every time they were stated** — *"under 1%"* was 1 in 256, *"1 in 10^19"* was 1 in 12,870, `2^-496`/`2^-256` were 2^-118/2^-26 — all one error: reading a PAIR COUNT as an exponent when the pairs share a pool of records. Each section now declares a computed miss probability and the harness refuses one below 2^-30. **BR** (both batches back to 8x8) 3 reds |
| `settlement` §8 | the file went green with `TargetToAssessment`'s author binding deleted: the status's target rules were probed thoroughly and **a link was never forged** — §5.19's finding reproduced by somebody who had read it the day before | both new link types are in `AttachmentLinkKind` and probed through `attempt_false_attachment_link` like the other eighteen. **BW** 1 red |
| `metabolism` | the tick wrote to the DHT while `MetabolismTerms` still declared it did not, and **the declaration check stayed green** — the declaration was still false, so comparing it to itself proved nothing | chain growth plus a pair check requiring declaration and behaviour to agree. **BM** 3 reds, `own_claims` 2, 3 |
| `discourse-readings` | `discourse-readings` and `trust-lenses` both passed **before and after** the aggregate stopped counting its own readings, so the repair could have been reverted in silence | five checks. **BJ** gives 3 reds and prints `total_claims=4 reading_claims=0` against a domain holding one real claim |
| `scale-dht` | *"the entry reached every node"* passes at 3 members, at 12 and at 1,000 without ever testing routing | arcs are **reported, not asserted**, and the run and the summary both say §3 did not test scale |

**The general form, which applies past this repository: a check is only
sensitive when the policy under test and the policy it must NOT be give
different answers on the data.** A declaration nothing compares to reality is a
label; an ordering test over records already ordered is a tautology; a
reachability test on a full-arc DHT is a statement about storage. All three read
as passes.

**THE TWO FORKS WERE TAKEN BECAUSE NOBODY HAS INSTALLED THE hApp, and that
window closes.** A field on an entry type is an integrity change, so a DNA hash
change, so a different network — peers on the old hash cannot see the new one at
all. **Bumps are free only while there is no installed base**, and §11's own
migration rule says entry hashes must not be carried across a fork, which means
**a past cone cannot survive one**: cone history resets at every future bump.
That is the consistency ratchet instantiated, and it argues for batching future
integrity changes hard rather than against these two. `past_cone` is additive
via `serde(default)` — an omitted field records an empty cone, which honestly
says *nothing was recorded* rather than *nothing was seen* — so about twenty call
sites across the harnesses, SDK and UI were unchanged by version 10.

**SETTLEMENT CAME OUT STRONGER THAN THE BRIEF ASKED FOR, and that is the second
finding.** The brief wanted settlement to be a pure function so that *"anyone can
recompute it and check the aggregator's result"* — a courtesy, telling a careful
reader how to catch a liar. **But a pure function over data every peer can fetch
is a function VALIDATION can run**, so `validate_settlement_status` runs it: a
forged `Settled` is refused by every peer independently, before the entry exists.
Injection **BU** removes that rule and the forged status **commits** — a disputed
claim declared settled, permanently, with the disproving inputs attached to it.
**What remains possible is not a defect**: two aggregators may choose different
input sets and reach different states, both valid, both reproducible, and the
difference is visible because `inputs` is published. **Lying about arithmetic is
refused; disagreeing about scope is not**, and the protocol has no business
adjudicating the second. Status is an **entry, not a field**, because Invariant 6
forced it — `get_settlement_statuses_for` returns every status rather than
hiding a dissent behind a "current" one, which would be the deletion Invariant 6
forbids performed by a reader instead of a writer.

**THE PAST CONE'S TRANSITIVE CLOSURE IS SOLELY LOAD-BEARING.** Injection **BR**
removes it and the attack **commits**: an author records having read a rebuttal
while denying the objection it answered. Nothing else catches that. What
validation cannot check is that the author actually saw these, and **no rule
can** — the field is author-supplied and validation has no view of anybody's
screen, the same shape as item 14's `reveal_deadline`. So over-claiming is
possible and harmless, and **under-claiming is the direction an attacker wants**:
pretending you never saw the rebuttal. §4 of the harness asserts that limit
explicitly so §3 is not over-read.

**THE SWARM RAN, AND THE FORK IS WHY IT PRODUCED ANYTHING.** Five agents, three
dispositions, one a deliberate minority differing by a single number
(`minConfidenceToFlag`) rather than by a personality, on a **DHT minted for the
run** — enforced, not conventional, because Invariant 6 means nothing a swarm
writes can ever be deleted and item 11's own finding is that exploration cannot
be told from degradation at the time of writing. The same-DNA-hash precondition
**fired on its first use**: agents installed without the seed had silently formed
their own networks, so the population would have been several one-agent swarms
that could not see each other. **Three critiques of the same target, written in
the same round, recorded `saw 0 of 2`, `saw 1 of 2` and `saw 2 of 2`** — genuinely
different views of what had been said, retained at write time and unrecoverable
afterwards. A concurrent population is the only thing that generates that, and
version 10 is the only reason it could be recorded. **Dispositions are mechanical
rather than generated**, and the reason is Invariant 6 rather than caution about
language models: the first permanent writes an autonomous population ever makes
should have a basis anybody can audit line by line.

**WHAT THE SWARM IS NOT, stated because the word is tempting: the graph is
ACTIVE, not autopoietic.** The DNA still does nothing on its own clock — item 22
decided that deliberately — and a swarm of external processes calling externs is
not a system that maintains its own organisation. No ranking is computed either,
because Invariant 1 bars a comparative reputation, so the report gives counts of
action, which measure which threshold was lower rather than which agent was
right. **And the first report hid its own finding**: three dispositions each
showed 6, which reads as *no difference*, when one loose agent wrote 6 and two
strict agents wrote 3 each. The aggregate divided the signal by the headcount,
so the report is per-agent now.

**TWO MORE ESTIMATES WERE WRONG IN YESTERDAY'S DIRECTION, which makes the
blocker finding six for six.** *The raw-payload extern* was called "a protocol
surface decision" here and is nine lines of Rust: six `attempt_*` probers already
exist for exactly that reason, and the first one's own comment carries the
argument — a coordinator is hot-swappable per §11.1, so a prober grants an
attacker nothing and grants a test the ability to observe a refusal. `needs_extern`
is now **0** and `needs_prober` was already 0, so every validation rule reachable
from JavaScript has a case or a stated gap. And *tens of nodes* read as hardware
and was effort: six conductors measured at **~97.8 MB mean RSS, load 1.17 across
12 cores**, so twenty is ~2 GB and 1.5 cores. **Both were written from the
conclusion rather than from the obstacle.**

**AND THE PROBERS ANSWERED A QUESTION THAT WAS UNANSWERABLE WHILE THE RULES WERE
UNREACHABLE: which author rules carry weight alone.** **BK** removed three at
once — `PreRegistration`'s forged-author payload **committed**, while
`WorldlineTrace` and `Revelation` each fell through to an adjacent rule. **BN**
removed the last three: `BridgeRecord`'s author binding, its loss-field
consistency rule and `ExternalCritique`'s importer binding, **all three red with
"the call COMMITTED"**, so all three are solely load-bearing.

**ONE COST ARRIVED EXACTLY AS FINDING 17 PREDICTED, and it is recorded rather
than worked around.** The corpus's cone fixtures are now **shared** between the
`critique` and `assessment` specs: six critiques in one run exceeded §6's
20-per-rolling-hour `SynapticLink` ceiling — every `create_critique` mints one —
and every case below it SKIPped. **A corpus that silently stops testing things is
worse than a slow one.** The ceiling is per *agent*, counted over a rolling hour,
so **a second corpus run inside the same hour on the same conductor still fails
its `Critique` chain**; the baseline check names the saturation and points at
`scripts/sandbox.sh clean && start` for a fresh agent rather than letting it read
as a zome defect. Trimming a fixture would make the under-claiming attack
unreachable, so it stays.

**WHERE TO PICK UP. Nothing in the queue is blocked on effort, and nothing is
waiting on a decision** — item 22 was the last of those and it is taken.

| open | what it needs |
|---|---|
| ~~**two consumer networks**~~ | **CLOSED 2026-10-22 — it was the only hardware-blocked row left, and it took two houses rather than an argument.** Four crossings between two households on different ISPs, every one under 7s, with two-sided brackets on two of them and a validity chain checked link by link: differing public-IP fingerprints, identical DNA hash, differing agent keys, the bundle verified by `sha256` on the far machine, both clocks NTP-synced. The reading host's own log shows ops integrating in the same second as the remote write, so **transit was sub-second and the measured seconds are local integration** — inflated by four parallel readers on one conductor, which is recorded as a methodological fault rather than a result (READINESS §3) |
| ~~**scale beyond twelve**~~ | ~~more members~~ — **CLOSED 2026-10-23 by measurement at 48 members: 48 of 48 arcs still FULL, and the reason is that `kitsune2_gossip`'s narrowing path is behind a `sharding` cargo feature that is OFF, so there is no N at which an arc narrows in this build. A feature-flag question, not a scale question. See READINESS item "scale beyond four nodes"** |
| **the sybil position** | a person standing behind it before inviting a crowd. Explicitly not technical |
| **an outside audit** | a person, and money |
| **the live X API** | credentials. Nothing here posts a tweet; the bridge service's `start()` is still unexercised |
| **item 22's reopen condition** | **both halves**: a surface for readings exists *and* somebody wants them faster than a person will click. Then option (b), opt-in per agent with write-on-change, never a heartbeat |
| **five unsurfaced reads** | an interaction design, not wiring — for four of the five. ~~`critiques_unseen_by` (the honest screen must render `cone_recorded` as prominently as `unseen`, or silence reads as ignorance)~~ — **BUILT 2026-11-02, and the rule survived contact: the screen states the figures with their denominator, renders the coordinator's own note verbatim rather than paraphrasing it, and offers the unseen SET only where a cone was actually recorded, because for a critique whose client never sent `past_cone` that set is every sibling and listing it would manufacture a gap out of a missing feature. `positions-ui.mjs` §5, 19 checks, watched failing five ways** (open-work 6.1). The rest stand: `publish_discourse_reading`, and the settlement and assessment screens: each deliberately unsurfaced with its reason recorded. ~~**The fifth, added 2026-10-26, is not deliberate**~~ — **BUILT THE SAME NIGHT.** Nothing anywhere compared a membrane's `required_promises` against any member's `Constitution`, though `get_membrane_members` and `get_agent_constitution` both exist; `EpistemicAgent.promiseCompliance()` is that comparison, and `scripts/live-verify/promise-compliance.mjs`, 19 checks, proves it against a real conductor with four agents — including one who promised nothing and joined anyway, which §5 asserts on purpose because **joining is unrestricted by design** (open-work 6.6) |
| **settlement's cool-down** | not a build. §5.22 again: the brief wanted causal steps rather than wall-clock and the instinct is right, but causal distance needs a graph walk validation cannot afford, and every policy parameter must be an exact integer comparison or peers disagree |




| Open item | Blocked on |
|---|---|
| ~~Post the upstream draft, or decide not to~~ | **Closed 2026-10-12: posted as [holochain/kitsune2#673](https://github.com/holochain/kitsune2/issues/673).** It was the only item here that needed a person. What it asks: whether `kitsune2_gossip` advancing the new-ops bookmark before `request_ops` is known to have succeeded is intended, given `core_fetch` drops an unresponsive peer's request with no log line and no retry timer. Verified against `main` before posting — `respond.rs:181`/`188`, `respond/accept.rs:38`/`52`, `core_fetch.rs:346` are unchanged there, so the question is about current code rather than the 0.5.0 it was drafted from. The first question to expect is still "have you observed this stranding an op?", and the answer is still **no**: four timestamp arguments were examined and all four withdrawn, which is why it is filed as a question about intended behaviour. **Nothing depends on the answer** — a maintainer saying which path recovers the op would close an investigation, not unblock work. |
| ~~Decide whether a client should absorb `DepMissingFromDht`~~ | **Closed 2026-10-12: the SDK absorbs it.** §5.3's referential-integrity check on `Claim.evidence_hashes` is enforced by the host's deterministic dependency fetch, which refuses the commit with `DepMissingFromDht` ("may be retried") when a cited hash is not local yet. On one node that is a dangling reference correctly refused; on a real network the cited entry is usually **present on a peer and not yet arrived**, so a *legitimate* claim citing freshly published evidence was refused for as long as propagation took — 415s to 943s per §3, telling the author only to retry, against a raw hash. **`agent-sdk` now waits.** `dependencyWaitMs` defaults to 1,200,000ms — above the slowest recorded crossing, deliberately, since a shorter window abandons writes that were going to succeed — with backoff, an `onPendingDependency` callback so a UI can say *waiting for cited evidence to propagate*, and a typed `PendingDependencyError` stating the payload is still valid rather than rejected. **Two things are deliberately NOT retried.** Raw `call()` stays a thin passthrough, so a harness asserting the refusal still observes it (`dependencyWaitMs: 0` forces that too) — and **any write carrying its own deadline is excluded**, because `validate_revelation` refuses a `Revelation` whose ACTION timestamp is past the `PreRegistration`'s `reveal_deadline`: retrying one across a propagation window would walk it past its own deadline and turn a transient stall into a permanent, correct rejection, silently spending a sealed commitment the author can never make again. Watched failing: with the routing reverted, the same probe abandons in 0.1s with no progress report and a raw `internal_error` instead of waiting 6.1s and raising the typed error. **The registry carries it as of 2026-10-12.** `agent-sdk@0.1.3` and `mcp-server@0.1.3` were published with `scripts/publish-packages.sh --publish`, and the live check passed against the real tarballs first — the installed SDK wrote a claim a real conductor accepted, an independent read found it, and the installed MCP server returned that same claim through a tool call, which is the check that would have caught `0.1.1`. **The publish took two runs, and the reason is worth recording.** After `agent-sdk` published, the script's resolvability wait — 10 attempts at 6s, `publish-packages.sh:228` — expired before npm finished processing it, so the script refused to publish `mcp-server` rather than let its first install resolve the version being replaced. That is the `0.1.1` shape being prevented, not a fault: the second run skipped the already-published `agent-sdk`, found it resolvable on the first attempt, and published `mcp-server`. A browser-based second factor makes that window easy to outrun, so **expect two runs rather than treating the first as a failure**. **One step still cannot be prepared in advance.** `publish-packages.sh:171` refuses to publish unless `mcp-server`'s dependency range NAMES the `agent-sdk` version being published, but `^0.1.3` cannot resolve until `0.1.3` is on the registry — so committing it first breaks `npm ci` in `conductor.yml`'s mcp-server step with `ETARGET`, measured here as a 1m1s red. The flip therefore belongs to the publish run: flip it, publish, regenerate `mcp-server/package-lock.json`, and push both together so CI only ever evaluates the state where the range resolves. The `0.1.2` cycle hit the same thing — its lock is dated the day after its publish. |

### Before mass adoption

**The roadmap above is 78 of 79 and CI is green on every layer. That is not the
same claim as professional-grade for mass adoption, and the gap is written here
so it is not mistaken for finished work.** Each of these is documented elsewhere
in this file; what was missing was a list of them in one place.

| What | Where it stands | What it needs |
|---|---|---|
| **Cross-internet propagation on consumer networks** | **Three runs on two consumer connections, 2026-10-22**: home broadband to mobile CGNAT crossed in **under 111s** (discovery included), the reverse in **under 2s** between already-discovered peers, and a different-seed control saw **nothing in 600s across 82 polls after the write**. **A trial series the same afternoon added five crossings, every one single-digit seconds** — warm peers under 2s/3s/4s, and two *cold* samples bracketed at 2-7s and 1-6s, so discovery added nothing measurable beyond a few seconds on this path. **Then the two-home-router case closed the row that evening**: four crossings between two households on different ISPs, all under 7s, two with lower bounds as well as upper ones, and the reading conductor integrating ops in the same second as the remote write — so transit sub-second, with the measured seconds being local integration under contention this measurement created itself. First mobile/CGNAT measurement here. **And the returning-node case is measured as of the same day (§3b): a brand-new node gets the whole history on its first poll, while a peer returning from an absence takes minutes and scales with it — 304-309s after 154s away, 687-692s after 884s, both unaided and bracketed on both sides. Recovery is always complete, never partial. A third round also killed a plausible mechanism: the `Unsolicited Accept` signature that coincided exactly with one recovery failed to appear at the next.** Clock comparison across two hosts underlies the 2s figure — see READINESS §3. Previously: **one** crossing, **inside 5.0s** — not AT 5.0s, corrected 2026-10-21 — between two **datacentre VMs** (§9 and INSTALL.md both say the two-consumer-routers case is the harder one and is unmeasured). `cross-internet.mjs` polls at t≈0 and then every 5s, so the figure means absent at the first check and present at the second: **an upper bound, with the true latency unresolved.** It understates the result rather than flattering it. Same sampler artefact as the 421.1s in READINESS §3, from the opposite direction. **§9's own detail entry had this right — it says "each inside one poll" — and this summary row lost it**, which is the "blocked on" column's failure applied to a figure | **Nothing further — done 2026-10-22**, crossings and the returning-node case both. What is unexplained rather than unmeasured: why round 1 was slower than round 3 despite a shorter outage, and what mechanism sets the recovery delay (READINESS §3b) |
| **Scale beyond four nodes** | Every harness is three conductors; `peering-rate` adds a fourth. **A sixth-member DHT was brought up and verified on 2026-10-21** — see the next cell. Nothing above six | **THE BLOCKER READ LIKE HARDWARE AND IS NOT; it is effort, and the first increment is done.** *"A run at tens of nodes"* reads as needing a cluster. **Measured on the development machine instead: a conductor is ~95-98 MB RSS and ~8% of one core** at rest with a small DHT (six of them: 0.57 GB total, mean 97.8 MB, load 1.17 across 12 cores). So **twenty nodes is about 2 GB and 1.5 cores** — a laptop, not a budget. **`scripts/network.sh` now takes opt-in scale nodes** (`EPI_SCALE_NODES=20 … start-scale`, ports from 9200, shared seed). They are appended to `OPTIONAL_NODES` and **never to `start`**, because a fourth member of the shared DHT changes what the partition harnesses measure — the reason nodeD is opt-in — and a twentieth would change it twenty times over. **Verified at six members, not merely started:** scale nodes report the **same DNA hash** as nodeA with **distinct agent keys**, and a claim written on nodeA reached two of them on the first 5s poll (`5.0s` and `5.1s`, poll 2 of a 5.0s sampler). **WHAT A LOCAL RUN DOES AND DOES NOT MEASURE, because the two scale rows are different questions.** Arc sizing, gossip load and DHT behaviour are properties of the DHT's own logic and ARE exercised by many conductors on one host — which is what this row names. What localhost cannot produce is NAT, real latency or packet loss; that is the *cross-internet propagation* row above and is not this one. **THE HARNESS EXISTS AND TWELVE MEMBERS WERE RUN (2026-10-21): `scripts/live-verify/scale-dht.mjs`, 9 checks** — an experiment, not a gate and not in CI, since twelve conductors on two CI vCPUs would measure the runner. nodeA + nodeB + ten scale nodes, with nodeC outside as the isolation control. **AND THE ROW IS NOT CLOSED BY IT, which is the finding.** All **12 members claim a FULL arc, `[0, 4294967295]`** — every one an authority for the whole DHT. So the entry written on nodeA was resolvable by hash from all 11 peers (5.1s to 10.3s), and **that result is STORAGE, not ROUTING**: at full arcs everybody has a complete copy, so resolvability is guaranteed by construction and would pass at a thousand members without testing anything. **The harness is built around refusing to let that read as a scale result** — §2 reports arc narrowing rather than asserting it (whether this substrate ought to shrink an arc by twelve is not a claim this repository is entitled to make), and says in the run and in the summary that §3 did not test scale. **So what twelve members established is where the question actually starts: this substrate does not narrow an arc at twelve, and the next experiment is MORE MEMBERS rather than a different assertion.** The figure worth recording is the N at which an arc first narrows, and nothing above twelve has been run. Memory is a floor too — measured at rest with a small DHT, not a steady state under gossip load. **AND THE ROW IS NOW CLOSED, 2026-10-23, BY A RUN AT 48 MEMBERS — and the answer is that the question was never a scale question.** nodeA + nodeB + 46 scale nodes on one DNA hash with nodeC outside as the control: **48 of 48 arcs still FULL**, none narrowed, none Empty, read from each conductor's OWN agent info rather than aggregated peer stores, and **stable across a full gossip period**. Every one of the 47 peers resolved an entry written on nodeA, spread **0.2s to 89.7s**. Cost on this machine: **5,983 MB total RSS across 49 conductors — 122 MB mean**, against the ~95-98 MB estimated above; load **3.1-5.6 of 12 cores**; **2.2 GB** of conductor state. **THE REASON IS A CARGO FEATURE, NOT A MEMBER COUNT.** `kitsune2_gossip`'s `update_storage_arcs` (`storage_arc.rs`) only ever **grows** an arc, and its single action outside `#[cfg(feature = "sharding")]` is `set_cur_storage_arc(DhtArc::FULL)`. Sharding is **off**: holochain 0.7.0 declares `unstable-sharding = []` — an **empty** feature that does not forward to `kitsune2_gossip/sharding` at all — and the installed binary contains the non-sharding branch's own log string *"Updating storage arc to full"*, which is how that was confirmed rather than assumed (the two `set_tgt_storage_arc_hint` sites in `initiate.rs` are inside `mod tests`). **So no compiled path can narrow an arc at ANY N**, `scale-dht.mjs`'s previous advice — *"the next experiment is MORE MEMBERS"* — was wrong and is replaced in the file itself, and §3 cannot be made a ROUTING result by adding conductors; that needs a build with sharding enabled. **Two incidental findings.** The first 48-member read showed 42 of 43 arcs readable and **failed** the harness's completeness check for a propagation-timing reason unrelated to arc sizing, green on a re-read — that check now polls, because one that reds on propagation teaches a reader to ignore it. And `/tmp` here is **tmpfs**, so conductor state must be pointed at disk via `EPI_NET_ROOT` or 48 databases are charged against RAM alongside the 6 GB of process RSS |
| ~~**Propagation latency a user would accept**~~ | Crossings measured at 415s, 424.9s, 929.1s, 943.0s, and non-crossings inside 330s. Frozen as this substrate's known behaviour | **DECIDED 2026-10-19, and it is the second of the two options rather than the first.** This row asked for a decision rather than a fix: state a bound a user can rely on, or surface "not yet propagated". **Surfacing it is the honest one**, because stating a bound would mean promising something this substrate does not offer — the measurements above span 415s to 943s and were frozen as behaviour, not as a guarantee. So the protocol reports CLOSURE instead: `which_entries_resolve_locally` answers, per hash a pending write cites, whether this observer can see it yet, and `agent-sdk` reports that through `closureOf()` before a write and `onPendingDependency`'s `closure` while one is stalled. A client can now say "3 of 4 citations have arrived" rather than counting down a twenty-minute timer — which is SPEC §5.3's point that in an observer-centric model the question is what this observer must have seen, not how long it has waited. **What this row does NOT now claim:** closure is not a bound, not a prediction, and not a promise the next commit will succeed. Minutes-long silence remains a product characteristic; what is no longer true is that a user has to watch it blind |
| **A security review** | **Run on 2026-10-11 over the zomes and the validation path, and it found five defects of one shape** — see *What the security review found* below. **The four link-level ones are fixed** (`protocol_version: 5`; SPEC §5.19 carries the rules and the account). The fifth is the update-op gap SPEC §5.1 already recorded, and is a decision rather than a bug. **[`SECURITY.md`](SECURITY.md) now exists** — where to report, what is already a known and deliberate position (sybils, hot-swappable coordinators, structurally impossible erasure), what has been reviewed and what has not, and the fact that 72 of the harness's 73 checks have never been shown capable of failing. Still **no outside audit**, and this file still states plainly that **nothing resists sybil creation** | Two things, and neither is about the nine rules any more. **Those are measured**: `scripts/live-verify/attachment-links.mjs` green on its first execution anywhere (35 checks, run [`38110651478`](../../actions/runs/38110651478)) **and watched failing on its own rule** (run [`38111598258`](../../actions/runs/38111598258) — one rule reverted, 2 reds of 34, prediction recorded beforehand). What remains is **one decision, and it is not a technical one**: the conscious choice to stand behind the sybil position before inviting a crowd. The update-op gap — the fifth defect — **is closed**, and closed by refusal rather than by rule: `dna/integrity/src/lib.rs:1018` returns `Invalid("Entry updates are not permitted; see SPEC.md §5.1")`, at `PROTOCOL_VERSION = 9`. [`SECURITY.md`](SECURITY.md) exists. Still **no outside audit** **AND A SIXTH DEFECT WAS CONFIRMED ON 2026-10-18, after this review and of a different shape from the five.** It was found by reading rather than by the review's own sweep, and then measured: `reveal_deadline` is enforced against a timestamp the author supplies, so a commitment whose window has closed can still be revealed by moving the authoring conductor's clock back inside it — permanently, since the resulting `Revelation` is a durable entry Invariant 6 forbids deleting. `scripts/live-verify/clock-skew-reveal.mjs`, reproduced twice, with the honest refusal as the in-run control. **This one cannot be fixed by a validation rule at all** — `hdi` has no `sys_time` because validation must be deterministic — so every repair names a clock instead (countersigning, or an attested external one). SPEC §5.22 and READINESS item 14. **The lesson for this row is about the review's coverage, not only the defect**: the five it found were all link-level and of one shape, and the sixth was a different shape in a path the review did not reach, which is the argument for an outside audit rather than against it. |

#### What the security review found

**Five defects, one shape, and the shape is the part worth carrying forward.**
Entry validation in this protocol is thorough — all thirteen entry types bind
their declared author to the authoring action, and `check-spec-drift.mjs` gates
that rule so a fourteenth cannot ship forgeable. What nothing checked was the
**link** carrying an entry onto a node: four link types and one op kind
accepted writes that bound nothing to the entry they carried. So an agent could
author a perfectly valid entry about their own claim and then file it against
anybody's. **The displayed attribution came from the entry; the choice of what
it was displayed on came from the link.**

| Where | What it allowed | State |
|---|---|---|
| `ClaimToRetraction` | Author a `Retraction` of **your own** claim — valid, every check passes — then link it from somebody else's. `get_retractions_for_claim` reads by base, so every reader of the victim's claim got it, and the UI renders **"Retracted by its author"** on the strength of a validator that only ever bound the entry | **Fixed** |
| `TargetToAntibody` | Relink one legitimately-signed `AntibodyPattern` onto any number of other claims, each rendering `flagged by <author>` for an author who never flagged it. No forged signature anywhere — the signature is real, and the lie is which node it was filed against | **Fixed** |
| `TargetToCritique` | Hang any critique off any node, and — less visibly — move `get_discourse_health`, which **counts these links per claim**. A budget on the generative act does not bound an attachment nobody validated | **Fixed** |
| `AgentToClaim` | Write into any agent's by-author index. The argument against it was already written four lines away in `create_claim`, about the by-*domain* index, and only one of the two links was enforced | **Fixed** |
| Update ops | `FlatOp::Update(_)` returned `Valid`, and an update's **new entry** fell through `validate_create_entry`'s catch-all as `OpEntry::UpdateEntry` — so the entry body was unvalidated too, and hash-addressable by `get_claim`/`get_evidence` without reading any update chain | **Decided and closed at `protocol_version: 9`** — app-entry updates are refused; agent key and capability updates are not. See *The update decision* below |

**The threat model is this repository's own, not an imported one.** SPEC §11.1
records that a coordinator-zome edit leaves the DNA hash unchanged and is
hot-swappable via `update_coordinators`, so a peer running a modified
coordinator stays on this network and can author any op validation accepts.
None of the five needs a sybil, a network position or a second agent — only the
attacker's own key. The integrity zome is the only part the hash covers and
therefore the only place a guarantee can live, which is the sentence SPEC §5.1
already had and §5.19 now applies to links.

**Why it went unseen, which generalises past these five.** The three link types
that *were* bound — `DomainToClaim`, `TaxonomyToSpecies`, `MembraneRegistry` —
are exactly the three with adversarial prober externs. The link types nobody
probed are the link types nobody validated, and coverage looked complete
because every link type anybody had **tried** to forge was refused. **A prober
proves the rule it probes and silently flatters the rules it does not.**

**Eighteen link types were bound by this fork, not four** — and the count has
moved twice since: **twenty-three are bound today, and all twenty-seven link
types anything writes are validated** (measured 2026-10-25, gated by
`check-spec-drift.mjs`; SPEC §5.19 carries the breakdown). The four that remain
unconditional are types nothing creates, and a link type nothing creates cannot
be forged. The review found
five defects;
four more were named in the same pass as the same shape and bound in the same
fork; a tenth — `SpeciesToParent` — followed at `protocol_version: 6`; and
**the three pre-registration links at `7`, where the sharpest finding of the
whole review turned up.** Both were taken off the "next pass" list §5.17 had
put them on, which is what that list is for.

**The foresight denominator was forgeable, and it emptied a feature rather
than misattributing a record.** §9 records that commit-reveal was withheld for
a long time because the naive version is worse than nothing: *commit ten,
reveal the two that came true, stay silent on the eight that did not, and the
track record is a fabrication wearing a cryptographic proof.* The answer was to
make the denominator structural — an unrevealed commitment expires **visibly**,
its deadline and question public from the moment it is made. `validate_-
revelation` is airtight about that: the revealer must be the committer, the
content must hash to the sealed commitment, a late reveal is refused.

**All of which is about one `Revelation` and the commitment it names.** What
decides whether a commitment counts as *revealed* is the
`PreRegistrationToRevelation` link, and `get_foresight_record` treated any
`Revelation` reachable from a commitment as that commitment's reveal. So:
commit twice, reveal the first honestly, let the second lapse, then hang the
first reveal off the second commitment. Both entries valid, signature real,
commitment hash checks out — and an expired commitment reports as revealed,
carrying the other prediction's text. **No victim needed**: it launders the
author's own record, which is the exact fabrication the primitive was withheld
to avoid. The reveal path was closed and the accounting path was open.

**The reader is fixed as well as the rule**, and the distinction is the one
this file keeps making: `get_foresight_record` now requires a `Revelation` to
name the commitment it is read under. That is a courtesy — the link rule is the
layer a custom client cannot skip — but a reader counting any reachable
`Revelation` as this commitment's reveal is wrong on its own terms, and it was
the half of the defect that turned a forged link into a laundered record.

**`SpeciesToParent`, the tenth, is the quieter case and the one with the
clearest timing argument.** It is the taxonomy's parent edge, written by
`create_critique_species` from parent to child (the name reads backwards, which
SPEC §4 flags), and **read by nothing today** — which is why it was bound
before it acquires a reader rather than after. A taxonomy whose parent edges
anybody can write is one whose first reader inherits a structure nobody
authored, with no way to tell it happened.

**And the original nine were nine rather than five** on the reasoning that a
fork already happening is the cheapest moment to take them — a second fork for
four rules nobody had yet exploited would have cost exactly what the first cost
and bought less. The four are
`CritiqueToSpecies` (what `get_critique_species_adoption_count` counts — a
count anybody could increment was the self-declared `adoption_count` field it
replaced, with extra steps) and the three remaining per-agent indexes,
`AgentToConstitution`, `AgentToWorldlineTrace` and `AgentToMew`. The first of
those is the one a client renders beside another agent's name, so an unbound
index let a third party display a promise its supposed promiser never made.
**And the last five — the bridge and promotion links — came with two findings
of their own.**

**The argument this had been waiting on was not true.** §5.17 recorded that the
bridge five needed "an argument about what a `BridgeRecord`'s base may be,
which is a question about the Twitter surface rather than about link
validation". It is not: `record_twitter_mirror` already bases the link on
`BridgeRecord.mew_hash`, so the base rule was sitting in the entry the whole
time. **A deferral with a plausible reason attached is the hardest kind to
re-examine**, and this one survived two passes over that section before anybody
checked whether the reason was true.

**What was actually missing was a field, not an argument.** `BridgeRecord` and
`ExternalCritique` carried no `AgentPubKey` at all — for seven protocol
versions — so §5.2's author binding was inexpressible for them and nothing
could be said about who may file their links. Binding the base and leaving the
filer unconstrained would have been a rule that prevents misattribution while
letting anyone write the index entry, and calling that "bound" would have
overclaimed. **So the entry types gained the fields** at `protocol_version: 8`:
`BridgeRecord.author`, and `ExternalCritique.importer` — deliberately *not*
`author`, because that entry has two different people in it and `author_handle`
is the other one, a Twitter string this DHT cannot verify. Both are filled from
`agent_info()` by their coordinator function rather than accepted from the
caller, which left the bridge service's existing wire payload working
unchanged. `check-spec-drift.mjs`'s author-binding gate was extended to
recognise `importer`, so the clearer name cost nothing — it now reads **15 of
15 entry types**.

**And the two bridge links needed a type discrimination nothing else did.**
Both base on `BridgeRecord.mew_hash` — a field whose name is narrower than its
contents, holding either a Mew's or a Claim's hash — so the base rule is
identical and only the *kind* of subject differs. Validation re-derives that
from the DHT rather than trusting the link type, the same shape as §5.4's
`Critique.target_type` cross-check. Without it, a mirror of a Mew filed as a
claim's would make `get_unbridged_claims` report a claim as bridged on the
strength of a record about something else. The harness probes exactly that:
right base, wrong kind.

SPEC §5.19 carries all eighteen rules; §5.17 is down to the four types nothing
writes, and now states as a rule rather than an aspiration that each acquires
its rule with its first writer.

**What is fixed and what is merely written.** The thirteen branches are in the
integrity zome, both zomes release-build for `wasm32-unknown-unknown` with
`--locked`, and all 77 unit tests pass. **No live conductor has watched a
single one of them refuse anything** — the machine this was written on has no
`holochain` or `hc` binary — so by this project's own rule the fix is a claim
and not yet evidence.

**THAT REASON WAS FALSE, AND IT WAS FALSE EVERY TIME IT WAS GIVEN TODAY.** The
binaries were installed the whole time, at `~/.cargo/bin/hc` and
`~/.cargo/bin/holochain` — `holochain_cli 0.7.0`, `holochain 0.7.0`,
`kitsune2_bootstrap_srv 0.5.1`, exactly the versions CI installs. They were
simply not on the working shell's `PATH`, so `which holochain hc` printed
nothing and that was taken for absence rather than checked against the obvious
location. Every rule written today could have been verified locally in about a
minute instead of in a nine-minute CI cycle, and the three harness defects CI
caught — two stale counts and an inferred payload shape — would have been
caught before they were ever pushed.

**Recorded here rather than quietly deleted, because it is the same defect this
section exists to document, committed about the tooling instead of about the
code:** a conclusion drawn from a failed check rather than from a verification,
then repeated in four places until it read as established. The fix is one line
— `export PATH="$HOME/.cargo/bin:$PATH"` — and `scripts/ci/install-holochain.sh`
installs to exactly that directory, which is how it got there.

**And then it ran, green, on its first execution anywhere — so the paragraph
above is the status of the fix for about four hours and is kept as the record
of what it cost to find out.** `attempt_false_attachment_link` is the
negative-path prober, one surface for all nine rules rather than nine copies of
one `create_link` differing by a match arm, naming its link type in the
payload. `scripts/live-verify/attachment-links.mjs` drives it: twelve forgeries
each required to be refused **by validation rather than a coordinator guard**,
eight honest reads to prove the rules did not simply refuse everything, and
three reads afterwards to prove nothing was poisoned on the way through.

**Run [`38110651478`](../../actions/runs/38110651478), 2026-10-11, `conductor`
in 8m57s: all 35 checks passed in 22 seconds of harness time** — 35 as the file
then stood; it is 69 now, across four forks' worth of rules — the foresight
denominator read and the Claim/Mew discrimination among them. Every one of
the twelve refusals carried its paired *"refused by DHT validation, not a
coordinator guard"* assertion, which is the distinction the whole exercise
turns on — SPEC §11.1 records that a modified coordinator stays on this
network, so a refusal that cannot be shown to come from validation has shown
nothing. It was shipped into CI never having run, on the precedent of
`transitive-gossip`, which shipped into a workflow, failed its own first run
and was taken back out; that is a better outcome than a harness nobody ever
points at a conductor, and this time the first run passed.

**Then it was watched failing, which is what makes the green run mean
anything.** A harness asserting refusals passes trivially if its calls fail for
an unrelated reason, and a green positive half narrows that without closing it
— so until one rule was reverted and its own probe observed going red, 35
greens were consistent with a harness incapable of going red. That is the
defect this repository keeps finding in itself: `pre-registration`'s probe
scoring a pass against a function that was never there, a label claiming more
than its assertions, a hit-rate injection recorded as red that never had been.

**Run [`38111598258`](../../actions/runs/38111598258), commit `3f90244`** —
`conductor` only runs on PRs, `main` and dispatch, so the injection went on its
own throwaway ref and `#238`'s history stayed green, the same throwaway-ref
pattern this section already used to measure the `network` flake. The
`retraction.target_claim != declared_claim` comparison was deleted and nothing
else touched. **2 checks failed of 34:**

```
FAIL: a retraction cannot be filed against a claim it does not name
      — it SUCCEEDED, which means the link is forgeable
FAIL: claim B still carries no retraction
```

**That commit is now preserved on origin at `refs/evidence/retraction-link-rule`,
and until 2026-11-21 it was not.** `git fetch origin refs/evidence/retraction-link-rule`
is the only way in — GitHub refuses a fetch by bare SHA, so the hash this
section quotes resolved for nobody. A throwaway ref is throwaway, and for six
weeks the diff behind three citations existed on one laptop while the CI run
survived: **the result was safe and the evidence for it was not.** The
convention that came out of it is in `scripts/live-verify/README.md` under
*Negative evidence*.

**The prediction was written into the injection commit before the run**, so
getting it wrong would have been visible rather than retrofitted. It held, and
three things follow that the green run could not establish.

**The probe tests its own rule** — one rule reverted, one probe red, and the
other eleven unmoved. **The count drops 35 → 34, and that correction matters
more than it looks:** an earlier note in this section said to expect "exactly
two reds, that probe and its validation-source pair", which is wrong about the
mechanism — `expectRefusal`'s success path emits a *single* FAIL and never
reaches the paired assertion, so a forgeable link produces one red line, not
two. The second red comes from somewhere else entirely. **And that somewhere
else is part 3, which earned its place:** "claim B still carries no retraction"
went red without being aimed at the injection, because the forged link
succeeded and `get_retractions_for_claim` answered with it. The defect was
caught twice — once from the write side, once from the read side — and a
harness with only parts 1 and 2 would have caught it once.

**The control held too.** "A third party cannot file somebody else's retraction
at all" stayed **green** through the injection, because the author binding
below the reverted comparison still refuses agent 2 filing agent 1's
retraction. So the two halves of that rule are independently tested rather than
jointly asserted — the near-miss this repository keeps recording, demonstrated
rather than argued.

#### A second injection, four families at once

**7 reds of 66, exactly the seven predicted before the run** — run
[`38124164735`](../../actions/runs/38124164735), four rules reverted at once and
each chosen from a family the first injection left untested: the shared
per-agent anchor helper, `AgentToClaim`'s tag rule, the Claim/Mew
discrimination on the bridge links, and §5.1's update refusal. The helper
fanned out to **four** probes — constitution, worldline, mew, foresight
commitment — and the other three reverts produced one each.

**Two controls held, which is what makes four-at-once isolation rather than a
smear.** `a claim cannot be indexed under another agent's by-author anchor`
stayed **green** while the shared helper was gutted, because `AgentToClaim`'s
anchor check is inline — so the helper/inline split §5.19 kept deliberately is
now measured rather than asserted. And `a mirror cannot be filed against a
subject the BridgeRecord does not name` stayed **green** while the
discrimination was removed, so base rule and kind check are genuinely separable.

**And a predicted FALSE GREEN was confirmed, which is the most useful thing it
produced.** Part 3's `claim A still reads as its author wrote it` was added
with the update refusal and placed as though it guarded it. It passed **while a
forged update was being accepted**. `update_entry` leaves the original entry
untouched at its own hash, so `get_claim` returns the original either way — the
check cannot detect an accepted update, and its label claimed more than its
assertion. It is relabelled rather than deleted, because what it does establish
(claim A is unchanged after every probe) is worth keeping.

**That false green is also the sharpest confirmation of the update decision's
third reason**: if no client-surface read can see an accepted app-entry update,
then validating updates really would permit a capability no reader can observe.
Predicted in the injection commit before the run, which is the only reason it
counts as a finding rather than a lucky catch.

#### Two more injections: the base-rule gap closed, a harness gap measured

**Run [`38124976517`](../../actions/runs/38124976517) reverted all seventeen
author bindings and produced three reds** — exactly as predicted, and the
prediction was the finding. Only three probes isolate an author binding: the
ones where the base is correct and the filer is a third party. **Fourteen of
the seventeen author bindings are reached by no probe at all.** Every other
probe is refused by a base or anchor rule first, so the author check behind it
never does the work and could be deleted with nothing in the suite noticing.
That is a gap in the **harness**, not in the rules, and the fix is three new
probes rather than another injection.

**Run [`38125081165`](../../actions/runs/38125081165) reverted the thirteen
remaining base comparisons and produced 16 reds of 60.** All thirteen probe
reds landed, and **three of part 3's poisoning checks went red for the first
time** — agent 2's by-author index, the species adoption count, claim B's
imported replies — so those now detect poisoning rather than merely asserting
it. Eight controls held, including all three author probes, the Claim/Mew
discrimination and the shared anchor helper.

**The prediction said seventeen and was wrong by one, in the direction worth
having.** "The outstanding commitment is still outstanding" was predicted red
and stayed **green**. The forged `PreRegistrationToRevelation` link *was*
accepted — and `get_foresight_record` ignored it anyway, because the
coordinator-side comparison added in the same commit as that rule caught what
validation let through. **I failed to account for my own fix when predicting.**
That check needs *both* layers reverted to fail, which measures the reader
check as load-bearing and independent — the defence-in-depth claim this file
makes about coordinator courtesies, demonstrated for once instead of asserted.
Better news than the red would have been.

**Coverage after four injections**: every base comparison of the eighteen link
rules has been watched failing on its own probe, as have the update refusal,
the tag rule, the shared anchor helper, the Claim/Mew discrimination and three
author bindings.

**And the gap those injections measured is now closed.** §2c of the harness
adds **fourteen third-party filing probes**, one per author binding no probe
reached — each with the base deliberately *correct*, so that only the author
check can refuse. Seventeen author checks cover the eighteen rules (the two
bridge types share one) and seventeen probes now reach all seventeen. The
harness is 101 checks.

#### The fifth injection: the same revert again, and the probes work

**[`38127900644`](../../actions/runs/38127900644) reverted the identical
seventeen author bindings with the identical script**, leaving the same five
older rules intact — so the only variable between it and
[`38124976517`](../../actions/runs/38124976517) was the harness. **Three reds
became eighteen of 84, exactly as predicted.**

**That controlled comparison is the result, not the count.** Fourteen probes
that had only ever been green carried a failure mode nothing could rule out
from a green log: a probe whose base its own link rule refuses never reaches
the author check, tests nothing, and is indistinguishable from a working one.
**None of the fourteen was that.** All seventeen author bindings are reached.

**The eighteenth red came from the poisoning section, and it taught something
the rule's own commit never said.** The `AgentToPreRegistration` probe files at
the committing agent's *own* anchor, so with the binding gone it creates a
**duplicate** link; `get_foresight_record` iterates links, so the commitment
appears twice in `revealed`. That binding guards the foresight denominator
against **inflation** by a third party, not only against misfiling.

#### The sixth injection tested the opposite direction, and I was wrong

Every injection above removes a check, testing **under**-refusal. Run
[`38129574846`](../../actions/runs/38129574846) made one rule —
`TargetToCritique` — refuse **every** link, correct ones included. That is the
failure the harness's part 1 claimed to exist for. Three results, and the
headline is that the claim was wrong:

**Part 1 cannot catch a rule that refuses everything.** Link creation happens
inside the same zome call as entry creation, so such a rule fails
`create_critique` itself — during setup, before any read runs. The harness
header said part 1 was "the only thing standing between an over-refusing rule
and a fully green run"; it is not, and the injection is how that was found
rather than argued.

**Detection was by crash rather than by a named check:** `internal_error:
Source chain error: InvalidCommit …` plus a stack trace into `node_modules`. CI
went red, so detection is real — but a crash says the zome broke without saying
*which property* broke, and naming the property was part 1's whole
justification.

**And the harness that caught it was a different one.** `domain-index.mjs` died
first, because it is an earlier `conductor.yml` step that also calls
`create_critique`. **Which harness reports an over-refusing rule is an accident
of step ordering**, not of design — which means no harness owns that failure
mode today.

**Fixed rather than reworded.** A `seed()` wrapper now guards all ten seeding
calls in `attachment-links.mjs`: a refused seeding call prints a named failure
identifying the call and stating what it implies — *a rule is over-refusing,
rejecting correct writes, and every refusal probe below would still pass
against it*. The falsified claim is corrected in place rather than deleted.

**Where the evidence stands, as arithmetic rather than a fraction.** Both
halves — base comparison and author binding — of all eighteen link rules, plus
the update refusal, the tag rule, the shared anchor helper and the Claim/Mew
discrimination, have each been watched failing on their own probe. **38 of 38
probes are proven sensitive**, and five of the six poisoning checks have gone
red on a real poisoning.

**58 of the 101 checks have never been shown to fail**, and naming them is more
useful than a percentage: the **38 paired validation-source assertions**, which
would fail only if a refusal arrived from a coordinator guard rather than from
validation; the **18 positive reads**, which are the paragraph below; one
plumbing control; and one check proven **insensitive** rather than unproven.
**The rules are well evidenced. A little under half the individual assertions
are.** That is the honest shape of it.

**The 18 positive reads are NOT waiting on an over-refusing injection, and this
section said they were long after one had been run.** That exercise exists — run
[`38129574846`](../../actions/runs/38129574846), `TargetToCritique` made to
refuse every link, correct ones included — and its result was that **part 1
never executed.** Link creation shares a zome call with entry creation, so an
over-refusing rule fails *setup*, long before any read; the run went red by
crashing rather than by naming a property. **That is a property of the substrate
rather than of the harness**, which is the same mechanism this section already
describes two paragraphs down for `RetractionToReplacement` — *"an over-refusing
rule makes the whole create fail"* — stated there and not carried up to here.
**So the over-refusing injection is not the next exercise worth running: it is
done, and it closed the route.** Those 18 are **unproven by a route nobody has
built**, rather than pending a known one. What they are sensitive to is the
narrower case — a defect breaking a legitimate *read* while leaving writes
intact, the coordinator's read-path anchor derivation drifting from the one it
wrote through, which refuses nothing and returns nothing. **That has not been
injected, and nothing here claims it would work until it has been.**

**What the FIRST injection did not cover, said when it was the only one.** It was run against the twelve-probe, 35-check version. The
tenth rule brought two more probes and two more controls, so **the six checks
added since have not themselves been injected**: the recorded red is evidence
about `ClaimToRetraction`'s base rule and about this harness's machinery, not
about every check later added to it.

**The two new controls close a hole the first version had**, and it was found
by adding the tenth rule and looking for its control rather than by anything
failing. `RetractionToReplacement` and `SpeciesToParent` are read by nothing,
so part 1's eight reads could not touch them — and an over-refusing rule on
either would have left the whole run green, since every check in part 2 only
looks for refusals. Their honest path is exercised from the write side instead:
`create_retraction` and `create_critique_species` each write one of those links
themselves, so an over-refusing rule makes the whole create fail. **The first
version of this harness retracted only with `replacement_claim: null` and
therefore never exercised that link at all.**

**Why part 1 of that harness is not a formality.** Four of the nine rules
compare a link's base against an agent anchor derived independently in both
crates — `agent_anchor_hash`, duplicated across `dna/integrity` and
`dna/coordinator` because the two share no library, the same contract the
domain and taxonomy anchors already carry. **If those derivations ever
disagree, every honest by-author link on the network is refused and all twelve
forgery checks still pass.** A rule that refuses everything satisfies every
test that only looks for refusals, which is why eight positive reads sit in
front of them.

#### The update decision

**The fifth finding was a decision, and it took four protocol versions to
make.** SPEC §5.1 had recorded the gap since version 4 and deliberately left
it: refusing updates "would change what the network accepts for every entry
type, which is a far larger decision than closing a link-delete hole, and no
evidence has been offered that it should be made". That was a defensible
deferral, and its reasoning was measuring the wrong thing.

**"Nothing reads update chains" was true of the relation and false of the
entry.** An Update stores its new entry, which arrives at validation as
`OpEntry::UpdateEntry` — a variant `validate_create_entry` never matched, so it
fell through the catch-all and **no entry validator ran on it at all**. The
body is then addressable by its own hash through `get_claim`, `get_evidence`
and `must_get_entry`, none of which touches an update chain. The capability was
not "stored and surfaced by no reader"; it was an unvalidated write of any
entry type, any content, any claimed author, readable by hash.

**Decided: refuse app-entry updates.** Four reasons, and the third settles it.

1. **Nothing reads update chains** — re-measured across the coordinator, the
   UI, the SDK and the MCP server: zero `get_details`, zero `Details::`, zero
   `.updates`. Refusing breaks no feature because no feature uses them.
2. **No extern called `update_entry`**, so no client could author one through
   the shipped API. The capability was reachable only by a peer running a
   modified coordinator — which stays on this network — so it was available
   only to the party it should have been guarded against.
3. **A validated update would still be invisible**, which is why "validate
   updates properly" is not the better option it looks like. Every index, link,
   critique and conductance here is anchored on the **original** entry's hash.
   An update creates a new entry plus a relation; links keep pointing at the
   original and `get()` on its hash keeps returning it. Only a reader walking
   update chains sees the new content, and nothing walks them. Validating them
   would permit a capability no reader can observe — checked, stored, and
   unreachable, which is worse than either refusing it or building it properly.
4. **It is in tension with the protocol's own remedies.** Erasure is
   structurally impossible here and the remedies are **additive**: a
   `Retraction` by the author, an `AntibodyPattern` by anyone, each leaving the
   original readable with the objection attached. Mutation is the non-additive
   remedy. If a `Claim` could be edited, "the record" becomes "the current
   version of the record", and a critique could be answered by editing the
   thing critiqued rather than by replying to it — against Invariant #3, that
   every claim carries its own history.

**If mutation is ever wanted it arrives as a feature with a design** — an
explicit additive mechanism with a reader, a revision entry type and a link,
validated like everything else — not as a latent capability nobody can see.
That is the form in which to reopen this.

**And the refusal is scoped, which is where it could have gone badly wrong.**
`FlatOp::Update` covers `Agent`, `CapClaim` and `CapGrant` as well as `Entry`.
A capability grant is itself a source-chain write, so a blanket refusal makes
`authorizeSigningCredentials` fail and leaves **a network nothing can call** —
the exact failure the protocol-version gate already hit and recorded, which is
why that gate is scoped to two op kinds rather than the whole callback. Same
scoping here: refuse the protocol's own entries, leave the conductor's plumbing
alone. Whether agent key rotation *should* be permitted is a separate question
and is not decided by this change.

**Watched being refused, with the forgery it bought.** `attempt_entry_update`
is the prober — needed because nothing else in the tree calls `update_entry`,
which is precisely why the gap was untestable from the tree — and §2b of the
harness attempts a Claim update **into another agent's name**, requiring DHT
validation to refuse it. Its control is the scoped half: credentials and zome
calls still work afterwards. **That control proves cap-grant issuance survives
and does not exercise `OpUpdate::CapGrant` itself**, since nothing in the
harness can force a grant to be updated rather than created — said plainly
rather than letting a passing control imply more than it tests.

**Five forks, and the price is the same each time, which is why they were
paid now.** `protocol_version` went 4 → 5 → 6 → 7 → 8 → 9 in a day — five
rules and two entry-type changes at 8, the update refusal at 9. Each bump changes
the DNA hash and orphans every entry written under the old one — a cost borne
entirely by whoever holds data at the moment of the fork, and **before the
first user there is nobody to bear it.** §5.1 made that argument for the
version-4 fork and it holds three times over: the alternative was carrying nine
forgeable link types into a release and charging real users for the fix later.
The fourth fork took the bridge five and the two entry fields together, since
adding a field to an entry type forks exactly as violently as removing one
(§11.1) and there was no reason to pay twice.

**Also worth stating once: Holochain `0.7.0` is pre-1.0**, and the API churn
absorbed over the last month is the evidence for that rather than an argument
about it.

**What can be shipped today, honestly:** a release for early adopters who
install a `.webhapp` and expect rough edges. INSTALL.md already states the real
caveats in plain terms — the single measured cross-internet crossing, and a
returning node taking minutes to catch up — which is further than most projects
get at this stage. **What should not be claimed today is mass-adoption grade.**


**AND THE NPM REPUBLISH ROW IS GONE BECAUSE IT WAS STALE FOR A MONTH, which is
the failure this section exists to prevent, committed by this section.** The row
read *"`scripts/publish-packages.sh --publish`, run by somebody with publish
rights… both published packages are broken against Holochain 0.7 today"*. It had
been false since **2026-09-12**, and the contradiction was sitting a few hundred
lines below it in this same section: *"The one with real outside impact was the
npm republish, and it happened on 2026-09-12"*, with `0.1.2` of both packages on
the registry as `latest`, verified by installing from the registry into an empty
project. One of the commits that followed is titled *"The republish happened, and
one of its two reasons outlived it."*

**Checked rather than assumed, since the row had been quoted often enough to
deserve it:** the registry serves `0.1.2` for both packages and this tree is also
at `0.1.2`, so there is no version to publish and the script refuses on exactly
that; only three commits have touched `agent-sdk/` or `mcp-server/` since, all
about lockfiles rather than runtime code; and `conductor.yml` runs
`published-packages.mjs` against a real Holochain 0.7 conductor on every push, so
the "broken against 0.7" half was not true either.

**The lesson is about re-reading rather than about npm.** This table was
restructured twice on 2026-10-10 and the row was carried through both passes
verbatim, each time described as the one item needing a person. A status line
does not go stale only by sitting still — it goes stale by being **copied
forward**, which is the one operation that feels like maintenance.

**THE GOSSIP INVESTIGATION IS FROZEN as of 2026-10-11, and the reason is that it
stopped being about this project.** Every remaining question below sits in
`kitsune2` or Holochain's op store, not in this repository, and the work had
reached the point where each answer produced a question one level further away:
five hypotheses proposed in a day, four retired, three instruments added, and
the last live lead further from this codebase than the first. The roadmap above
is **78 of 79 items checked**, and the one open item is a surfacing ratio whose
residue is deliberate. There is no code here waiting on any of this.

**What is frozen, kept in one place so none of it has to be rediscovered:**

| Question | Where it got to |
|---|---|
| Why nodeA's URL turns over at ~926s | instrumented, event has not recurred |
| Why nodeA omits the op from ~60 consecutive Accepts | bookmark eliminated by measurement; arcs constant; unexplained |
| Why an eligible op went undelivered for seven minutes | `when_integrated` ≈ the cursor, and the comparison is inclusive — so it was eligible. Unexplained |
| Why nodeA never offered the claim at all | an announcement failure, upstream of everything instrumented |
| Why one failed connect marks the peer and another does not | the 1.0s control rules out the simple reading |
| The middle dequeue in both slow traces | no gossip message within a second of it |
| Shape B's trigger | starvation versus an iroh-level defect, undistinguished |
| Report burst exhaustion as an outcome, or widen past 600s | a decision, deliberately not taken |

**What reopens it: a user-visible failure, not a red tick.** An entry that never
arrives at all, a report from somebody running the `.webhapp`, or a CI failure
whose *first* occurrence is already outside everything documented here. A slow
crossing, a non-crossing that later crosses, or another sighting of a mode
already named above is the known behaviour of this substrate and is **not** a
reason to resume — INSTALL.md states the caveats to a first-time user, and the
three instruments stay in place so that a real failure arrives already legible.

**And the standing recommendation the freeze above makes binding, which was the
clearest thing eight batches established: stop running batches.** Batches 1 through 8 produced sixty trials of
distribution and one mechanism, and that mechanism came from reading four
conductor logs rather than from the sixty. Every advance on 2026-10-10 came from
an instrument or a source reading; every batch after the fifth confirmed a shape
already visible. The next finding is in the logs the modules now emit.

**Settled on 2026-10-10, kept because a reader needs to know these were asked
and answered rather than never considered.**

| Was open | Outcome |
|---|---|
| Closing the `NoDiff` caveat | **Closed by batch 5** ([`38024547790`](../../actions/runs/38024547790)) — the `NoDiff` trial with the integration check active at 0.0s. [#222](../../pull/222) `43018b4`. |
| The `NoDiff` mechanism | **Falsified by the same trial.** All 35 `NoDiff` messages carried non-empty `new_ops`; identical snapshots are the expected state for a recent op, which rides the bookmark into a fetch queue. An expected condition had been taken for the defect. |
| Make the fetch queue visible | **Done**, [#223](../../pull/223) `6ea451e` — and its first run disproved the mechanism #222 had proposed. |
| Is the fetch drop the defect? | **No**, at n=12. 74% dropped and crossed in 24.1s; 78% dropped and never crossed. The fetcher drops in 12 of 12 at 43–78%; the publisher drops nothing. Positional as to which node, variable as to rate, predictive of nothing. [#224](../../pull/224) `1d3596a`, [#225](../../pull/225) `c5669e8`. |
| Do the ops never recover, or does the harness stop watching? | **Both.** Batch 7 at 600s crossed two at **424.6s** and **360.6s**; batch 8 at 1500s crossed one at **943.0s** and went 12 for 12. Non-crossings of that shape were truncated recoveries. [#226](../../pull/226) `9b6526f`. |
| What excludes nodeD's only peer | **The unresponsive entry, keyed by URL** (`core_space.rs:268`, `initiate.rs:269`) — not by expiry. Batch 8's block ended at **926.4s** when nodeA reappeared under a new URL, which is why it bore no relation to the 1200s `agent_info.expires_at` predicted from the code. [#227](../../pull/227) `967a671`. |
| The `iroh incoming connection failed` discriminator | **Falsified on its passing row.** A run logging `nodeB: 6 x` passed every check, so the signature marks a disrupted transport rather than a failed run. [#221](../../pull/221) `a708142`. |
| Does `roundTimeoutMs` separate anything? | **No**, across 36 trials. Batches 6 and 7 are exact mirrors; batch 8 is 6-for-6 on both arms. The arms are the experiment's own independent variable and they predict neither failures nor slow crossings. |

**#218 landed** as merge commit `3018178`, and it carried two things. The
four-batch census: 48 trials, 13 non-crossings (27%), and the `NoDiff` mode at
**3 in 48, about 6%** — with the caveat explicitly *not* closed, because batch 4
produced no `NoDiff` trial and twelve immediate integrations do not retroactively
measure a trial that ran before the instrument existed. And the **426.0s Phase 0
baseline** recorded below, whose value is not the figure but the census beside
it: `initiate too soon` at **zero on every node**, which is what stopped burst
exhaustion being the only available path into the 300–600s band.

**#127 through #135 all landed.** #127 is a diagnostic rather than a fix —
`real-gossip` reporting how many peers each conductor has heard of, so the next
missed gossip says whether the two nodes had even met; the occurrence that
prompted it is recorded further down this section. #129 closed the `notes-ui`
intermittency described immediately below, along with a second defect found
underneath it.

**One thing is open, and this section said "nothing is open" for a day while
[#134](../../pull/134) was sitting in CI.** That sentence was true when written
and stopped being true without anybody editing it, which is the failure this
whole section is an argument against — a status line is only worth reading if
going stale is treated as a defect in it. #134 has since landed: `SPEC.md`'s
function list is something CI notices now, and it found real drift on its first
run. What is open is one item, and it is not blocked on effort:

- **The `real-gossip` forward-leg intermittency is open again, with a narrower
  suspect than it has ever had.** Its third occurrence ruled out peer discovery
  — the standing hypothesis — using counts taken before the publish, and it is
  recorded in full further down this section. **Closed: cause found in the
  substrate, and the check is now two checks.** Publishing an op has no retry in
  `kitsune2` 0.5.0, so a missed first publish can only be repaired by a gossip
  round — and gossip re-initiates every 120 seconds plus jitter, which was the
  same figure as this harness's own window, so the repair could never beat the
  deadline. Convergence now gates at 180s; a slow direct publish is a warning
  carrying its measured time. **What remains open from that investigation is the
  second failure shape the batch turned up**, in which nothing crossed in either
  direction although both conductors reported knowing 2 peers — five runs inside
  a 12-second window, unexplained, and deliberately not pooled with the first.

**The flake was provoked rather than waited for: 30 dispatched runs, 7 failures
— and they are TWO different shapes that must not be pooled.** `network.yml` was
dispatched 30 times in three waves of ten, one throwaway ref per run because its
concurrency group is per-ref and same-ref dispatches cancel each other. Pooling
those 7 into "23%" would be the most misleading number this section could print.

**Shape A — the historical flake, and the probe's signature for it held twice.**
One failure in each of the first two waves, 2 of 30:

| Run | Fresh claim | The missed claim |
|---|---|---|
| `34671043317` | crossed in **2.0s** | turned up **12s after the fresh one**, ~134s after its own publish |
| `34671351347` | crossed in **2.0s** | never arrived, through 30 more seconds of probing |

In both, new publishes were crossing in two seconds while an op already two
minutes old sat undelivered, with peer counts at `2` and `2` before the publish.
For these two occurrences discovery is out, the transport is out, and "the path
was down and came back" is out — a path coming up would have delivered both
claims in the same poll, and in the first run the fresh claim beat the old one by
twelve seconds. **The suspect is the delivery and retry of an op that missed its
first attempt**, which is readable code rather than a wait. That is two
occurrences agreeing, not a proof: n is 2.

**Shape B is no longer unexplained, and the evidence had been in the dumped logs
the whole time.** Reading the conductors' own logs from all seven failures and
thirteen of the passes produced a clean discriminator:

| | `iroh incoming connection failed` |
|---|---|
| All 7 failing runs | **2 to 7 occurrences each** |
| 13 passing runs sampled | **zero** |

The message is `Accepting incoming connection failed … src: Some(timed out)`. A
QUIC session could not be **accepted** — the peers knew of each other from the
bootstrap server and could not reach each other. That is the direct evidence for
the caveat this section had only reasoned its way to: a peer count is bootstrap
knowledge, not a working session.

**And it does not separate shape A from shape B — it separates failures from
passes.** Both stranded-op runs carry it too, five times each. So the two shapes
are degrees of one thing rather than two defects: the transport fails to
establish sessions, and whether that strands a single op or stops everything is a
matter of how much of the window it covers. It also completes shape A's chain,
which until now ended at a hypothesis: an accept timeout is exactly what marks a
peer unresponsive or fails a `send_module`, and `core_publish.rs` then skips or
drops the op with no retry.

**That table's passing row is now falsified, by a run that passed.** Twelve
`network.yml` dispatches off `8742211` (runs
[`38023962491`](../../actions/runs/38023962491) through
[`38024007232`](../../actions/runs/38024007232)) **all twelve passed**, and one of
them — [`38024003109`](../../actions/runs/38024003109) — logged `nodeA: 1 x` and
`nodeB: 6 x "iroh incoming connection failed"` while passing every check in both
harnesses. Six occurrences is inside the 2-to-7 band the failing runs showed. So
the signature does **not** separate failures from passes: it marks a transport
that was disrupted, and whether that disruption costs the run depends on how much
of the window it covers — which is what the paragraph above says about the two
*shapes*, now true one level up as well.

**The honest limit on that correction.** The log-signature block only prints when
a crossing is slow, so this batch can count the signature in that one run and in
none of the other eleven. The counterexample stands on its own — a passing run
with six — but no replacement rate is measurable from here, and the original
table's numbers are left as written rather than edited, because they were a true
reading of the runs they described.

**The same run is shape A's third occurrence, and the first one that was
repaired.** Its probe signature held exactly as the previous two did — peer
counts `2` and `2` at publish and again at 60s, then `STRANDED OP: the fresh
claim crossed in 0.0s and the missed one is STILL absent`. The difference is the
ending: the missed claim **arrived after 176.8s**. The two earlier occurrences
turned up ~134s after their own publish and never arrived at all, so this is the
first time the repair has been watched completing. **It would have failed under
both retired windows** — 120s and 145s — and passed under 330s as a warning
carrying its time. That is a second vindication of the widening, from a run
nobody set up to test it.

**A single `initiate too soon` is background noise, which bounds what the
five-on-nodeB occurrence meant.** Four of these twelve passing runs carry exactly
one (`38023962491`, `38023994105`, `38023998911`, `38024007232`), all with fast
crossings. The count was the finding, not the presence — worth stating because a
reader grepping a green run's census will find the string and have no way to know
it is unremarkable.

**Twenty-four fresh measurements, and the middle of the range is populated.**

| | n | measured |
|---|---|---|
| `real-gossip` forward leg | 12 | 2.0 2.0 2.0 4.0 4.0 4.0 6.1 6.1 12.1 14.1 20.1 **176.8** |
| `partition-rejoin` Phase 0 baseline | 12 | 0.0 0.0 0.0 5.0 5.0 5.0 10.0 15.1 20.1 20.1 20.1 **50.1** |

Read against the 426.0s baseline recorded above, 50.1s and 176.8s matter more
than the eleven fast ones: the entry two above this says the pair 426.0s-then-5.0s
shows a network "either immediate or minutes-long with nothing in between", and
these two sit in between. **That sentence was about one pair and is defensible as
written, and it reads as a stronger claim than twenty-four measurements support**
— so it is qualified here rather than left to be quoted on its own. A long right
tail is the shape the evidence now has; two modes is not.

**Two more, from the first real-network run that needed the crossing retry**
(2026-10-14, run [`38546085167`](../../actions/runs/38546085167), `network` and
`partition-rejoin` on the same commit and the same minutes):

| | measured | window |
|---|---|---|
| `real-gossip` forward leg | missed, missed, **243.5** | three 330s attempts; `CROSSING_ATTEMPTS` |
| `partition-rejoin` Phase 0 baseline | **never crossed** | one window, no retry — the job failed at setup |

**These two belong together or neither is worth recording.** They are the same
intermittency observed twice at once, under the only difference that matters —
one harness re-asks a missed crossing and the other does not. The forward leg's
`243.5` is also not comparable to the twelve above without its attempt number:
it is 243.5s *into a third fresh publish*, roughly 903s after the first one, so
as a propagation figure it sits past the `176.8` tail and as a gate figure it is
a pass. The same run's other legs were unremarkable — `get_claims_by_agent`
4.0s, reverse leg 2.0s, §9's paired control 4.0s — which is the forward-leg
asymmetry this section records further down, not a slow network overall.

*(Provenance, because it explains why there are twelve `network.yml` runs and not
one: these were dispatched while aiming at a fifth `NoDiff` batch, which lives in
`peering-rate.yml` and not here. A twelve-trial `NoDiff` batch is one dispatch of
that workflow, with `trials: 6` across two arms — and the throwaway-ref-per-run
method belongs to this workflow's flake probe, because `network.yml` sets
`cancel-in-progress: true` on a per-ref group while `peering-rate.yml` does not.
The batch was wrong for its purpose and the runs are still measurements, so they
are recorded for what they are.)*

**Two more signatures change what the repair interval actually is.** The same
logs carry `PeerBehaviorError { ctx: "initiate too soon" }` and
`Unsolicited Accept message`. So a gossip round can time out at 15s, its late
Accept be discarded as unsolicited, and the **retry be refused** — and the gate
on that refusal is the **burst limiter**, and an earlier version of this section
said it was `min_initiate_interval_ms` — which was wrong, and wrong in the
direction that matters. That field is declared, defaulted to 300,000 and set by
test harnesses, and **nothing in kitsune2 or holochain reads it**; its own doc
comment says a burst mechanism replaces it, and it does.
`respond/initiate.rs` refuses on `burst.check_accept`, and `burst.rs` allows
`initiate_burst_factor * initiate_burst_window_count` = 3 x 5 = **15** accepted
initiations per peer inside a sliding window of
`initiate_interval_ms * initiate_burst_window_count` = **600 seconds**. Fifteen
per ten minutes, per peer — a rate limit, not a floor. A node whose rounds keep
failing burns its fifteen and is then refused until timestamps age out, so the
true ceiling is nearer **600s** than 300s. Evidence consistent with that: run
`34671351347` had not converged at 150s, and the shape B runs had not at ~210s.

**The decision was taken: `GOSSIP_REPAIR_WORST_CASE_MS` is now 300s and
`CONVERGE_WINDOW_MS` is 330s.** That covers the ordinary refused-retry case with
room for the interval, the jitter and a round, and it is **a chosen ceiling
rather than a derived maximum** — the constant's name overstates it slightly and
its comment says so. What it deliberately does not cover is an **exhausted burst
allowance**, because that would need a window past 600s, which at the equal
budgets this harness keeps is over twenty minutes in a failing run before
sections 6 to 9 start. That residue is a known gap, recorded here rather than
implied by a constant: a run that fails with `initiate too soon` in its logs and
no convergence may simply have run out of allowance, and the harness now prints
that signature so the reader can tell.

**The widened window was vindicated and its residue reached, by the same run,
within minutes of shipping it.** The very first CI run carrying the 330s window
([#143](../../pull/143), `34676896521`) failed, and it is worth more than a green
one would have been:

| Section | What happened |
|---|---|
| 3, the gate | **never converged**, through the full 330s |
| 3, the probe at 60s | `NO PATH YET` — neither the fresh claim nor the missed one |
| 3, the log scan | nodeA 1 x accept timeout, 1 x `database is locked`; **nodeB 4 x accept timeout and 5 x `initiate too soon`** |
| 8, the reverse leg | **passed, after 215.2s** |
| 9, paired control | passed — the network recovered later in the run |

**215.2 seconds is the measurement that justifies the ceiling**, and it is an
accident of timing that it exists at all: a reverse leg taking 215s would have
FAILED under the old 120s window and been inexplicable under the old 145s figure.
Raised to 300s the same afternoon, it passed and was reported as a warning. So
the decision to widen is no longer an argument from the substrate's defaults —
there is a crossing in the record that needed more than both of the previous
numbers and less than the new one.

**And the gap the ceiling deliberately leaves is not theoretical. It is what
failed this run.** Five `initiate too soon` refusals on nodeB is an exhausted
burst allowance — 15 initiations per peer per 600s — and with the retries refused
the op had no mechanism left inside 330s. Until this run, "an exhausted burst
allowance reaches toward 600s" was a reading of `burst.rs`; it is now a thing
that has happened, in the first failure after the change, which is a different
kind of fact and should not be left filed as a cautious aside.

**The next run, on an identical tree, crossed in 6.1 seconds** with the direct
publish landing and the probe silent. That pair — 330s of nothing, then 6.1s —
is this intermittency's whole character in two consecutive runs, and it is now
legible from the output alone rather than from a bare red tick.

**What this leaves open is a question rather than a defect, and it is the same
question one level deeper.** A convergence failure carrying `initiate too soon`
is the substrate's own rate limiter behaving exactly as designed — which is the
argument that already moved a slow direct publish from a failure to a warning. So
the honest options are to report burst exhaustion as an outcome rather than gate
on it, or to widen past 600s and accept failing runs over twenty minutes long.
**The second is not recommended**, and neither is being taken here: the evidence
for the first is one occurrence, and one occurrence is what this section has
twice been wrong to act on.

**Half of that question now has a measurement, and it came from this branch's own
CI run rather than from a dispatch batch.** In run
[`37719653059`](../../actions/runs/37719653059), `partition-rejoin`'s Phase 0
baseline — both nodes up, nothing partitioned, no probe interference — **crossed
in 426.0 seconds**. So the op arrives **late rather than never**, which is the
half of the open question above that had no datum attached to it. The crossing is
past `CONVERGE_WINDOW_MS`, so an identical crossing in `real-gossip` would have
been a red tick with nothing to read; it was recorded only because
`partition-rejoin` budgets 600s and polls all the way through.

**And it does not fit the burst-exhaustion story — the census for that run shows
`initiate too soon` at ZERO on every node.** That matters more than the figure
does. The residue the ceiling deliberately leaves was argued from `burst.rs`:
fifteen initiations per peer per 600s, exhausted, retries refused, nothing left
inside 330s. Here the rate limiter never engaged at all and the crossing still
took 426.0s. **So burst exhaustion is not the only path into the 300–600s band**,
and the band cannot be read as that one mechanism's signature.

What the census does carry for that run is a different signature in quantity:
`No agents with overlapping arcs available` **39 times on nodeA and 29 on
nodeB**, with nodeA's first `Initiated gossip with` landing **11.4s** after its
initiate task started and nodeB's **23.4s** after. Both nodes were running
rounds and finding no overlapping-arc peer to run them against. The accept-timeout
cluster that discriminated failures from passes across the thirty dispatched runs
is **not** what this looks like: nodeB logged one `iroh connect timed out`, one
`Unsolicited Accept message`, one `Peer behavior error` and three `database is
locked` — present, singular, nothing like 2-to-7 occurrences each.

**The harness said this itself, in the run output, and then declined to claim a
pass it had not earned.** It printed `THE 426.0s IS THE FINDING, not this cap`,
capped the partition dwell at 300s because a sound 5x dwell of 2130s does not fit
the job, and reported the divergence assertion as **INCONCLUSIVE** rather than as
a pass — nodeB showing zero in claimA's domain cannot distinguish "the partition
held" from "it has not arrived yet" when the dwell is shorter than the crossing
the same network had just taken. That is the right outcome and it is why the job
is red: the failing check is `the baseline is fast enough to measure divergence
inside the job budget`, not any claim about partitions.

**n is 1.** One occurrence is what this section has twice been wrong to act on,
so no window moves on it and the options above stay as they were. What changed is
narrower and worth the paragraphs: "arrives late" is a measurement now, and
`initiate too soon` is no longer load-bearing for it.

**Its companion measurement is 5.0s, one docs-only commit later.** Run
[`38021587179`](../../actions/runs/38021587179) — the same branch, the same
harness, a tree differing only in this section's prose — took **5.0s** on the
Phase 0 baseline where the previous run took 426.0s, passed the divergence
assertion it had had to report INCONCLUSIVE, and finished both harnesses with
ALL CHECKS PASSED in 5m49s against 16m52s. Convergence was 20.1s and 30.1s, the
post-heal crossing 5.0s.

**426.0s then 5.0s is the same pair this intermittency has already shown once**,
at 330s-then-6.1s two entries above, and recording the fast half matters as much
as the slow one: without it the 426.0s reads as a network that is slow, when what
the two runs together say is that the *same* network is either immediate or
minutes-long with nothing in between and no change to the tree. That is a
property of the substrate's round scheduling rather than of this harness, and it
is why a mean over these runs would describe nothing real.

**The diagnostic was the actual defect here.** For ten occurrences the workflow
dumped these logs and nothing read them — the red tick said "nodeB never
received it" while the answer sat forty lines down in output that looks like
noise. `real-gossip` now reads the conductors' logs itself on a failure and
reports which signatures appear, with what each one means. A failure with **none**
of them is reported as new rather than filed alongside the known ones, since
every measured failure so far had at least one.

**What remains genuinely open about shape B is only its trigger**, not its
mechanism: accept timeouts on a 2-vCPU runner under ten concurrent dispatched
jobs look like resource starvation, and the clustering fits that, but nothing
here distinguishes starvation from an iroh-level defect. The five passes
interleaved with the five failures in the same wave argue against a simple
"everything was slow at 04:00" story.

**Shape B — five runs in which NOTHING crossed, and it is not a rate.** Every
failure in the third wave, 5 of 10, each red on 10 checks rather than 1 or 7:
nothing reached nodeB, the reverse direction failed too, and section 9's paired
control failed. They published **within 12 seconds of each other** (04:00:12 to
04:00:24), and the five runs that PASSED in that same wave are interleaved with
them by start order — so this is neither a clean time window nor five
independent samples, and it is excluded from the rate above rather than added to
it. It is unexplained. Candidates, none confirmed: an artifact of dispatching 30
runs from one account inside 20 minutes, or a hosted-runner window. **What makes
it worth recording anyway is that all five reported `nodeA knows of 2 peer(s),
nodeB knows of 2` while carrying nothing in either direction for over two
minutes.** That is the sharpest evidence yet for the caveat stated above — the
count is bootstrap knowledge, not a working session — and it is a shape this
harness had never recorded before.

**So the rate is about 7% for the shape that has been failing all along** (2 in
30), consistent with "about once a day". And the method carries its own warning:
dispatched runs on a quiet account need not reproduce the load profile of the
pull-request queue where this flake has historically appeared, and wave three is
a concrete reason to distrust any rate pooled out of such a batch. **Corrected
2026-10-24: that profile is not inter-job contention.** Every workflow is
`runs-on: ubuntu-latest`, so each job holds its own VM and shares neither CPU nor
the ports `sandbox.sh` binds; a `ui` failure on 2026-10-24 came with one sibling
job alive on another machine entirely. Whatever separates a queue from a quiet
account, it is not jobs loading each other — see `docs/open-work.md` 1.7.

**And then the cause was found by reading the substrate rather than by waiting
for another occurrence, and it is two ordinary things colliding.** The sources
are in the cargo registry for `kitsune2` 0.5.0 — the line Holochain 0.7.0 builds
against — and they answer the question the probe had narrowed to.

**First: publishing an op has no retry.** In
`kitsune2_core-0.5.0/src/factories/core_publish.rs`, `outgoing_publish_ops_task`
drops an op on the floor in two distinct ways. If the receiving peer's URL is
marked *unresponsive* in the peer meta store it **skips the publish entirely**
(`continue`), and if `send_module` returns an error it logs
`could not send publish ops` at warn level and carries on to the next item. There
is no retry queue and nothing rescheduled. **Once a direct publish misses, the
only thing that can ever deliver that op is a gossip round.** That is exactly
the shape the probe measured: the live path working for new ops while one
specific older op sat undelivered.

**Second: gossip initiates every two minutes.** From
`kitsune2_gossip-0.5.0/src/config.rs`:

| Parameter | Default |
|---|---|
| `initial_initiate_interval_ms` | 1,000 |
| `initiate_interval_ms` | **120,000** |
| `initiate_jitter_ms` | 10,000 |
| `min_initiate_interval_ms` | 300,000 — **declared and never read**; the burst limiter replaced it |
| `initiate_burst_factor` x `initiate_burst_window_count` | 3 x 5 = 15 initiations per peer per 600s |
| `round_timeout_ms` | 15,000 |

The fast one-second interval is **not** the steady state. `initiate.rs` uses it
only in the branch where a local agent's storage arc is still growing; once every
local agent is at its target arc — which is the case for the full-arc nodes this
harness runs — the loop sleeps `compute_delay(initiate_interval)`, which is
120 seconds **plus up to 10 seconds of jitter**, between initiation attempts.
Holochain 0.7.0 does not override these: nothing in `holochain_p2p`'s spawn
configuration or the conductor config sets them.

**So `real-gossip`'s window is numerically identical to the recovery interval it
is implicitly racing, and the jitter is added on top.** `GOSSIP_WINDOW_MS` is
`120_000`; `initiate_interval_ms` is `120_000`. Whenever the first publish
misses, **the only mechanism that can repair it is guaranteed to arrive after the
harness has already given up** — gossip at 120 to 130 seconds, the check
abandoning at exactly 120. That is not a hypothesis that needs another
occurrence; it is arithmetic over two published defaults, and both measured
failures fit it:

- `34671043317` — the claim arrived **~134s** after its publish, which is the
  120s interval plus jitter plus the round itself. Only the probe's extra 30
  seconds of watching saw it at all.
- `34671351347` — nothing by 150s, consistent with a round hitting the 15s
  timeout and its retry being refused by the peer's burst limiter.

**This reframes the rule this section has twice applied, and the reframing is the
part worth arguing about.** "A timeout raised to hide a stall makes it slower to
notice rather than absent" was right for `notes-ui` and for `transitive-gossip`,
and it is why nobody widened this window. But 120 seconds here is not a patience
figure somebody chose generously — it is **below the documented recovery time for
the exact condition under test**, so the check as written can fail on a network
that is behaving exactly as its substrate says it will. That is a
mis-specification rather than a stall being hidden.

**The decision was taken: the check is split in two.** It is recorded here with
the alternative it was chosen over, because the reasoning is the part that has to
survive:

- **Widen the window past `initiate_interval + jitter`** (≥140s, realistically
  150s). One line, and the check then means "it arrives, eventually". The cost is
  that a genuinely lost op is no longer distinguishable from a slow one, and the
  failing path gets slower — which is the reflex this section has twice refused.
- **Split it into two checks with different names and budgets** — one for the
  direct publish landing promptly, one for eventual convergence via gossip. More
  work, and it is the honest shape: "the publish landed" and "the DHT converges"
  are different promises, and conflating them is what produced a red tick nobody
  could read. The `STRANDED OP` and `STRANDED THEN REPAIRED` verdicts already
  separate the two cases at diagnosis time; this would separate them at assertion
  time.

**The second was chosen and is built.** `GOSSIP_WINDOW_MS` is gone, replaced by
two budgets whose values come from the substrate rather than from taste:

| Constant | Value | Why that number |
|---|---|---|
| `PROMPT_PUBLISH_MS` | 60s | healthy crossings are 2-4s; the slowest recorded are 10.1s, 14.1s and 16.1s on loaded runners. Nearly four times the worst of those, and still well under gossip's first opportunity, so an arrival inside it means the publish path worked rather than that gossip covered for it |
| `CONVERGE_WINDOW_MS` | 330s | must clear `GOSSIP_REPAIR_WORST_CASE_MS` with margin |
| `GOSSIP_REPAIR_WORST_CASE_MS` | 300s | a **chosen ceiling**: covers a refused retry with room for interval, jitter and a round. Does not cover an exhausted burst allowance, which reaches toward 600s |

**The figure behind `PROMPT_PUBLISH_MS` is a sequence, and it is drifting
upward.** It was sized against a slowest-ever direct publish of 10.1s. The run
that shipped the split then recorded **14.1s**, and the next day's
documentation-only run recorded **16.1s** — each a new record, neither raising a
warning, because each is a direct publish that needed no repair. The budget is
still comfortable: 60s is nearly four times 16.1s. But it was originally
described as "six times the worst observed", and that multiplier is now under
four, which is the kind of quietly stale justification this section treats as a
defect. **What would change the decision is a fourth record materially above
these** — 60s is comfortable against 16.1s and would not be against 40s. The
warning itself is the instrument: it prints the measured time whenever it fires,
so the drift is visible rather than needing to be remembered.

**Convergence is the only one that gates**, because "an entry written on one
conductor reaches another" is the invariant this harness exists for. A missed
prompt publish raises a `::warning::` carrying the measured time and does not
fail the run — an op that publish dropped and gossip repaired is the substrate
doing exactly what its defaults say, and a red tick for that is the
flaky-red-meaning-nothing this section has twice refused. The warning is applied
to the reverse leg and the paired control too, not only to section 3, so a
direction that quietly drifts from 2s to 90s shows up as something that happened.

**The inequality is now enforced rather than explained.**
`CONVERGE_WINDOW_MS < GOSSIP_REPAIR_WORST_CASE_MS` *is* the defect this harness
shipped with, so the run aborts at setup if a future edit restores it, naming the
interval it collides with. Putting the window back to `120_000` was injected and
produces exactly that abort, before anything is published.

**Two consequences are deliberate and both cost something.** The probe now fires
at the 60s boundary rather than at 120s, which sharpens it — a repair seen inside
the probe is too early to be a gossip round, so the fetch queue becomes the
candidate, and the message says so instead of attributing it to gossip. And a run
where the entry genuinely never arrives now spends 180s here and another 180s in
section 5, where it used to spend 120s and 120s. Section 5 keeps the **same**
budget on purpose: holding one index to a laxer standard than the other was the
#131 defect and is not being reintroduced to save three minutes on a path that
should be rare.

**The split was watched failing in all four of its shapes**, with the budgets
scaled to seconds: a 10-second blindness produced a passing run with a warning
and a full diagnosis where the identical run used to be seven reds; permanent
blindness still failed the gate; the restored 120s window aborted at setup; and
nodeC made to claim it had seen the entry *only while the probe ran* turned two
of section 6's controls red — a 30-second hole in which the control asserting
"nodeC never sees it" had not been looking, now closed because the probe samples
the isolated node on every poll.

**The first of those two occurrences also corrected the probe, which is the
second time in two days a diagnostic here has been caught asserting a cause its
own numbers contradicted.** It printed `LATE PATH` — "the path came up some time
after the publish and then carried both" — beside timestamps showing the twelve
second gap in the wrong direction. So "both arrived" is three shapes, separated
by the ORDER of the two arrivals, which was already being measured and thrown
away:

- **`WINDOW TOO SHORT`** — the missed claim was already there at the probe's
  first poll, so it crossed within about a second of the window closing.
- **`LATE PATH`** — it arrived no later than the fresh claim. Consistent with a
  path that was down and came up, carrying both; the fix would be in
  `scripts/network.sh`.
- **`STRANDED THEN REPAIRED`** — it arrived *after* the fresh claim. The live
  path was working the whole time and a second mechanism delivered the old op
  later. This is what the real occurrence was.

**The second occurrence corrected a different line, and this one was mine to
own.** Section 5's poll printed `by-agent=1` for two solid minutes next to a
failing check. That index is keyed on the **author**, and the probe publishes as
the same author, so the count included the probe's own claim — the probe's fresh
*domain* keeps it out of the by-domain sections, and the comment claiming it
"cannot contaminate sections 4 to 7" was too strong. The check was never wrong,
because it matches on content; the number printed beside it was. It now reads
`by-agent=N, none of them this run's claim`.

**So the next action is a reading of section 3's output, not section 5's.** The
probe prints one of five verdicts and they point at different files:
`STRANDED OP` and `STRANDED THEN REPAIRED` at op publication and retry;
`LATE PATH` and `WINDOW TOO SHORT` at node readiness and `scripts/network.sh`;
`NO PATH YET` at sections 8 and 9 for whether it recovers at all.

**So the next thing to look at is still not code that anybody can simply sit
down and write.** Everything left is waiting on a person, waiting on an
argument, waiting on a recurrence, or one of the documentation items at the end
of this section — and those last ones are blocked on nothing at all, which
makes them the only work here anybody can simply pick up.

**The `notes-ui` intermittency is closed. The hypothesis was right, and writing
it down before it could be proved is what closed it** — the reproduction attempt
that failed left behind two specific reasons it failed, and both of them were
what the successful one needed:

- **The server side was ruled out, and stayed ruled out.**
  `NotesStore.createNote` inserts the note and THEN bumps the revision
  (`store.ts`), and the service is single-threaded, so a waking long-poll cannot
  see the new revision without the note. A snapshot generated after the write
  always contains it.
- **The cause was the client's two unordered writers to the same state.** The
  submit path (`notes-ui.ts`, composer `onsubmit` → `createNote` → `loadSpace` →
  `notesBySpace.set`) and the parked long-poll (`applySnapshot` →
  `notesBySpace.set`) both replaced the note list wholesale, and neither
  compared which was read first. A snapshot generated *before* your note that
  lands *after* your own read puts the list back without it — your own note
  vanishing from the screen that wrote it, which is the reported shape.
- **The fix needed no new plumbing, as predicted.** Both responses already carry
  a revision — `GET /spaces/:id/notes` returns `{ notes, revision }` and the
  events snapshot returns `revision`, both from the same store-wide counter — so
  the rule is to apply state only when it is not known to be older than what is
  held. `revisionBySpace` and `acceptRevision` in `notes-ui.ts`, consulted by
  both writers. Two smaller consequences are deliberate and documented at the
  code: equal revisions are applied rather than dropped, because the same
  revision is the same store state; and `loadSpace`'s three concurrent reads are
  stamped with the notes revision, the oldest of the three that is knowable,
  because stamping HIGHER than the data's real age is the one error that would
  lose writes.
- **It is now a forced check rather than a hope**, in `notes-live.mjs` — the
  harness that owns liveness, because the second writer does not exist until the
  room is live. A poll is intercepted, its answer held until after a note is
  submitted, and the REPAIR poll held too so the assertion is not racing the
  next answer. Three witnesses guard it against passing vacuously. Removing the
  guard fails it 3 runs out of 3; restoring it passes 3 out of 3, where the
  defect used to surface about once a day and only deep inside a long batch.
- **Both lessons from the failed attempt were load-bearing.** A route must be
  installed on the CONTEXT and catch a poll that STARTS after it, because a
  parked poll runs for 25 seconds and is not intercepted retroactively — so the
  room is nudged once to retire the poll already in flight, and the check then
  waits for evidence it is holding one. And the disappearance repairs itself,
  since the next poll answers at a newer revision and puts the note back — which
  is why the repair poll is held at the route rather than sampled against.

**Making the client trust that revision exposed a second defect underneath, and
it was already there.** The store's revision was a field on the class and not
part of the persisted state, so a service restarted on its own state file came
back at zero while every client carried on holding the number it had. That is a
client asking `since=57` of a service at revision 3: the poll parks for its full
25 seconds and answers `changed: false`, over and over, while the room fills up.
**A room that goes quiet with nothing on screen saying so**, which is the
failure this layer is least able to notice. It did not need the new guard to
exist — the long-poll cursor alone was enough — but the guard would have
extended it to the repair path, because a reopened room reads at revision 3 too.

The revision is persisted now, optional in the state file so one written before
it loads and starts from zero exactly as today, and monotonic from then on.
`notes-layer.mjs` checks it by doing what a client does rather than by reading
the number back: a poll asked with the `since` it was still holding across the
restart, which must still wake. Removing the field again turns both red, and the
second red is the one that matters — "a state file survives a restart" stays
green throughout, because every note and every token does come back. What does
not is the ability to be told about the next one.

**What is deliberately NOT guarded is a state file restored from a backup**,
which rewinds the counter under clients holding a higher one. A client with a
stale `since` is broken there with or without the persisted field, the repair is
a reload either way, and inventing an epoch to detect it would put a number in
every reply for a case nobody here has met. `notes/README.md` records it.

The rest are decisions, and each is recorded with what it would cost to answer.

| Item | Blocked on | Where it is written up |
|---|---|---|
| Republish the npm packages | **Credentials only** — everything else is done; one command | `agent-sdk/README.md`, `mcp-server/README.md`, `scripts/publish-packages.sh` |
| Android and iOS builds | **Upstream, not us** — a 0.7-capable plugin exists, but it is cleanroom work awaiting darksoil's permission to use the name, not a licence to their code; iOS has no official support though two people have it working | §9 below, `INSTALL.md` |
| ~~Who may remove a member from a notes room~~ | **Decided and built** — a removal is a note in the room | `notes/README.md` |
| ~~The `notes-ui` intermittency~~ | **Done** — the written hypothesis was right; cause fixed and forced into a check | §9 above, `scripts/live-verify/notes-live.mjs` header |
| ~~The `real-gossip` discovery flake~~ | **Ruled out as discovery** — the counts answered on the third occurrence; see the row below | §9 below |
| ~~The `real-gossip` forward-leg intermittency~~ | **Done** — cause found in the substrate, and the check split into a gating convergence budget and a warned-about prompt-publish budget | §9 below, `scripts/live-verify/real-gossip.mjs` header |
| Whether an exhausted gossip burst allowance should gate | **One occurrence** — it is the substrate rate-limiting as designed, but the evidence is a single run and that is what this section has twice been wrong to act on | §9 below |
| Pre-registration (commit–reveal) | **A stated need** — nobody has asked | §9 item below |
| Surfacing the last coordinator functions | **A new argument** — not a queue position | §9 item below |
| ~~The `notes-layer` X-Forwarded-For intermittency~~ | **Done** — the recurrence came, and named a real defect underneath | §9 below, `notes/README.md` |
| ~~The `notes-live` `joinAs` intermittency~~ | **Done** — the diagnostic named it on its third occurrence; cause fixed | §9 below, `scripts/live-verify/notes-live.mjs` header |
| ~~The `hud-layer` typing intermittency~~ | **Done** — the draft fix was half of it; the caret was the other half | §9 below, `mobile-ui/README.md` |
| ~~Protocol versioning~~ | **Done** — declared, enforced, and live-verified | `SPEC.md` §11.1–§11.2, §9 below |
| Migration across a fork | **Decided, not built** — provenance is in-protocol, on the correlative-witness pattern `FederationRecord` already establishes; the entry type waits for the migration tooling so one fork carries both | `SPEC.md` §11.3 |
| **Sybil resistance** | **Nothing — it is an accepted ceiling**, not unfinished work | §2.3, `SPEC.md` §7 |
| ~~Retrying the binary download in CI~~ | **Done** — `scripts/ci/install-holochain.sh` | §9, this section |

**The one with real outside impact was the npm republish, and it happened on
2026-09-12.** **`0.3.0` of both packages is on the registry and is `latest`, as of
2026-11-02** — `0.1.2` then, through `0.1.3`, `0.1.4`, `0.1.5`, the `0.2.x` line,
and now this one. **Verified from the registry rather than from the tarball that
was uploaded:** installed BY VERSION into an empty project outside this checkout,
the lockfile confirming
`resolved: https://registry.npmjs.org/@stateofintent/agent-sdk/-/agent-sdk-0.3.0.tgz`
— the SDK connects, authorizes signing, writes a claim a real conductor accepts
and reads it back, and `unseenBy` and `unseenByAssessment` both answer from that
conductor rather than merely existing on the object; the MCP server advertises
its **twenty-three** tools, declares `record_what_i_read` on `critique_claim`
where an agent can actually reach it, and answers a call that reaches the same
conductor. That is the install a stranger gets, and it works.

**THE PUBLISH SPLIT IN HALF ONCE, AND THE SCRIPT'S REFUSAL IS WHY THAT WAS
HARMLESS.** `agent-sdk@0.3.0` uploaded, npm replied *"Your package is being
processed and may take a few minutes to become available"*, and the script's
*wait until resolvable* loop — ten attempts, six seconds apart — expired first.
It then **refused to publish `mcp-server`**, because an `mcp-server` whose
`^0.3.0` cannot resolve hands its first installer the SDK version being
replaced. Re-running skipped the published half (*"ALREADY PUBLISHED —
skipping"*) and finished the other, which is exactly the resumability that
ordering was built for. **The sixty-second ceiling is tuned shorter than the
registry's own stated behaviour**, so hitting it is indistinguishable from a
real failure on first read and costs a second round of 2FA; worth raising.

**What was wrong with `0.1.1`, kept because the shape of it is the lesson.** The
published SDK predated the `@holochain/client` 0.21 upgrade, matched no cell,
authorized no signing credentials, and failed every zome call.
`scripts/check-packages.mjs` was green on it throughout, correctly — it proves a
package publishes, installs and imports, all of which a broken build does
perfectly, because listing tools touches no conductor. The defect lived past the
point where a package stops being a package and starts making zome calls.
**`0.1.1` is still on the registry** and still broken; what changed is that
nobody resolves it any more, since `latest` moved and `mcp-server` requires
`^0.1.2`.

**Three things were missing before that publish could be trusted, and only one
of them was credentials:**

- **A check that would have caught it.**
  `scripts/live-verify/published-packages.mjs` packs both packages, installs them
  into an empty project with a *fresh* dependency resolution, and writes a claim
  to a real conductor **from that install** — then reads it back, and calls an MCP
  tool that reaches the conductor rather than one that lists tools. It is
  deliberately neither `check-packages` (which proves the tarball imports) nor
  `agent-sdk`/`mcp-server` (which drive *this tree's* build through *this tree's*
  lockfile). What a stranger installs resolves its own dependency tree, and that
  difference is exactly where 0.1.1 lives. It runs in `conductor.yml`, and it has
  been watched failing: pointing the installed copy at a cell that does not exist
  leaves every packaging check green and turns the first conductor call red,
  which is the whole shape of the bug.
- **The bump.** Both packages are at `0.1.2` in this tree, and `mcp-server`'s
  dependency range was tightened from `^0.1.1` to `^0.1.2` — otherwise an
  installer could resolve the very SDK version being replaced.
- **A publish that cannot be done carelessly.** `scripts/publish-packages.sh`
  refuses on a dirty tree, on a version already on the registry, on an
  `mcp-server` range that does not name the SDK version being published, and
  without `npm whoami`. It runs the packaging checks and the live check, then
  publishes `agent-sdk` first and waits until the registry can actually serve it
  before publishing `mcp-server` — because otherwise the first person to install
  `mcp-server` resolves the broken SDK. It is a dry run unless given `--publish`.

**That command has now been run**, by somebody with publish rights on the
`@stateofintent` scope, and it found two things about itself in the process —
both fixed, both recorded in the script's own header. It could not answer the
one-time password npm demands of a 2FA account, and it discovered that only
after every check had passed rather than in preflight; and it treated an
already-published version as a hard failure, which made the one state its own
ordering exists to pass through safely — the SDK published and `mcp-server` not
— impossible to resume from without the hand-typed `npm publish` that shipped
`0.1.1` in the first place.

**What remains is the tags.** `agent-sdk-v0.1.2` and `mcp-server-v0.1.2` on the
commit the tarballs were built from, so a published package maps to something
checkoutable.

**A room can now ask somebody to leave, and that was the item most worth
closing** — not because it was the largest, but because three documents in this
repository described it as working. They said an assistant could be stopped by
"revoking the link or removing the member", and **neither half was true**: an
invite is consulted only at join time, so revoking one stops the *next* arrival
and does nothing about anyone already inside, and the `NotesStore.removeMember`
those documents named as existing-but-unexposed **did not exist at all**. The
store had `leave`, which is somebody removing themselves. A claim repeated in
three places for long enough reads as verified, which is how this one survived
being written down twice more.

**The decision was the blocker, not the code, and the shape chosen is that a
removal is a note in the room.** No owner and no admin: any member may ask any
member to leave, which is the same answer this layer already gives for
rewriting and deleting anybody's note. What keeps that from being a hole is not
a permission but the record — attributed, in the room, readable by everyone it
happened to. Four consequences are load-bearing, and each is checked:

- **The record is the one note nobody may rewrite or delete.** A real exception
  to this layer's "anyone may edit anything", and the entire argument for the
  shape: an account any of the people involved can quietly erase is not an
  account.
- **The token dies immediately**, because the member row is gone and
  `authenticate` looks tokens up in it. `assistant-main.ts` already stops on a
  401 rather than retrying, which is what makes stopping an assistant work the
  moment the route exists.
- **The door they came through closes**, because an invite checked only at join
  time is a way back in for the person holding it — which is everybody who was
  just removed. The cost is deliberate: anybody else holding that link is
  stopped too, and the room can mint another.
- **An AI member may not remove anybody.** The one asymmetry, and it is about
  kind rather than rank: an agent is a full member, meets the same ceilings,
  and may write, rewrite and delete any note — it does not decide who is in the
  room.

What is deliberately NOT built is a way to stop somebody holding a *different*
live invite from walking back in. This is the soft layer, the door is a link
anybody inside can mint, and a re-entry is visible to everyone in the room.
`notes/README.md` carries the full reasoning; `notes-layer.mjs` holds all of it,
and was watched failing against the service as it stood — exactly the nine
removal checks red, every other check in the file green.

**The other two are deliberately parked, and each records why.** Pre-registration
would be actively harmful built carelessly — the naive commit–reveal is gameable
by selective revelation, which launders HARKing rather than reducing it, so it
needs the denominator (a reveal deadline, the expired count readable beside the
revealed) before it needs code. Member removal is a question about how a room
governs itself, not a detail to settle inside a client fix. And the surfacing
count is not a queue: every function still without a screen has a reason that
survived inspection, so the next one needs an argument of its own.

**Protocol versioning is the one with a deadline, and it is cheap only while
nobody is running this.** Changing the integrity zome changes the DNA hash, so a
fixed conductor is a *different network* from a pre-fix one, and Holochain offers
no in-place migration across that boundary. There is no protocol-wide version
number, no feature negotiation, and no migration path defined — a genuinely
breaking change, such as a new required field on an existing entry type, is
currently just a commit with no compatibility story for DHT data written under
the old shape. With no deployed network that costs nothing. The moment anyone is
running this it costs everything, and the option to design it calmly is gone.
`SPEC.md` §11 names it as a real, open gap; the changelog attaches a worked
example. Related and smaller: nothing automatically keeps `SPEC.md` in sync with
`dna/` beyond the function-list check in `scripts/check-spec-drift.mjs`, so it
remains a manually maintained snapshot of the commit named at its top.

`SPEC.md` §11.1 now works out what the substrate actually permits, and the answer
narrows this decision sharply. **The usual versioning toolkit does not apply
here.** A Holochain network *is* its integrity zome — the DNA hash is computed
over the integrity manifest, and only peers sharing that hash share a DHT — so a
network always runs exactly one version, by construction. There is no version
skew between validating peers, which means a per-entry version discriminant
enables no coexistence, feature negotiation has nothing to negotiate, and
permissive "accept unknown fields" validation buys no compatibility while costing
the exhaustive validation §5 and §7 depend on. The corollary that surprises
people: **there is no additive, backward-compatible entry change on this
substrate.** Adding an `Option<T>` field forks the network exactly as violently
as deleting a required one, because both edit the integrity zome. The one class
that really is free is coordinator-only changes, which are hot-swappable via the
admin `update_coordinators` call and are not protocol changes at all.

So the open question is not "how do two versions interoperate" — they cannot. It
is **what happens at a fork**: how a network says which protocol it is running,
and what carries across when a new one replaces it. Three shapes, costed:

| Shape | What it is | Cost | What it buys |
|---|---|---|---|
| **A — Name the fork, build nothing** | Document that every integrity change is a new network, and that migration is out of scope | Nothing now | Honesty, and no speculative machinery. Every future change is a migration nobody has tooling for |
| **B — A version in `properties`, plus a migration contract** | Put a protocol version in the DNA's `properties` (currently `~`), so it is in the hash and readable from validation via `dna_info()`; define what an export/re-publish across a fork must preserve | One field now — but it **changes the DNA hash**, invalidating the shipped `.happ`/`.webhapp` and any existing sandbox state. Migration tooling later | A network that can state its own version, and a defined answer to "what carries across". The export half is largely built already — N4L export and the gateway's JSON-LD both walk the same data |
| **C — Per-entry version discriminant** | A `v: u8` on every entry, with validation accepting a listed set | A field on every entry type, forever | **On inspection, almost nothing** — see §11.1. It cannot produce in-network coexistence, because every peer runs the same integrity zome. Recorded so it is not re-proposed as the obvious answer |

**B was chosen and is now shipped.** C is kept in the table because it is what
most people reach for first, including this document's own earlier framing of
the gap — and §11.1 is why it buys nothing.

`dna/dna.yaml` sets `properties.protocol_version: 2`, the integrity zome carries
the same number as `PROTOCOL_VERSION`, and **validation refuses every entry and
every link when the two disagree**, naming both numbers. Absent properties fail
identically, so a DNA that declares no version accepts no protocol data at all —
which is what makes the declaration real rather than decorative. The gate is
scoped to protocol writes and deliberately not to the whole validation callback:
a blanket check also refuses capability grants, leaving a misdeclaring network
unable to answer the very call that would explain it. Refuse the protocol, not
the ability to be questioned. `get_protocol_version` reads back the declared
version, the implemented version, and the DNA hash, on an empty network.

That cost was paid rather than avoided: **setting `properties` changed the DNA
hash**, so the bundle shipped before this is a different network from the one
shipped now. That was the whole "free now, never again" argument, and it is now
spent — a rebuild today instead of an unmigratable fork later.

`scripts/live-verify/protocol-version.mjs` proves the three claims against a
running conductor: the declaration is readable, it is *inside* the identity (two
DNAs differing only in that number pack to different hashes — checked by packing
both, not by citing a doc comment), and a misdeclaring DNA is installed for real
and refuses writes. It has been watched failing in both directions; removing the
gate turns the third section red while the first two stay green, which is the
finding — a version can be readable and in the hash and still be decorative, and
only the third section can tell.

**What is NOT built is migration.** `SPEC.md` §11.3 states the contract instead,
because §11.1's constraints are knowable without the tooling and the hardest one
is already decided: §5.2 binds an entry's author to its action's author, so **no
agent can re-publish another's entries**, and no exemption may be added for
migration without handing everyone a way to forge authorship. Migration across a
fork is therefore necessarily partial and voluntary, entry hashes change, and
anything referencing an entry by hash must be re-resolved. The one open question
left is whether provenance across a fork belongs *in* the protocol as an entry
type or entirely outside it; neither has been chosen and nothing should be built
until one is.

**Sybil resistance is open and is expected to stay open, which is a different
statement from the rest of this table.** It is an accepted architectural ceiling,
not a queued task: global sybil resistance requires a global scarce resource, and
an agent-centric DHT deliberately does not have one. Raising the cost of identity
creation would close it and is refused on principle, because it charges people
for merely existing. What *is* shipped is real and worth not re-deriving: local
containment falls out of the topology (a membrane full of self-attested sybils
has no links from anyone outside it, so the attack creates entries nobody
traverses — for *traversals*; §2.3 records that an index read such as
`get_claims_by_domain` is not one, and is exactly where containment stops), `get_effective_conductance` fades un-reinforced sybil links toward
zero at read time, `AttestationPolicy` lets a *caller* state its own trust policy
without the protocol computing one, and `AttestationGrant` puts a 30-day tenure
bar and a rate limit on the ability to vouch — so a fresh sybil's vouching is
worthless even though the sybil is free to create. What remains untouched is the
cost of creating the identity itself, and that is the ceiling, stated honestly in
§2.3 rather than papered over.

**A second, different browser intermittency turned up while this section was
being written, and is recorded here before it is understood.** `notes-live`
failed twice in CI on the same afternoon — once on an unrelated branch, once on a
documentation-only change that cannot have caused it — both times in `joinAs`,
waiting for `[data-testid="notes-join-name"]` to become visible, after the live
arrival checks above it had already passed. It is **not** the `notes-ui`
intermittency below: that one is a note failing to render after a submit, this
one is a join form failing to appear at all. It also dies as a bare Playwright
`TimeoutError` naming a line number and no check — the exact shape this
directory's README records against `launcher-packaging`'s first regression
report, and the shape `notes-ui` was given a diagnostic to escape.

**`joinAs` has now been given that treatment, before the cause is known**, on
the reasoning that two occurrences in one day is enough to expect a third and a
third saying only "timeout at line 150" teaches nothing. A missing join form has
three unrelated causes that look identical from outside, and the third
occurrence will now name which one it was:

| What the screen shows | What it means |
|---|---|
| the service's refusal, quoted | a revoked, expired or unknown invite — **the screen is working** |
| stuck on "Reading the invite…" | the preview went out and **never came back** — a hung read, not a refusal |
| not the join screen at all | the invite link **never took the browser there**, and the error it *is* showing |

Alongside that it asks the service about the same invite directly, from inside
the failing browser and over the same origin the app itself uses, which splits
"the screen never rendered the form" from "this join was never going to happen".
All three were forced one at a time and watched producing three different
sentences; the harness header records them as injections A, B and C. The
**The intermittency is no longer open, and this is how it was closed.** On its
third occurrence the diagnostic reported that the screen was not on the join
screen at all and was showing *"That does not look like an invite link or
token"*, while the service previewed the same invite fine — which is the whole
answer, and which neither half gives alone. The invite box kept its value only in
its DOM node, and `loadDirectory` re-renders asynchronously whenever the notes
tab is opened, so a load landing between the paste and the click emptied it.
Fixed in `notes-ui.ts`, and the guard now forces that rebuild rather than waiting
to be unlucky, so the injection fails every run instead of once a day.

**Three browser intermittencies turned out to be one defect, and naming it is
worth more than the three fixes.** `render()` rebuilds the DOM wholesale in both
`mobile-ui/src/main.ts` and `mobile-ui/src/notes-ui.ts`, so an input's value
survives a rebuild only if something outside the DOM remembers it — and nothing
did. Any asynchronous load that re-renders when it lands could therefore discard
what somebody had typed, between the keystroke and the button, with no error
anywhere. It hit the browse box (the friction and taxonomy loads), the New Claim
form (publishing into the domain being browsed), and the notes invite box (the
directory load), and it is a defect a person meets as readily as a harness:
paste an invite quickly enough and the app refuses a perfectly good link.

Two things about how it was found are the transferable part:

- **The `joinAs` diagnostic was written before the cause was known, and is what
  found it.** On the third occurrence it reported that the screen was showing
  *"That does not look like an invite link or token"* while the service previewed
  the same invite fine. Neither half alone distinguishes a lost input from a bad
  invite; together they are the whole answer. A diagnostic cannot be added
  retroactively to a failure that has already happened, which is the argument for
  building it before hunting the cause.
- **Every fix converts the intermittency into a deterministic check** by FORCING
  the rebuild — switching tabs, refreshing the directory — rather than waiting to
  be unlucky. The injections now fail on every run where the defect used to
  surface about once a day.

**That fix was half the defect, and `main` went red again within the hour saying
so.** `hud-layer` failed on a documentation-only merge with the draft fix already
in it, and this time the diagnostic written in the same commit did its job: it
reported an *empty domain box* rather than a bare timeout, which rules out the
read and names the screen. Persisting a draft keeps what has already been typed
when the screen rebuilds. **It does not keep the caret.** `render()` destroys the
focused input, focus falls back to `<body>`, and every keystroke after that
lands nowhere at all — no error, no event, and the box still showing the text
typed before the rebuild, so the screen looks fine and simply stops accepting
letters.

**It was reproduced outside this repository, which is what turned a third
occurrence into an answer.** A minimal page carrying only this app's shape — a
wholesale rebuild, a value persisted on `oninput` — loses a Playwright `fill()`
in **35 runs out of 300** when the rebuild lands in the few milliseconds the
fill spends between focusing the box and inserting the text: no `input` event
fires anywhere and the value is never written, because text goes to whatever
holds focus and by then that is the body. The same page with the fix below loses
**0 of 300**. A person types one keystroke at a time and loses the same letters,
so this is a defect somebody meets, not a harness artefact — the difference is
that a harness types fast enough to lose the whole domain in one go.

Three changes, and the second and third only became visible once the first was
made:

- **`render()` captures the caret and puts it back**, in `mobile-ui/src/main.ts`.
  Capture and restore happen inside the one synchronous rebuild, so there is no
  window in which a keystroke arrives and finds nothing focused. Focus is
  restored only when it was in a field — a render caused by pressing a button
  leaves the button focused, and dragging the caret back into a box somebody has
  just left would be its own defect.
- **`loadClaims` no longer re-seeds the box when the read was started from it.**
  With the caret kept, the next thing a person loses is the letters typed while
  the read is in flight: the load lands a round trip later and overwrote the
  draft with the domain it had been asked for. A read started anywhere else —
  publishing into the domain being browsed, following a domain from a card —
  still names its domain in the box, which was the affordance that assignment
  existed for.
- **The notes layer's `rerenderLive` collapses into it.** That function was this
  same capture-and-restore, written when a stranger's note arriving mid-sentence
  was the only way a screen moved by itself. It was never notes-specific: the
  identical rebuild takes the caret out of the Browse tab's domain box, so the
  behaviour now lives in `render()` where it covers every screen, and one
  mechanism does the job two were doing.

**The check is forced rather than waited for, like the three before it.**
`hud-layer` now types a domain, presses Enter, and keeps typing while the read is
in flight — the exact sequence a practitioner performs — then asserts that every
later keystroke reached the box and that the caret is still in it. It carries a
witness against passing vacuously: the live input is marked before the read, and
because a rebuild cannot preserve that mark, a run where the read landed before
the typing began reports itself as proving nothing instead of going green.

**Both halves of that were watched in CI rather than argued for.** Against the
screen with only the draft fix, the section goes red twice — the box holding
`HudLayer1789050644890`, the domain and not one of the eleven characters typed
after it, and the caret gone from the box entirely — while the witness check
stays green and every other check in the file passes. Against the fixed screen
all three pass. The first version of the check went red on the FIXED screen too,
quoting `HudLayer17890Interrupted50340358`: every keystroke had arrived,
contiguously, at character 13, because a click leaves the caret where it lands
and a 390px box shows the middle of a 21-character domain. That was the check
being wrong and the fix being right, and it is recorded in
`scripts/live-verify/hud-layer.mjs`'s negative-evidence block because a check
that asserts where text lands has to say where the caret was first.

**Every field in the app was then audited against the same rule**, since a fix
that depends on a box naming itself is only as good as the naming. Exactly one
failed: the New Claim form's Tags box, which identifies itself through the
`<label>` around it and nothing else. It is named now, and `focusKey` falls back
to the wrapping label, so the next field added without remembering any of this
keeps its caret regardless.

**`real-gossip` failed on `main`'s pull request queue, and the shape of the
failure is worth more than the failure.** It went red on a change that touched
only the notes layer: nodeB did not receive nodeA's claim inside 120 seconds.
Then, seconds later, **the reverse direction arrived in about two** — the same
two conductors, the same DHT, the same run — and the isolated control node
correctly never saw anything at all. So the network was working and the DNA
hashes were right; whatever was missing happened *before* gossip.

That is the "instant-or-never" bimodality this section already records for
`transitive-gossip`, and the reverse leg passing is the sharpest evidence yet
for the standing hypothesis: **the suspect is peer DISCOVERY, not gossip.**
*(On 25 runs the bimodality is in a different variable than this paragraph
assumes: the acquire is not bimodal — 10.1s, 135.4s and a passing 140.4s all
occurred — while nodeD's JOIN is, cleanly, at 5s or under versus 30s or never.
**The discovery hypothesis here survives and is sharpened by that**: a join that
either completes promptly or does not complete is what a discovery step failing
looks like, and it predicted all three failures. See §9's entry on the 25 runs.)* By
the time the second leg ran, the two nodes had found each other. `real-gossip`
connects and publishes immediately, so nothing in it has ever distinguished
"gossip is slow" from "these two had not met yet".

**The next occurrence came almost immediately, and the diagnostic paid for
itself by ruling out the thing it was built to catch.** `real-gossip` went red
again — on a documentation-only pull request, which again cannot have caused it
— and the peer counts it now prints said `nodeA knows of 2 peer(s), nodeB knows
of 2` at publish time. The two conductors had met. The claim then arrived at
nodeB in 6.1 seconds, and every content check on it passed. So discovery was
not the suspect this time, and neither was gossip; without the counts, this
failure would have been filed as another instance of the flake above and the
real defect would have gone on hiding behind that story.

**The defect was in the harness, and it was an assumption stated in the
harness's own header.** Section 5 exists to show that a SECOND, independent
index finds the entry — `get_claims_by_agent` as well as `get_claims_by_domain`
— so that the result is not a quirk of one index. It asked that second index
exactly once, with no window at all, immediately after section 3's poll
returned. On this run that gave the by-agent link about thirteen milliseconds
to arrive.

**The word doing the damage is "independent".** The two are link queries on
DIFFERENT base hashes, so their links gossip to different neighbourhoods and
land separately — which is precisely why section 5 is worth having, and
precisely why it may not assume that the first index arriving means the second
has. They usually land within milliseconds of each other, which is why a
development machine always wins and a loaded runner is where you first lose.
This is the same shape as the `notes-ui` race closed above: a check that is
correct about what it wants to prove and wrong about when the thing it wants is
guaranteed to be there.

**The second index now gets its own bounded wait, on the same budget as the
first**, and prints its arrival time. That is deliberately not "a timeout was
raised": holding one index to 120 seconds and the other to zero was the defect,
so the fix is that neither is held to a laxer standard than the other, and the
number is printed so an index that starts taking sixty seconds shows up as a
figure that moved rather than as a check that still passes. A by-agent link
that never arrives inside the window still fails, and a gap of more than five
seconds between the two raises a warning on the job, because the separation
being real and widening is the thing worth knowing if this ever goes red again.

**It has not been reproduced on a development machine, and is not expected to
be** — that is what the failure says about itself. Three conductors on two
vCPUs is where the two links separate; one machine with the toolchain installed
is where they do not. The claim being made is therefore narrow: the assumption
the old check rested on was false, the log shows it being false, and the new
check no longer rests on it.

**No timeout was raised and no precondition was invented, deliberately.** The
harness now reports how many peers each conductor has heard of, before the
publish and again after a miss — so the next occurrence says which of the two
it was, and the failure carries its own diagnosis. Both counts above one means
they had met and gossip still missed; a count of one on either means that node
was alone on the DHT when it mattered. That is the same rule this changelog
applied to `notes-ui` and to `joinAs`: make it explain itself before hunting the
cause, because a diagnostic cannot be added retroactively to a failure that has
already happened. When the answer is known the fix belongs in
`scripts/network.sh`, which starts the nodes, rather than in the harness that
measures them.

**The next occurrence came, the counts answered, and the answer was no. Peer
discovery is ruled out for it** — which is the first time this intermittency has
had a suspect eliminated rather than added. `real-gossip` went red again on a
pull request that touches a CI script and spec prose and nothing a conductor
runs ([#134](../../pull/134), run `34623781857`, 2026-09-11), and the numbers it
now prints say this:

| Moment | What the run recorded |
|---|---|
| Before the publish | `nodeA knows of 2 peer(s), nodeB knows of 2` |
| After the 120s window closed | the same, `2` and `2` |
| Section 3 | nodeB never saw the claim, for the whole 120s |
| Section 5 | the by-agent index never saw it either, for another 120s |
| Section 8, four minutes later | nodeB publishes, nodeA has it in **0.0s** |
| Section 9's paired control, seconds after that | nodeA publishes, nodeB has it in **2s** |
| nodeC throughout | saw nothing, and answered when asked — controls green |

**So the two conductors had met before the claim was written, and the path that
failed to carry it was carrying claims minutes later.** Seven checks failed, and
a re-run against an identical tree went green. Discovery was the standing
hypothesis and it does not survive this: the counts were taken *before* the
publish precisely so they could not be explained away afterwards. Nor is the
transport broken, because `nodeA → nodeB` worked in 2 seconds later in the same
process. What is left is one op that went undelivered and was not retried, while
everything published after it crossed in seconds.

**What the peer count does not say is now the load-bearing caveat.** It is the
number of agent infos the conductor holds, which is knowledge obtained from the
bootstrap server — not evidence of a live QUIC session, and not evidence that a
gossip round with that peer has ever completed. "They had met" is the strongest
reading it supports. A first publish issued before the first successful gossip
round is consistent with every number above, and that is the narrower suspect
this occurrence leaves behind: not *discovery*, but the gap between knowing of a
peer and having a working session with it.

**The same run exposed a diagnostic that stated the wrong cause, which is worse
than one that says nothing.** Section 5 printed *"the by-domain index had it
after never, so the entry crossed and only this index is missing"* — a sentence
that contradicts itself, on a run where the entry had not crossed at all. It is
read by somebody who has just been handed a red tick and wants the answer, and
it was telling them to look at an index when section 3 had already failed. It
now distinguishes three cases: the entry crossed and one index lagged; the entry
crossed *late*, after the window, which the harness can now watch happen; and
nothing crossed, in which case it says so and points back at section 3.

**And the next occurrence will say which of three stories it is, rather than
leaving it to be worked out by hand a fourth time.** On a section 3 miss the
harness now publishes one more claim — same author, same receiver, its own fresh
domain so it cannot contaminate the later sections — and watches both for 30
seconds:

- **`STRANDED OP`** — the fresh claim crosses, the missed one stays missing. The
  hypothesis above, confirmed: one op lost, network fine. **Seen for real** in
  run `34671351347`.
- **`STRANDED THEN REPAIRED`** — the fresh claim crosses and the missed one
  follows it some seconds later. The live path was working throughout, so a
  second mechanism delivered the old op afterwards. **Seen for real** in run
  `34671043317`, where the gap was twelve seconds; this shape is the reason the
  next two entries exist, because the first version of this list called it
  `LATE PATH` and said the path had "come up".
- **`WINDOW TOO SHORT`** — the missed claim was already there at the probe's
  first poll. Nothing stranded, nothing repaired; section 3 gave up about a
  second early, and the finding is that a crossing took just over the window.
- **`LATE PATH`** — the missed claim turns up no later than the fresh one, so
  they arrived together. Consistent with a path that was down and came up, and
  the fix would be a readiness signal rather than anything about lost ops.
- **`NO PATH YET`** — neither. Nothing is crossing at that moment, and sections
  8 and 9 say whether it recovers.

It is **not a check and cannot turn this job green**, the same rule the peer
counts follow: a job that is intermittently red must not gain a second way to be
red while the evidence for the first is still being gathered. It is not free of
consequence further down, though, and the code says so rather than claiming
purity — it spends 30 seconds before sections 4 and 5 read anything, so an entry
that crosses *during* the probe is one they will now see, turning five reds in
section 4 into five greens. That is the truth improving, not a failure masked:
section 3's red stands either way, and a crossing this harness watched happen
should not be reported as an absence. Section 5 is told about it explicitly for
exactly that reason.

**Five injections, because a diagnostic only ever runs on a red run — a green CI
history says nothing about whether its words are true.** Each was run against
the real network of three conductors, and each produced one of the messages
above: a 100ms gossip window (`LATE PATH`, and section 4 passing on the entry
that arrived during the probe); the same with the second index stubbed out
(section 5's new "crossed late" message, which is the CI run reproduced); nodeB
stubbed blind to both indexes (`NO PATH YET`, and section 5 correctly saying the
entry never crossed — the wrong-cause message gone from the very shape that
produced it); nodeB seeing the probe's domain but never the missed one
(`STRANDED OP`); and nodeB throwing `Websocket closed with code 1006` the moment
the probe asks, which reports and carries on instead of replacing section 3's
diagnosis with a stack trace about the probe. Restored and re-run clean
afterwards: green, with the probe silent. The harness header records all five.

**A fourth intermittency is open, has been seen exactly once, and is recorded
here before it is understood.** `notes-layer`'s check that *"X-Forwarded-For is
ignored unless an operator says something is in front — one header must not reset
a ceiling"* failed once on `main`, and passed on re-run and three times in a row
locally. It matters more than its one occurrence suggests, because of what it
guards: a rate limit that any caller could otherwise reset by sending one header,
which is the failure mode `notes/src/limits.ts` calls the worst kind — a ceiling
that reads as a defence in review and is not one. **A ceiling that fails open
occasionally is worse than one that fails visibly**, so this should not be
re-run away.

The untested hypothesis, written down so the next person does not start from
nothing: the block immediately above it kills a server with `SIGTERM` while a
poll is parked, and the next block starts a new server on the same port with
different environment. If the first request lands before the new server is really
ready, no budget is consumed and the second request returns 200 instead of the
expected 429 — which is exactly the observed shape, and would be load-sensitive,
fitting a CI runner under concurrent load and not a development machine. Unlike
the browser intermittencies this one already reports as a named check rather than
a bare timeout, so there is something to work with on the next occurrence.

**The recurrence came, the hypothesis was wrong in its mechanism and right in
its shape, and underneath it was a real defect.** The second occurrence was on a
pull request that touched nothing but the mobile UI, which is what makes the
next part worth stating: *no budget is consumed* was the correct reading, but
not because a server was unready. **A ceiling keyed on `socket.remoteAddress`
verbatim is keyed on the address FAMILY as much as on the caller.** The same
machine is `::1` over IPv6 and `127.0.0.1` over IPv4 — two keys, two budgets,
one caller — and an IPv4 client on a dual-stack listener arrives as
`::ffff:1.2.3.4`, so a caller even changes key when the *listener* changes. This
harness reached `http://localhost`, which resolves to both, and Node's fetch
picks a family per connection. The check asks a 1-per-hour ceiling to refuse the
**second** create, so a single call landing on the other family made it the first
call again and the refusal never came.

**Proved by hand rather than argued for**: with the ceiling at 1/hour, two
creates over `127.0.0.1` give `200` then `429`, and a third over `[::1]` gives
`200`. After `normaliseAddress`, that third create is `429`.

It is the smaller cousin of the failure the X-Forwarded-For rule exists to
prevent — a ceiling that reads as a defence in review and is opened by a caller
who does nothing cleverer than connect the other way — which is why not
re-running it away was worth the two red ticks it cost. **What is fixed is one
machine being one key; what is not is a caller with a whole IPv6 `/64`**, and
`notes/README.md` records why folding a prefix is a decision about what an
address means here rather than a line of code: a `/64` is one household on some
networks and one customer of a provider on others.

**The `notes-ui` intermittency was caused, and the stale-snapshot race written
up here as "plausible and unproven" is what it was.** The diagnostic is what got
it there: on a miss the harness says whether the SERVICE holds the note, which
splits "the screen did not show it" from "the write never landed", and both
halves of that were watched failing. That split ruled out a refused write, which
is the whole reason the remaining hypothesis could be narrowed to the client and
written down in a form specific enough to act on.

**What closed it was forcing the race rather than waiting for it**, and the load
sensitivity recorded here is exactly why waiting was never going to work — green
8/8 run alone, failing only deep inside a long sequential batch. The check now
lives in `notes-live.mjs`, because holding one answer back while another lands is
something only the harness that owns the long-poll can do. `notes-ui.mjs` keeps
its diagnostic unchanged: it is what would name the process the next unexplained
miss lives in.

**One item here was blocked on nothing at all, and is now done** — see
`scripts/ci/install-holochain.sh`. Every conductor-bound workflow —
`conductor.yml`, `ui.yml` and `network.yml` — began by downloading `hc` and
`holochain` from the `holochain-0.7.0` release with `gh release download`, in
three copies of the same four lines, with no retry. It failed **three separate
ways in a single afternoon**, none of them anything this repository controls:

| Times | Failure | Asset |
|---|---|---|
| 4 | `HTTP 500` from `api.github.com` | `hc-x86_64-unknown-linux-gnu` |
| 1 | `connection reset by peer` from `release-assets.githubusercontent.com` | `holochain-x86_64-unknown-linux-gnu` (54 MB) |

Every one of them passed on re-run against an identical tree, and the same asset
downloaded cleanly from a development machine three times in a row while CI was
failing on it. It is the **first real step** in those jobs, so when it flakes it
takes a whole job with it and produces a red tick that means nothing — which is
the specific thing this repository has twice decided is worth more than a green
one it cannot read.

The three copies are now one script, and the retry in it is deliberately not
just a retry, for the reason this repository already applies to timeouts: one
that hides a *real* outage is the same mistake as a timeout raised to hide a
stall. So three properties carry more weight than the retrying does.

- **It asserts on the binary, not on the exit code.** An attempt succeeds when
  the downloaded file *runs and reports the pinned version*, not when `gh`
  returns 0. A truncated 54 MB asset, an HTML error page written to the output
  path, and a redirect that quietly served a neighbouring release all exit 0
  somewhere and all fail here. This is also what finally makes the version pin
  real rather than decorative.
- **It does not retry a permanent failure.** A missing release, a renamed asset
  or a wrong-but-working version is a real break in this repository's
  assumptions; retrying it four times converts a clear error into a slow,
  confusing one. Those fail on the first attempt.
- **It says how many attempts it made.** A retry that succeeds silently turns a
  degrading dependency into an invisible one. Any download needing more than one
  attempt raises a `::warning::` on the job, naming what the previous attempt
  failed with, so a slow success still reads as something that happened.

The bound is four attempts with a 5s/15s/30s backoff — against jobs that run for
six to twenty-six minutes, so a genuine outage still fails in under a minute
rather than parking a runner. Each path is exercisable locally by stubbing `gh`
on `PATH`; the script takes `DEST`, `INSTALL_ATTEMPTS`, `HOLOCHAIN_TAG` and
`HOLOCHAIN_VERSION` from the environment for exactly that.

#### Smaller items, all of them documentation

None of these is code. They are here because the argument for this section is
that a gap written up somewhere other than a to-do list stays invisible, and
each of these is currently exactly that.

- ~~**§2.3 should say *containment*, not "local sybil resistance".**~~ **Done.**
  §2.3 now says containment, and says why the weaker word is the true one: the
  entries are created successfully and are valid, and what protects the membrane
  is that nobody traverses into the ring — unreachable rather than rejected.
- ~~**§2.3 should be linked to the traversal-versus-index asymmetry.**~~
  **Done, and in four places rather than one**, because the claim was stated at
  four different widths. §2.3 now carries the limit in full ("containment for
  what you traverse to, nothing for what you look up"); §9's currency entry,
  which had been the only passage to say it, now points back at §2.3 for the
  other half; this section's own sybil-resistance summary above no longer reads
  broader than the long form it summarises; and `SPEC.md` §6's "what this is
  not" names containment and its limit instead of sending the reader off to an
  unnamed "local-topology mitigation".
- ~~**A stale "not built yet" note in §9.**~~ **Done, and it was not alone.**
  The entry named the browser client and promotion flow in `mobile-ui/`, the
  in-space AI collaborator, and the Linked Data face as unbuilt; all three had
  shipped, each with its own entry and harness. Fixing it turned up a second
  passage of the same kind in the same section — the changelog's account of the
  `notes-ui` intermittency, which still said the stale-snapshot hypothesis had
  failed its own test and that no fix was being made. Both are corrected in
  place rather than deleted: what they said was true when written, and a
  changelog that silently edits its own past is worse than one that is out of
  date.
- ~~**Nothing keeps `SPEC.md` in sync with `dna/`.**~~ **Partly done, and the
  part that is not done is now stated rather than implied.**
  `scripts/check-spec-drift.mjs` compares the coordinator zome's
  `#[hdk_extern]` functions against §10's tables and fails in both directions;
  it runs first in the no-conductor workflow, because it answers in
  milliseconds and needs nothing built. It found real drift on its first run —
  `attempt_unaccountable_membrane` and `attempt_false_domain_index` were
  callable and absent from §10 — which is now fixed in `SPEC.md` §10.15 rather
  than allowlisted, so the check went green on a correction instead of on an
  exception. **What remains unchecked is most of the document**: §5 and §7 are
  MUST and SHOULD rules about validation, and nothing compares those to
  `validate_*`. That boundary is written into `SPEC.md` §11 and into the
  script's own header, because a name-level check cited as "the spec is
  verified" would be the same overclaim §2.3 was just corrected for.

  **It now also measures the surface count, and gates on it** — the fix for a
  defect this document has paid for three times. The ratio of coordinator
  functions the UI actually calls was hand-derived every time, and went stale
  every time: reported as "12 of 56" for several increments because the metric
  only matched calls whose name sat on the same line as `callZome` and several
  wrap; then left at "37 of 58" in one paragraph while the heading above it had
  drifted back into being correct at "38 of 60"; and most recently a stale
  sentence calling a capability unsurfaced a month after it shipped, which sent a
  session off to build a screen that already existed before anybody caught it.
  Since the check already holds the extern set, counting `callZome` call sites
  under `mobile-ui/src` against it costs nothing and closes the loop: **the
  number in this item's heading is compared against the measured one on every
  push, and a mismatch fails the build.**

  **Two further checks fell out of having both sets, and the second is the one
  worth having.** A `callZome` literal naming something that is not an extern is
  a call to a function that does not exist — a runtime failure on that path, and
  a claim this document used to make by hand ("no call site names a function
  that does not exist"). And if the gated sentence is reworded away, the check
  fails with `SETUP FAILED` rather than passing quietly, because a check that
  goes silent when its subject disappears is precisely how this metric went
  unmeasured for so long. All three failures were watched happening before the
  check was trusted; the injections and what each one proved are recorded in the
  script's own header. **What it still does not do is tell a screen from a token
  call** — `callZome` reach is not evidence a function is well surfaced, and this
  item records a function that had a call site and was still half-surfaced,
  read-only where the write was what mattered. The metric is a floor.

  **The same defect was then found in a third place, and all seven instances of
  it were wrong.** This document cites harnesses by size — "`taxonomy-ui.mjs`,
  seventeen checks" — and that figure does real work: it is how a reader judges
  what a green tick covers without opening the file. Every one was stated by
  hand and none was gated. Measured against real runs on a live conductor,
  **all seven were wrong**: `domain-index` said 14 and ran 22, `write-symmetry`
  12 and ran 11, `taxonomy-ui` 17 and ran 16, `trust-lenses` 28 and ran 27,
  `expertise-ui` 14 and ran 13, `mode-and-constitution` 16 and ran 15,
  `worldline-ui` 17 and ran 18. Every harness **passed** — the defect was
  entirely in the prose, five overstating by one, one understating by one, and
  one short by eight because the harness grew and the sentence did not. Seven
  hand-stated numbers drifted seven ways with nothing watching, which is the
  same story as the surface ratio two paragraphs up, and the same remedy:
  `scripts/check-harness-counts.mjs` now gates them, beside `check-spec-drift`
  in the no-conductor workflow.

  **And the gate was nearly shipped resting on a premise its own data refuted**,
  which is worth recording because it is the failure this repository keeps
  paying for. It counts `check(...)` call sites, which equals the number of
  checks only if none sits in a loop — an assumption, so it was measured across
  all eight cited harnesses. Seven held. **`domain-index` did not:** twelve call
  sites, twenty-two checks, because one site is reused per poisoning attempt
  through a helper and an if/else pair means only one of two fires. It is
  therefore carved out by name, with that reason printed on every run rather
  than skipped silently, and its figure comes from a run. `layout-fits` is the
  same shape from the other side — seven call sites, thirty-nine checks, looping
  over tabs and widths — and is deliberately never cited with a count at all.
  A harness that later moves a check into a loop makes this gate go red, and
  the fix is to exempt it with a reason rather than to adjust the number until
  the gate agrees.
- **A harness may not pin the protocol version a bump will change, and that is
  now gated rather than remembered.** `scripts/check-version-assertions.mjs`,
  added 2026-10-22 to the `no-conductor` job, and it exists because of a
  measurement rather than a worry. `past-cone.mjs` asserted
  `declared_version === 10` — correctly, on the day it was written, since 10 was
  the version its field had just cost. Settlement bumped the network to **11**
  the next day, and the `conductor` job went red at 14:20 and stayed red across
  **three runs for eleven hours**, on a field that was entirely fine, in a file
  nobody had touched (first occurrence: run
  [`39615975688`](../../actions/runs/39615975688)). **The failure reads as a
  defect and is not one**, which is the expensive part: a setup assertion going
  red looks exactly like a rule going red.

  **Nothing that existed could have caught it.** `check-spec-drift` reads the
  specification, `check-harness-counts` counts `check()` call sites,
  `enumerate.mjs` parses the two zomes and `check-workflow-setup-drift` reads
  the workflow — **none of them look at what a harness asserts about its
  environment.** The only thing that runs a harness is the `conductor` job,
  which needs a built hApp and nine minutes, so the signal arrived a day late.
  This answers in milliseconds before anything is installed.

  **The rule, and what it permits.** An equality against a numeric literal is
  the error. What a harness is entitled to assert is that the bump *happened* —
  its field does not exist below that version — and that the two numbers agree:
  `declared_version >= CONE_VERSION`, plus
  `implemented_version === declared_version`. `protocol-version.mjs` is the one
  file that must pin an exact number and it already reads that number out of
  `dna/dna.yaml`, **so there is no exemption list and that is a claim rather
  than an omission**: any site wanting an exact version can do the same, and an
  exemption would only record that somebody did not. It resolves named floor
  constants per file, so `>= CONE_VERSION` is swept rather than skipped, and it
  **checks the floors from the other side too** — a floor above the version
  `dna.yaml` declares is red by construction and invisible until somebody runs
  it.

  **Watched failing three times before it was trusted.** The real 2026-10-21
  defect restored — 1 red, naming the file and line; a floor of 12 against a
  network at 11 — 1 red, *"red by construction"*; and the comparison written
  backwards, `11 === identity.implemented_version` — 1 red, because an operand
  order is not a different rule. It reads JavaScript as text with comments and
  string literals stripped, so a version carried in a variable or built by
  arithmetic is outside its reach: a green run means no site pins a literal in
  the shape that has actually rotted here.
- ~~**Whether the remaining chain-local reads should have global indexes at all.**~~
  **Answered, per function, and `get_membranes` is now indexed** — see the entry
  on `MembraneRegistry` later in this section. This bullet said §10.0 "names the
  question rather than answering it, which is correct — but it is a question
  nobody is tracking", and the not-tracking was the accurate half: the answer
  turned out to be determinable from what the repository already did, and the
  question stayed open because three unlike reads were argued as one class.
  `get_all_constitutions` stays chain-local on its own reasoning, which is now
  stated rather than deferred.
- ~~**`mcp-server` ships no lockfile.**~~ **Done, and the blocker recorded for it
  was wrong in the same way the first reason was.** The first reason — "adding one
  changes what a published install resolves" — is false, since npm never packs a
  lockfile. The replacement said `npm ci` cannot coexist with the
  `npm install --no-save ../agent-sdk` that keeps the SDK local, which is true in
  one order only: run `npm ci` first and the two compose exactly as wanted, with
  the lockfile left byte-identical. Tested rather than argued. See the entry at
  the end of this section.
- **Why a node sometimes joins the DHT and exchanges nothing is unknown, and
  four hypotheses have been falsified.** `transitive-gossip.mjs` now fails with a
  named setup error when it happens — nodeD holding the same DNA hash while
  exchanging nothing with nodeA in either direction — rather than blaming the
  protocol for a failure to relay. The cause is still open. Tested and ruled out
  on 2026-09-12, each by experiment on a real four-node network: a relay identity
  that changes on restart (a restarted nodeB was reachable in ≤0s); generating a
  node into an already-running network (fresh nodeD, ≤10s); the failing
  configuration specifically, nodeB stopped while nodeA writes (≤10s); and
  `database is locked` from `integrate_dht_ops_consumer`, which appears in
  healthy runs too and is routine contention. **The one surviving correlation has
  since been demoted, and this entry was overdue in saying so:** `Accept message
  from wrong peer` appeared in the original sighting and in none of the healthy
  runs of that session — but `transitive-gossip.mjs`'s own setup-failure text
  already records that two *later* measured failures produced **no distinctive
  error at all**, that line included. One sighting in three observed failures is
  not a correlation to reason from, and the harness tells its reader to "expect a
  long tail rather than a broken state". The harness's own comment carries the
  four experiments so nobody repeats them.

  **The upstream report this entry used to point at is closed, and it was closed
  for the other half of itself.** `holochain/kitsune2#638` carried two separate
  things: an error-attribution bug read out of the gossip source, and this
  symptom as a sighting. The first was accepted and fixed — `#639`, *"attribute
  a gossip message from the wrong peer to that peer"*, merged **2026-09-30** —
  and the issue was closed on that merge with "The referenced PR has been
  merged. Closing this". **The symptom half was never addressed**, there is no
  successor issue, and no upstream record of it now exists. Filing two unrelated
  things in one issue is what made that possible, and the lesson is the filing
  shape rather than the outcome.

  **Two pieces of maintainer feedback are worth carrying, since both bear on how
  the next report should look.** The substantive one: the issue was *"too much
  text for such a small fix"*, with a pointer to `kitsune2`'s `AI_POLICY.md`.
  The procedural one is in this repository's own second comment on it — the
  first batch of runs saved conductor logs only when `wrong peer` matched, which
  is exactly why the run that mattered was lost. So a re-filing needs a short
  write-up and a captured log pair, in that order of scarcity.

  **The instrument for the second of those was built, run twice, and settled the
  question against the hypothesis it was built to test.** `peering-rate.mjs`
  archives every trial's conductor logs, and
  `.github/workflows/peering-rate.yml` runs it on a two-vCPU hosted runner — the
  machine slow enough to lose a 15s gossip round, which the development machine
  measured below is not. Dispatch only, asserts nothing, uploads the archive.
  **What it found is below**, and the short version is that there is nothing to
  re-file: the symptom decomposed into `initiate_interval_ms` and an iroh
  transport timeout, neither a kitsune2 gossip defect, so the log pair this
  paragraph was written to go and capture turned out not to document a bug.

  **That log line does now have a mechanism, which is worth writing down even
  though it is no longer the lead.** Read out of `kitsune2_gossip-0.5.0`: gossip
  keeps exactly **one** outgoing round — `initiated_round_state:
  Arc<Mutex<Option<GossipRoundState>>>`, whose doc comment says "we only initiate
  one round at a time, so this is a single value" — while *accepted* rounds get
  `accepted_round_states: Arc<RwLock<HashMap<Url, ...>>>`, keyed per peer. An
  incoming Accept is therefore checked against that single slot, and
  `validate_accept` emits this exact string when `self.session_with_peer !=
  from_peer`. So: initiate with X, lose the round to `round_timeout_ms`, have the
  reaper clear the slot, initiate with Y, and X's late Accept is then rejected as
  coming from the wrong peer. It needs at least two gossip peers, which
  `transitive-gossip`'s four nodes have and a two-node harness does not — which
  is why it showed up here and nowhere else.

  **What that does and does not buy.** It explains the *symptom*, from source,
  and it ties it to the same lost-round cause that `scripts/network.sh` now
  raises `roundTimeoutMs` for. It does **not** explain this entry's actual
  question, because the symptom is absent from two of the three failures anybody
  measured — a mechanism for a clue that mostly is not there cannot be the cause
  of the thing that is. Stated as a prediction instead, at no extra cost: the 60s
  `roundTimeoutMs` should make `Accept message from wrong peer` rarer, since a
  lost round is step one of the sequence. If a node still joins and exchanges
  nothing while that line stays absent, this paragraph is a side-story and the
  open question is untouched — which, on the evidence, is the likelier outcome.

  **The prediction was tested locally and it held, on the one measurement that
  carries information.** `scripts/live-verify/peering-rate.mjs` runs the nodeD
  peering step as a trial on its own clean network, at `roundTimeoutMs` 60000 and
  15000, eight trials each, capped at `transitive-gossip`'s own 330s. The
  per-trial crossings:

  | `roundTimeoutMs` | crossings (s) |
  |---|---|
  | 60000 | 3.0 3.0 3.0 3.0 3.0 3.0 3.0 3.0 |
  | 15000 | **307.5** 3.0 3.0 3.0 3.0 **42.2** 3.0 3.0 |

  **The 307.5s is the result, because of where it lands rather than because it
  is slow.** `min_initiate_interval_ms` is 300,000 — the minimum before a round
  may be initiated with a given peer again — so a crossing at 300s plus 7.5s is
  the predicted shape exactly: the first round lost, no retry permitted for five
  minutes, then a crossing in a few seconds. Nothing else in play predicts a
  delay that lands on that constant. The 60s arm produced no crossing above a
  single poll. **And 307.5s would have been a CI failure on a slightly slower
  machine:** `real-gossip`'s window is 330s, so that run passed with 22s of
  margin, and losing that margin is the surviving `network` failure mode exactly.

  **What it does not support is a rate.** Two slow trials in eight against zero
  in eight is Fisher exact **p = 0.467**; no frequency claim survives that and
  none is made here. The magnitude is the evidence, the count is not. The 42.2s
  is not explained by the 300s model and is left unexplained rather than fitted.

  **This entry first recorded the run as a null result, and the correction is the
  more useful half.** The harness's summary printed "crossed 8, timed out 0,
  **median** 3.0s" for both arms — every figure true, and the median of a
  distribution whose only interesting feature is one long tail is precisely the
  statistic that erases it. It was written up as "16/16, no information in it"
  from that table, with the per-trial lines sitting directly above it. The
  summary now prints the slowest crossing and a count of trials over 10s. The
  pre-registered condition was wrong in the same direction — "if the two arms
  produce the same rate" cannot separate the hypotheses at eight trials an arm,
  and should have been about crossings near 300s, which is what the data carried.

  **And then the strong run happened and refuted it, which is why the paragraphs
  above are left standing rather than edited.** `peering-rate.yml` ran the same
  harness on a two-vCPU hosted runner — the machine the note above says the
  development machine is not — requesting 10 trials an arm. 17 completed before
  the harness hung (bounded since; see its own BOUNDS block):

  | `roundTimeoutMs` | crossings (s) |
  |---|---|
  | 60000 | 135.3 · 63.0 · **none** · 156.2 · 129.3 · **none** · **none** · 63.0 · 63.0 · 63.0 |
  | 15000 | 18.1 · 132.3 · 21.1 · **none** · 135.3 · 132.3 · 0.0 · *(3 lost)* |

  **Nothing lands near 300s.** The 307.5s crossing was the entire basis for the
  `min_initiate_interval_ms` reading, and on the machine that actually loses
  gossip rounds no crossing comes within 20s of 300s. They cluster at 63.0s
  (×4), ~129–135s (×5) and ~18–21s instead. **And the 60s arm is not
  protective**, which was the pre-registered prediction's whole content: 3
  no-crossings in 10, against the 15s arm's 1 in 7. Fisher exact **p = 0.603**,
  so no difference is established in either direction — but the point estimate
  runs *opposite* to the prediction. The round-timeout mechanism is no longer
  the lead, and §5's `roundTimeoutMs: 60000` is now a setting with no measured
  benefit rather than a fix.

  **What separates the trials is whether nodeD ever gossiped at all.** Three of
  the four no-crossings logged `Initiated gossip with` **zero** times; the
  fourth initiated four times and still never crossed. One no-crossing trial
  logged `No agents with overlapping arcs available` **320 times with zero
  initiations** — a conductor up, answering, on the same DNA hash (`sameDht` is
  asserted before the clock starts), repeatedly finding no peer to gossip with.
  That is this entry's question restated as a measurement. It is also what
  `log-census.sh`'s own comment already called "the surviving explanation … the
  one path that logs nothing wrong", so the census was built for exactly this
  and found it.

  **`Accept message from wrong peer`: zero in all 17 trials.** Fifth independent
  confirmation that the demoted marker is absent, and it should stop being
  mentioned as a candidate.

  **One confound, named because it nearly survived.** That arcs figure is a
  *lifetime* count, so a trial that ran the full 330s logs more of it than one
  that crossed in 3s, for reasons unrelated to cause. Only equal-duration trials
  compare; among the four that ran the full cap the counts are 2, 1, 1 and
  **320**. The outlier survives the correction — a general "slow trials log more
  of it" claim does not, and an earlier draft of this paragraph made it.

  **What is still missing is a healthy baseline.** Exactly one trial of 17 came
  in under 10s, so there is almost nothing to compare the slow ones against. The
  harness now archives every trial named for its own crossing time, which fixes
  the collection side; the next run has to actually produce fast trials for the
  comparison to mean anything, and on this runner that is not guaranteed.

  **The three-arm run is the one that answers things, and it starts by retiring
  two findings from the paragraphs above.** Run `37478744160`: 30 trials, arms
  60000/30000/15000 interleaved on one runner, all ten per arm completed, every
  trial archived. The 30000 arm exists because a 15s grid cannot falsify a
  "crossings land just after a multiple of `roundTimeoutMs`" reading — any value
  is within 15s of a multiple of 15 — while a 30s grid can.

  | arm | crossings (s) | never crossed |
  |---|---|---|
  | 60000 | 9.8 · 44.4 · 44.5 · 0.0 · 134.1 · 153.4 · 138.3 · 123.3 | 2 of 10 |
  | 30000 | 131.3 · 126.3 · 3.0 · 137.4 · 137.1 · 3.0 · 0.1 · 3.0 · 132.3 | 1 of 10 |
  | 15000 | 7.6 · 27.1 · 18.1 · 123.3 · 138.4 · 132.3 · 18.1 · 3.0 | 2 of 10 |

  **Retired: the 320-line outlier does not reproduce.** The previous run's
  strongest single datum was one trial logging `No agents with overlapping arcs
  available` 320 times. Across these 30 trials the maximum is **2**. One
  observation, not a signature, and it should not be cited again.

  **Retired: "three of four non-crossings never initiated gossip" was not
  diagnostic.** `Initiated gossip with` = 0 appears just as readily in the
  *fastest* trials — 0.0s, 0.1s, 9.8s — because a claim that arrives immediately
  needs no round initiated to fetch it. The previous run had one control and
  could not see this; this one has eight sub-10s trials and the reading does not
  survive them. That is what controls are for, and it is the second time this
  entry has had to withdraw a pattern drawn without them.

  **Refuted: the cadence reading.** Excess over the nearest multiple of
  `roundTimeoutMs`, per arm: 60000 → 0.0, 3.3, 9.8, 14.1, 18.3, 33.4, 44.4,
  44.5; 30000 → 0.1, 3.0, 3.0, 3.0, 6.3, 11.3, 12.3, 17.1, 17.4. The 30s band is
  filled, not bunched at its start, and 44.4/44.5 sit mid-band under any reading.
  Killed by the arm added to kill it.

  **Confirmed, now decisively: `roundTimeoutMs` is not the variable.** 2 of 10,
  1 of 10, 2 of 10 across a 4× range of the setting, interleaved so arm and
  machine-fatigue are no longer the same variable. §5's `roundTimeoutMs: 60000`
  has no measured benefit and should be understood as a setting nobody has shown
  to help.

  **What is real: an arm-independent band at ~123–153s holding 12 of 25
  crossings**, contributed to about equally by all three arms (4, 5, 3), with the
  rest split between a fast mode under 10s (eight trials) and a thin middle
  (five). `partition-rejoin`'s baseline sits inside that band too — 125.3s,
  twice, to the decimal, on a job that never varies the setting. The band is the
  thing to explain and it has nothing to do with gossip round timeouts.

  **And the non-crossings split into two distinct modes**, which is the first
  mechanism-level result this question has produced. Counting nodeD's gossip
  traffic per trial and normalising by duration — the only valid comparison,
  since a 330s trial has more time to log anything than a 3s one:

  | class | n | initiates/100s | messages handled/100s |
  |---|---|---|---|
  | crossed in 123–153s | 12 | 4.17 | 8.15 |
  | never crossed | 5 | 0.73 | 1.03 |

  - **Mode 1, four of five: one initiate, then silence.** nodeD sends exactly one
    `Initiate` and handles zero or one message in the whole 330s. `Starting
    initiate task` is **2 in all thirty trials**, so the task reliably starts —
    and then, in these four, does nothing further for five and a half minutes.
    0.30 initiates/100s against the band's 4.17: a **14×** difference, duration-
    matched.
  - **Mode 2, one of five: rounds complete and move nothing.** Eight full rounds,
    sixteen messages handled, **eight concluding `NoDiff`** — while nodeA held a
    claim nodeD did not have. Gossip worked repeatedly and still transferred
    nothing, which is a different and worse failure than not gossiping.

  **`Accept message from wrong peer`: zero across all 30 trials** — 47 trials
  cumulative with zero, and it should be struck from this entry's candidate list
  rather than merely demoted.

  **Status: reproducible at 5 in 30 on hardware anybody can rent**, which is the
  thing this question has never had. The upstream report was always blocked on
  "a maintainer cannot act on a run nobody can reproduce"; that blocker is gone,
  and the two modes above are what should be filed — not the 320.

  **And then the band stopped being a mystery, from reading the archives and
  kitsune2's own config defaults.** Every one of those 12 band trials contains a
  **single stall of 107–123s with zero transport errors**, and in 8 of 12 the
  activity resumes *inbound* — a peer initiating to nodeD, not nodeD retrying.
  `kitsune2_gossip-0.5.0/src/config.rs`:

  | constant | default |
  |---|---|
  | `initial_initiate_interval_ms` | 1_000 |
  | `initiate_interval_ms` | **120_000** |
  | `initiate_jitter_ms` | 10_000 |
  | `min_initiate_interval_ms` | 300_000 (per peer) |

  A 120s-plus-jitter sleep, minus the trailing accept/terminate lines of the
  burst before it, is a measured gap of ~107–125s. That is the band, exactly.
  It also explains the opening burst at ~1s intervals, and why the band is
  **arm-independent**: not one of those constants is `roundTimeoutMs`. The
  development machine's 307.5s looked like `min_initiate_interval_ms` and was a
  coincidence; the driver is the 120s interval.

  **The fix held for the median and NOT for the tail, and the first write-up of
  this said "the fix held" full stop.** That claim lasted about two hours. The
  post-fix baselines, each captured before a re-run could overwrite it:

  | run | baseline |
  |---|---|
  | #193 (the fix itself) | 10.0s |
  | #195 | 25.1s |
  | #207, first attempt | **195.5s** — failed |
  | #207, re-run | 0.0s |
  | #201, first attempt | **170.4s** — failed |
  | #201, re-run | **900s** — failed, 300s past a 600s window |
  | #201, third attempt | 5.0s |

  **The last three rows are one commit.** 170.4s, then 900s, then 5.0s, from
  identical code — a 180× spread that no code change can explain, which is also
  what rules the v4 fork out as a cause. The slow mode is independent of what is
  being tested, and #207 hitting it at 195.5s with no zome change at all
  confirms that from the other direction.

  **So the fix moved the fast mode and the median dramatically, and the slow
  mode survived it and got worse** — 900s against the 120–125s band the fix was
  built to eliminate. Lowering `initiate_interval_ms` genuinely removed the
  120s-shaped stall, and something else produces a longer one.

  **The distribution was then measured deliberately rather than waited for, and
  it confirms the split.** `peering-rate` already does this job — a fresh
  network per trial, N trials, per-trial crossing times — and its 30-trial run
  predated the fix, so re-running it measures the current configuration with no
  new code. Run `37621098063`, 12 trials, one arm (the three-arm run having
  settled that `roundTimeoutMs` is not the variable):

  ```
  0.0  0.0  0.0  3.0  3.0  18.0  21.0  27.0  27.1  49.9  142.0  NO CROSSING
  ```

  | | pre-fix (30 trials) | post-fix (12 trials) |
  |---|---|---|
  | never crossed | 5 of 30 (17%) | 1 of 12 (8%) |
  | crossings over 120s | 12 of 25, banded 123–153s | 1 of 11, at 142.0s |
  | median crossing | in the 123–153s band | **18.0s** |
  | inside one poll | rare on this runner | **5 of 12** |

  **So the median moved hard and the tail did not disappear.** Five of twelve
  now cross inside a single poll, where the pre-fix run's crossings clustered
  above two minutes — and there is still a 142.0s crossing and still a trial
  that never crossed at all. That is the same conclusion the correction above
  reaches from CI failures, reached independently from a deliberate measurement,
  which is the first time these two routes have agreed about this question.

  **What the run did NOT produce is the archive, and the cause was a bug in this
  harness rather than anything about CI.** The paragraph that stood here blamed
  GitHub for orphaning the job and proposed shorter dispatches as the
  mitigation. Both were wrong, and a four-trial run disproved the mitigation
  within the hour: it finished its trials in five minutes and then hung for
  eighty-seven more.

  **`peering-rate.mjs` never exited.** `connectNode` opens an `AdminWebsocket`
  and an `AppWebsocket` per node per trial and returns neither, so nothing can
  close them; open sockets are live libuv handles, so Node keeps the event loop
  alive after `main()` resolves. Earlier trials escape it because the next trial
  runs `network.sh clean`, which takes those conductors down and lets the client
  sockets error out — but the last trial has no successor, and `stop-node nodeD`
  leaves nodeA, nodeB and nodeC running. Every run therefore ended holding live
  sockets to a live conductor and waited forever.

  **Three runs were lost to it, and the symptom pointed away from the cause the
  whole time.** Every orphaned run printed its complete summary first — trials,
  table, footer. The measurement always finished; the process would not leave.
  That looked exactly like infrastructure losing a runner, which is what it was
  twice written up as, and `timeout-minutes` not firing seemed to confirm it.
  What settled it was a control sitting in the same directory:
  `cross-internet.mjs` uses the same connect pattern and the same client
  library, has never orphaned once, and differs in one relevant respect — its
  `main()` ends with an explicit `process.exit`. `peering-rate.mjs` had one only
  on the error path.

  Fixed with an explicit exit, and the other 43 harnesses were checked for the
  same shape — a harness that connects and has no exit. None of them has it.

  **And with the exit fixed, the census this question has wanted since the
  beginning finally exists.** Run `37648330341`, 12 trials, and — for the first
  time in four attempts — **the archive uploaded**, which is the fix confirmed
  by the one thing it was supposed to enable. Two trials never crossed, so the
  run carries non-crossings and fast controls in the same archive.

  ```
  15.1  18.1  21.1  12.0  NONE  21.1  45.6  11.0  11.1  45.9  18.1  NONE
  ```

  **nodeD's own census splits the twelve into two populations, cleanly:**

  | | population A | population B |
  |---|---|---|
  | `iroh connect timed out` | **0** | **1 each** |
  | `Initiated gossip with` | 3–4 | 0–1 |
  | `NoDiff` rounds | 4–8 | 0–1 |
  | `MultipathNotNegotiated` | 1 | 2–4 |
  | crossings | 12.0, 15.1, 18.1, 18.1, 21.1, 21.1 | 11.0, 11.1, 45.6, 45.9 |
  | never crossed | **0 of 6** | **2 of 6** |

  **Every non-crossing has an iroh connect timeout, and no trial that crossed in
  12–21s has one.** In population B nodeD's own gossip is effectively dead —
  zero or one initiation against three or four, and almost no completed rounds —
  so arrival depends entirely on a peer pushing to it. Four of six got that
  push; two did not, and those are the non-crossings.

  That is a coherent mechanism and it matches the earlier finding that four of
  five non-crossings carried iroh timeouts — but it now has **controls**, which
  that finding did not, and the controls are what make the comparison mean
  anything.

  **The rate is not established and the sample is twelve.** 2 of 6 against 0 of
  6 is Fisher exact **p = 0.45**. The correlation is perfect in one direction,
  which is suggestive and nothing more; this section has twice recorded a
  pattern read off too few controls and had to withdraw it. What is new is not a
  rate but a reproducible instrument: a run that archives every trial and
  survives to upload, so the next twelve extend this table instead of restarting
  the question.

  **A second batch of twelve broke that reading, and produced the strongest
  evidence this question has ever had.** Run `37652304206`, same configuration:
  three non-crossings this time, so five across twenty-four trials (21%). Four
  of the five carry an `iroh connect timed out`, which is the pattern above and
  the same four-of-five split the original 30-trial run showed. **The fifth does
  not, and it is the interesting one.**

  `rt15000-nocrossing-trial04`: **zero transport errors, 60 initiations, 121
  `NoDiff` rounds**, and the entry never arrived in 330 seconds. Every
  explanation that dissolved the earlier `NoDiff` case fails against it:

  | explanation | why it does not apply |
  |---|---|
  | transport failure | `iroh connect timed out` = **0**, `MultipathNotNegotiated` = 1, the same as the fast controls |
  | the initiate interval | **60** initiations across the window — the node was asking constantly |
  | rounds predated the entry | the earlier case's informative rounds were at t+9.4s against a claim created at t+17.0s. Here the rounds run from t+10.0s to **t+342.2s** |
  | gossiping with the wrong peer | peer URLs resolve uniquely across the four logs, and **58 of the `NoDiff` rounds are with nodeA after t+25s** — the node that holds the claim, well past its creation |

  **So: two conductors on one DHT, completing fifty-eight gossip rounds over
  five minutes, agreeing each time that their snapshots were identical, while
  one of them held an entry the other never received.** That is a gossip-level
  result rather than a transport one, and it is the first time this question has
  produced a case that survives all four checks rather than dissolving under the
  third or fourth.

  **One caveat that is not resolved and should not be glossed.** The harness
  confirms `create_claim` returned on nodeA; it does not independently confirm
  that nodeA had *integrated* the op into the shard gossip offers from. Sixty
  rounds over five minutes makes an integration lag implausible, but implausible
  is not checked, and the honest statement is that this is one trial in
  twenty-four with one unverified assumption in it. The instrument now archives
  every trial and survives to upload, so the next batch either reproduces this
  or it does not.

  **It reproduced twice in the next batch, and the fingerprint is tight.** Run
  `37656458850`, same configuration, five non-crossings in twelve — so ten
  across thirty-six trials (28%). Two of the five are the same thing:

  | | initiations | `NoDiff` | rounds with nodeA | post-entry | last round |
  |---|---|---|---|---|---|
  | batch 2, trial 04 | 60 | 121 | 61 | 58 | t+342.2s |
  | batch 3, trial 03 | 58 | 118 | 64 | 62 | t+334.1s |
  | batch 3, trial 06 | 60 | 122 | 65 | 63 | t+336.6s |

  Zero transport errors in all three. **Three occurrences, which is the
  threshold this section has invoked against itself repeatedly** — the nodeD
  question's own counts "answered on the third occurrence", and a single
  occurrence has twice been called not a finding here. This is the third, and
  the signature barely varies: 58–60 initiations, 118–122 completed rounds,
  58–63 of them with the entry-holding node after the entry exists, running to
  within fifteen seconds of the window's end.

  **So the ten non-crossings across thirty-six trials are two distinct faults,
  not one:**

  | | occurrences | signature |
  |---|---|---|
  | transport | 7 of 10 | `iroh connect timed out` ≥ 1, 0–1 initiations, elevated `MultipathNotNegotiated`. nodeD's gossip never starts; arrival depends on being pushed to |
  | **gossip** | **3 of 10** | zero transport errors, ~60 initiations, ~120 rounds all concluding no difference, against the node that holds the entry |

  The second is a protocol-level result and the first is not. Both were hiding
  inside one symptom — "a node joins the DHT and exchanges nothing" — for the
  life of this entry, which is why every single-cause hypothesis tried against
  it got partial support and then collapsed.

  **Four batches, forty-eight trials, and the caveat is weakened but not closed.**

  | batch | trials | never crossed | transport | gossip |
  |---|---|---|---|---|
  | 1 | 12 | 2 | 2 | 0 |
  | 2 | 12 | 3 | 2 | 1 |
  | 3 | 12 | 5 | 3 | 2 |
  | 4 | 12 | 3 | 3 | 0 |
  | | **48** | **13 (27%)** | **10 (77%)** | **3 (23%)** |

  So the `NoDiff` mode is **3 in 48 trials, about 6%** — rare enough that a
  twelve-trial batch misses it more often than not, which batch 4 duly did.

  **Batch 4 ran with the integration check active and found integration
  instantaneous: 0.0s in 12 of 12, including all three non-crossings.** That
  rules integration lag out as a general effect in this harness. It does **not**
  close the specific question, because batch 4 produced no `NoDiff` trial — the
  check was added after batch 3, and the three `NoDiff` cases predate it. So
  "nodeA had integrated the op in those three trials" is now a strong inference
  from twelve consecutive 0.0s measurements plus ~180 completed rounds apiece,
  and still an inference rather than a measurement.

  Stated plainly because the temptation runs the other way: twelve immediate
  integrations do not retroactively measure a trial that ran before the
  instrument existed. Closing it needs a `NoDiff` trial to occur with the check
  active, which at 6% means roughly another two or three batches.

  **Batch 5 closed it on the first attempt, and closing it falsified the
  mechanism this entry had been attributing the mode to.** Run
  [`38024547790`](../../actions/runs/38024547790), twelve trials across the same
  two arms: eleven crossed, **one did not**, and integration was measured at
  0.0s in eleven of twelve — the twelfth being 7.7s on a trial that then crossed
  at 33.1s.

  | batch | trials | never crossed | transport | gossip |
  |---|---|---|---|---|
  | 5 | 12 | 1 | 0 | 1 |
  | | **60** | **14 (23%)** | **10 (71%)** | **4 (29%)** |

  *(The 48-trial totals above are superseded and kept: 13 (27%), transport 10
  (77%), gossip 3 (23%). The `NoDiff` mode is now **4 in 60 trials, about 7%**,
  which is the same figure the 6% was — a batch yielding one is the expected
  outcome, and batch 4 yielding none was equally expected.)*

  **The occurrence is exactly the one the caveat specified.** `rt60000` trial 6:
  no crossing in 330s, **with the integration check active and reporting 0.0s**.
  nodeA demonstrably held its own claim before the clock started, and nodeD never
  saw it. The mode reproduced in full — nodeD exchanged **36 NoDiff rounds with
  nodeA**, 35 of them received, spanning 04:47:51 to 04:53:10, which is the whole
  window. Peer identity was established by set subtraction over the three relay
  URLs appearing across the four conductor logs: each node's own URL is the one
  absent from its own peer list, giving nodeA `41081e`, nodeB `aa096a`,
  nodeD `77653e`.

  **And then the thing that was supposed to be a confirmation was a refutation.
  Not one of those 35 NoDiff messages carried an empty `new_ops`** — every one
  carried 11 to 14 op ids, in 28 distinct sets. So the sentence this entry has
  repeated — ~120 rounds "every one concluding that their snapshots were
  identical, while the entry never arrived" — is **true about the message and
  wrong about the fault**.

  Verified against `kitsune2_gossip` **0.5.0**, the version the runner ran, pinned
  and read rather than inferred from 0.5.2 (`respond/accept.rs`,
  `respond/no_diff.rs` and `respond.rs` are byte-identical across the two, so the
  reading transfers):

  - `respond/accept.rs:111` emits `NoDiff` on `DhtSnapshotNextAction::Identical`,
    logging "Snapshots identical, no diff needed". That part was read correctly.
  - But `accept_response` is built at `respond/accept.rs:86` from
    `retrieve_new_op_ids(&common_arc_set, since: accept.new_since, …)` and
    attached to the message **regardless of the snapshot outcome**. Recent ops
    travel by bookmark, not by DHT diff.
  - And the receiving side — `respond/no_diff.rs` into `respond.rs:173`
    `handle_accept_response` — calls
    `self.fetch.request_ops(op_ids_to_publish_ops(decode_ids(accept_response.new_ops)), from_peer)`.
    Announced ops go onto a **fetch queue**.

  **So identical snapshots are the expected state for an op this recent, and a
  NoDiff round is not a round that exchanged nothing.** This entry had taken a
  normal condition for the defect. nodeA told nodeD about ops in all 35 rounds
  and nodeD never obtained the claim, which moves the suspect off gossip's diff
  and onto the fetch path.

  **The pinned source also offers a sharper candidate than the one being
  replaced, and it stays a candidate.** In `handle_accept_response` the bookmark
  moves first and the fetch is requested second:
  `update_new_ops_bookmark(from_peer, accept_response.updated_new_since)` at
  `respond.rs:181`, then `fetch.request_ops(…)` at `respond.rs:187`. Nothing
  re-offers an op whose bookmark has already advanced, because the next round's
  `retrieve_new_op_ids(since: new_since)` will not include it — a readable path to
  an op being **permanently skipped** rather than merely delayed, which is the
  shape this investigation has been looking for since shape A.

  Two limits keep it a hypothesis, and both are stated because the alternative is
  the move this entry has now had to withdraw twice:

  - `request_ops` returns `K2Result` and is `?`-propagated, so a call that failed
    outright would abort the handler. The gap is a fetch **accepted onto the queue
    and never completed**, which is a different claim and is not evidenced here.
  - nodeA sent **28 distinct** `new_ops` sets across 35 rounds, so ops were
    plainly still being offered. That is not what a bookmark racing permanently
    past everything looks like, and these logs cannot reconcile it: nodeD's
    `fetch` module has no tracing enabled, so the queue is invisible. **Making it
    visible is the next step**, not another batch.

  **The queue is visible now, and its first run disproved the candidate above
  within the hour.** [#223](../../pull/223) put
  `kitsune2_core::factories::core_fetch=debug` on the conductors and counted its
  four lines in the census. Run
  [`38026557039`](../../actions/runs/38026557039) — that pull request's own
  `network` job, a passing one, forward leg 4.0s:

  | | `processing` | `sending` | `response` | `stored` |
  |---|---|---|---|---|
  | real-gossip nodeA | 26 | 26 | 26 | 26 |
  | real-gossip nodeB | **42** | **18** | 18 | 18 |
  | real-gossip nodeC | 0 | 0 | 0 | 0 |
  | partition-rejoin nodeA | 22 | 22 | 22 | 22 |
  | partition-rejoin nodeB | **85** | **60** | 60 | 60 |
  | partition-rejoin nodeC | 0 | 0 | 0 | 0 |

  The instrumentation is sound on its own terms: non-zero on a run that crossed,
  all four counters carried by the census, and nodeC — a different DHT with
  nothing to fetch — at zero across the board, which is the control that makes
  the other rows mean something.

  **And nodeB dequeued 24 and 25 ops it never sent, in a run that passed every
  check.** That is the silent-drop fingerprint the entry above predicted, found
  immediately — and it refutes the hypothesis rather than confirming it. **If a
  dropped op alone caused a non-crossing, this run would have failed.** It
  dropped forty-nine and crossed in four seconds. So the drop is **background**,
  in the same category as `database is locked`: ops are re-announced on a later
  round and fetched then, and the queue losing some is the normal operation of a
  system that expects to be told again.

  Recorded at this length because of how fast it went: the mechanism was proposed
  from a source reading, instrumented, and disproved by the instrument's first
  run. The two limits stated alongside it were the right limits and they were not
  what killed it — what killed it was a passing run doing the thing that was
  supposed to be diagnostic, forty-nine times.

  **So the suspect moves a third time, and this time it is narrower rather than
  merely elsewhere.** Drops are routine and recovery normally follows, so what
  needs explaining is not a lost op but **a lost op that is never recovered** —
  one entry failing to come back across 35 rounds and 319 seconds while the
  machinery around it works. That is a question about what makes a particular op
  ineligible for re-announcement or re-fetch, and it is the first version of this
  question that the logs can now be pointed at.

  **A second thing the table raised — and the next run answered it, so it is
  recorded with the answer rather than as an open question.** In the run above,
  nodeA's chain matched exactly in both harnesses (26/26/26/26 and 22/22/22/22)
  and every drop was nodeB's: 0% on one conductor against ~30% on the other, same
  machine, same seconds, which is not what background contention predicts either.
  That looked like it might be a property of nodeB's role.

  **It is not. The very next run with the filter on dropped nothing at all.** Run
  [`38028080100`](../../actions/runs/38028080100) — forward leg 2.0s, Phase 0
  baseline 0.0s, both harnesses passing — censused nodeB at **35/35/35/35** and
  **40/40/40/40**, nodeA at 26/26/26/26 and 22/22/22/22.

  | run | nodeB dequeued | nodeB sent | dropped |
  |---|---|---|---|
  | [`38026557039`](../../actions/runs/38026557039) | 127 | 78 | **49** |
  | [`38028080100`](../../actions/runs/38028080100) | 75 | 75 | **0** |

  So a drop is **occasional rather than positional** — it is not nodeB's role
  that drops ops, and two runs on near-identical trees differ by 49 of them.
  **(Too strong, and corrected by batch 6 immediately below: which node drops IS
  positional — the fetcher, in twelve of twelve — while the rate varies with how
  much it has to fetch. These three `network.yml` runs are the low-volume end of
  that, not a counterexample to it.)** This
  is written down with both runs because an n=1 asymmetry left standing for a day
  is the exact failure this section is an argument against, and the run that
  settled it arrived within the hour, in the CI of the pull request recording the
  first one.

  *(One small thing the pair does establish: nodeA's counts are identical across
  both runs — 26 in `real-gossip`, 22 in `partition-rejoin`, four times over.
  nodeB's vary (127 and 75). Not interpreted here beyond noting that one side
  looks deterministic and the other does not.)*

  **Batch 6 is the first with the fetch chain live, and it found two
  non-crossings, a 213.5s crossing, and a reason to doubt the cap itself.** Run
  [`38029161000`](../../actions/runs/38029161000) off `6ea451e`:

  | batch | trials | never crossed | transport | gossip |
  |---|---|---|---|---|
  | 6 | 12 | 2 | 0 | 2 |
  | | **72** | **16 (22%)** | **10 (63%)** | **6 (37%)** |

  | arm | crossed | timed out | slowest |
  |---|---|---|---|
  | `rt60000` | 4 | **2** | 24.1s |
  | `rt15000` | 6 | 0 | **213.5s** |

  **nodeD's fetch chain, all twelve trials.** The two zero rows are the control
  the harness's own note asks for — they crossed fastest, so the direct publish
  landed and the queue was never involved:

  | trial | dequeued | sent | dropped | |
  |---|---|---|---|---|
  | `rt15000` 8.0s | 0 | 0 | 0 | queue never used |
  | `rt60000` 10.2s | 0 | 0 | 0 | queue never used |
  | `rt15000` 15.0s | 47 | 18 | 29 | 62% |
  | `rt60000` 15.0s | 47 | 18 | 29 | 62% |
  | `rt15000` 21.1s | 47 | 18 | 29 | 62% |
  | `rt15000` 21.1s | 47 | 27 | 20 | 43% |
  | `rt60000` 24.1s | 47 | 18 | 29 | 62% |
  | `rt60000` 24.1s | 43 | 11 | 32 | **74%, and it crossed** |
  | `rt15000` **213.5s** | 59 | 27 | 32 | 54% |
  | `rt60000` **no crossing** | 37 | 8 | 29 | **78%** |
  | `rt60000` **no crossing** | 27 | 10 | 17 | 63% |

  nodeA was **18/18/18/18 with zero drops in every single trial.**

  **The drop rate does not separate a crossing from a non-crossing, now at n=12
  rather than n=1.** A trial dropping **74%** crossed in 24.1s; one dropping
  **78%** never crossed. That is the entry above confirmed on a second harness
  and an order of magnitude more data, and it closes the question of whether the
  drop is the defect. It is not.

  **But "occasional rather than positional", one entry above, is too strong and
  is corrected here.** That read came from three `network.yml` runs where nodeB
  dropped 49, then 0, then 2. Across these twelve trials the **fetching** node
  drops in **ten of twelve, at 43% to 78%**, while nodeA — the publisher, which
  holds everything and fetches little — drops **nothing, in twelve of twelve**.
  So the accurate statement has three parts, and the earlier one collapsed them:
  **which** node drops is positional (the fetcher, always), the **rate** varies
  with how much it has to fetch, and **neither** predicts the outcome. The
  `network.yml` zero-drop runs are consistent with that — nodeB there is up from
  the start and has little to fetch, where `peering-rate`'s nodeD joins late and
  must fetch a history.

  **And the finding that matters most is the 213.5 seconds.** An op was dropped
  thirty-two times and **still arrived**. So recovery does happen, and it happens
  late — which means a "non-crossing" at the 330s cap is not demonstrably a
  failure to recover. **The cap is 330s and the longest observed recovery is
  213.5s: a factor of 1.5.** A distribution whose tail reaches 213.5s cannot be
  said to end before 330s on this evidence, and the two non-crossings may simply
  be the same tail past the shutter.

  **That reframes the live lead rather than answering it.** The question was "what
  makes one op never recover" and the honest version is now **"do these ops never
  recover, or does the harness stop watching first"** — which is a cheaper
  question: `peering-rate.yml` takes `cap_ms` as a dispatch input, so a batch at
  600s or 900s answers it directly. Worth doing before any more mechanism
  hunting, because every mechanism proposed so far has been for a failure that
  may not exist.

  **One more thing batch 6 broke: integration is no longer always instantaneous.**
  Three of twelve trials measured it at **8.1s, 8.1s and 8.2s**, where batches 4
  and 5 were 0.0s almost throughout. The distribution matters less than what it
  does to the reasoning: §9 has been treating "integration is instantaneous" as
  settled, and it is a property of those batches rather than of the harness. It
  is still not the cause here — one non-crossing had 8.1s integration and the
  other had 0.0s, and the 213.5s crossing had 8.1s — but the figure needs
  measuring per trial rather than assuming, which is exactly why #217 reports it
  per trial.

  **Batch 7 doubled the cap to 600s and answered the question both ways at once.**
  Run [`38031344843`](../../actions/runs/38031344843), `cap_ms=600000`, everything
  else unchanged:

  | arm | crossed | timed out | slowest |
  |---|---|---|---|
  | `rt60000` | **6** | 0 | **424.6s** |
  | `rt15000` | 4 | **2** | 39.1s |

  | batch | trials | never crossed | transport | gossip |
  |---|---|---|---|---|
  | 7 (600s cap) | 12 | 2 | **2** | 0 |
  | | **84** | **18 (21%)** | **12 (67%)** | **6 (33%)** |

  **Part one: the cap was an artefact, for some of them.** Two crossings landed at
  **424.6s** and **360.6s**. Both are past 330s, so both would have been recorded
  as non-crossings in every batch before this one — and the `rt60000` arm went
  **6 for 6** where batch 6 had it 4 of 6, the entire difference being those two
  late arrivals. So a real share of the 18 historical non-crossings were ops that
  recovered after the shutter closed, and the 27%/23%/22% rates in the batches
  above are measuring the window as much as the network.

  **Part two: two trials still failed at 600s, and they are a different fault with
  a single cause.** Both `rt15000` non-crossings have an identical signature on
  nodeD, and it is not NoDiff and not the fetch queue — **the fetch queue and the
  gossip rounds are both at zero, because nodeD never gossiped at all:**

  | nodeD | trial 04 | trial 05 | control (424.6s crossing) |
  |---|---|---|---|
  | `Attempting to initiate gossip with` | 1 | 1 | 76 |
  | `Failed to initiate gossip` | **1** | **1** | 0 |
  | `Initiated gossip with` | **0** | **0** | 76 |
  | `All agents with overlapping arcs are on timeout` | **584** | **584** | 0 |
  | `No agents to gossip with` | **584** | **584** | 0 |
  | `NoDiff` | 0 | 0 | 153 |
  | fetch dequeued / sent | 0 / 0 | 0 / 0 | 71 / 27 |

  **One failed connect ended the run.** nodeD selected a target 3 seconds in,
  attempted its first initiation, and got
  `Failed to initiate gossip: Other { ctx: "iroh connect timed out" }`. For the
  remaining **597 seconds** its initiate loop ran **584 more times** and found
  nobody to gossip with on every one of them — logging
  `All agents with overlapping arcs are on timeout, selecting from all agents`
  and then `No agents to gossip with`, 584 times each. It never attempted a
  second initiation. The claim could not arrive because no round was ever started
  to carry it.

  **So these two belong in the transport column, not the gossip one.** The table
  above classifies them that way and it is a change in kind rather than a
  recount: `iroh connect timed out` is the same transport signature §9 has been
  tracking since shape B, and what is new is the *consequence* — a single
  transport failure at t+3s removing nodeD's only viable target for the rest of
  the run. Every mechanism proposed today assumed rounds were happening and
  something inside them was wrong. In these two trials nothing was happening at
  all.

  **And the code says which filter, with a number attached.** It is the
  unresponsive one, and the marking lasts far longer than either cap. When the
  transport gives up on a peer, `CoreSpace::set_unresponsive`
  (`kitsune2_core-0.5.0/src/factories/core_space.rs:268`) writes the entry with
  its expiry set to **`agent_info.expires_at`** — not a backoff, not an
  interval, the peer's own agent-info lifetime. And agent info is minted with
  `created_at + Duration::from_secs(60 * 20)` (`core_space.rs:498` and `:566`),
  so that expiry is **1200 seconds**.

  `select_next_target` skips unresponsive peers at `initiate.rs:269`, and it does
  so in **both** passes — the overlapping-arc pass and the "selecting from all
  agents" fallback. So:

  | t+3s | nodeD's first initiation fails, `iroh connect timed out` |
  |---|---|
  | immediately | the transport marks nodeA unresponsive, expiring at nodeA's agent-info expiry |
  | for up to 1200s from agent-info creation | `select_next_target` skips nodeA in both passes |
  | consequence | `No agents to gossip with`, 584 times, and no round ever starts |

  **The filter is named by elimination rather than by a log line, because those
  branches are silent.** Every exclusion arm at `initiate.rs:255-277` is a bare
  `continue` with no tracing. What rules the other two out: the agent had a URL
  (it was selected as a target three seconds earlier), and its agent info was
  three seconds old so it had not expired. Unresponsive is what is left, and the
  1200s figure is what makes it fit — both caps are shorter.

  **So "it is a code question, not another batch" was half right, and the half it
  got wrong is the useful half.** A batch *can* test this, and it is the one test
  that discriminates: a cap meaningfully past **1200s** should see these trials
  recover, because the marking will have expired. The paragraph below said
  doubling the cap again was not worth it, written before this reading; a ~1500s
  cap is now the sharpest single experiment available, and it is cheap because it
  only has to run until the two failures either recover or do not.

  **One thing not claimed, and one thing this paragraph got wrong.** 424.6s
  against a 600s cap is a factor of 1.4 — very nearly the 213.5s-against-330s
  ratio that prompted this batch — so 600s is not demonstrably a ceiling either,
  and that still stands. What this paragraph originally went on to say was that
  doubling again was not worth it, "because the two trials that failed here
  failed for a reason that has nothing to do with the cap". **That reasoning was
  right about the cause and wrong about the consequence**: the cause is an
  unresponsive marking that expires at 1200s, so the cap is exactly what decides
  whether those trials recover. Kept as written, with the correction, because the
  error is instructive — "this failure is not about the window" was true of the
  *mechanism* and false of the *observable*, and the two got conflated inside one
  sentence.

  **The arms stopped meaning anything, which is worth saying since they are the
  experiment's own independent variable.** Batch 6 had `rt60000` failing twice
  and `rt15000` clean; batch 7 has exactly the reverse, 6-for-6 against 4-of-6.
  Over the two batches `roundTimeoutMs` predicts neither the failures nor the
  slow crossings, and the harness's own header already says a handful of trials
  per arm cannot establish a rate. These batches are worth running for the
  per-trial evidence they dump, not for the arm comparison they are nominally
  shaped around.

  **Batch 8 raised the cap to 1500s and crossed 12 for 12 — the prediction held
  in direction and failed on its number.** Run
  [`38036069009`](../../actions/runs/38036069009), `cap_ms=1500000`:

  | arm | crossed | timed out | slowest |
  |---|---|---|---|
  | `rt60000` | **6** | 0 | 429.8s |
  | `rt15000` | **6** | 0 | **943.0s** |

  | batch | trials | never crossed |
  |---|---|---|
  | 8 (1500s cap) | 12 | **0** |
  | | **96** | **18 (19%)** |

  **The batch 7 failures were truncated recoveries, and this is the trial that
  shows it finishing.** `rt15000` trial 4 carries the batch 7 signature exactly —
  and then ends differently:

  | nodeD, `rt15000` trial 4 | |
  |---|---|
  | `Attempting to initiate gossip with` | 3 |
  | `Failed to initiate gossip` | 1, at **t+25s** |
  | `No agents to gossip with` | **924** |
  | `All agents with overlapping arcs are on timeout` | 924 |
  | `Initiated gossip with` | **2**, the first at **08:24:48.300** |
  | crossing | **943.0s** |

  One failed initiation, 924 consecutive iterations finding nobody, then two
  rounds and the entry arrives. Batch 7's two non-crossings are the same shape
  stopped at 584 iterations by a 600s shutter. **So the question "do these ops
  never recover" is answered: they recover, and the block has a measured length
  — 926.4 seconds from the failed initiation to the first successful one.**

  **And 926.4s is not the 1200s this section predicted, which refutes the clock
  rather than the mechanism.** The reading was that
  `CoreSpace::set_unresponsive` expires the entry at `agent_info.expires_at`, and
  that agent info is minted `created_at + 60 * 20`. nodeA's conductor started at
  `08:08:43` and nodeD recovered at `08:24:48` — **965.3s later**, roughly 235
  seconds before `created_at + 1200s` could possibly have landed, since the
  network is built fresh per trial and nodeA's info cannot predate its own
  conductor. So whatever released the peer, it was not that expiry elapsing.
  The `set_unresponsive` reading stands as a reading of the code and is **not**
  the explanation of the measurement.

  **The second slow trial is the control that narrows it, and it rules out the
  obvious simplification.** `rt60000` trial 4 also logged exactly one
  `Failed to initiate gossip` — and **zero** `No agents to gossip with`,
  recovering in **1.0 second** with 73 successful initiations over the trial. So
  a failed connect does **not** reliably produce the block: it is necessary and
  nowhere near sufficient, and something about the one case escalated it from a
  one-second stumble to fifteen minutes. That trial's own 429.8s crossing is
  slow for some other reason entirely and is not explained here.

  **And the answer was already in the logs, under the filter that was already on.
  nodeA came back under a different URL.** The second of the two guesses in the
  paragraph this replaces — a republish with a fresh expiry, or a changed URL —
  is the right one, and nodeD's own gossip lines say so without any new module:

  | | time | nodeA's peer URL |
  |---|---|---|
  | `Attempting to initiate gossip with` | `08:08:59` | `…/4c86264ee78a92b7…` |
  | `Failed to initiate gossip` | `08:09:21` | *(same)* |
  | `Initiated gossip with` | `08:24:48` | `…/f61381fd9e416d96…` |

  **So the unresponsive entry is keyed by URL, and what ends the block is the
  peer's URL turning over — not the entry expiring.** `set_unresponsive` stores
  against `agent_info.url` (`core_space.rs:268`), `select_next_target` tests
  `get_unresponsive(url)` (`initiate.rs:269`), and when nodeA re-signs its agent
  info with a new URL (`core_space.rs:490-505`, which mints a fresh
  `created_at`/`expires_at` whenever `current_url` is set) the old entry stops
  matching anything nodeD will try. That is why 926.4s bore no relation to
  1200s: **the expiry never came into it.** The 1200s figure is a real constant
  in the code and was simply the wrong constant for this observable — the third
  reading in this investigation to be right about the code and wrong about the
  measurement.

  **What is left is a smaller and better question: why does the URL turn over at
  ~926s?** That is a transport-level event — a relay reconnection giving nodeA a
  new address — and it is the thing worth instrumenting now, where the old
  phrasing of this paragraph would have instrumented a question that had already
  been answered. `core_bootstrap` and `core_space` carry the agent-info
  publication path and both are silenced by the current filter — and
  **`core_space` does log the successful publish**, which a first pass at this
  paragraph denied. `core_space.rs:703` is
  `tracing::info!("Broadcast new agent info to {} peers", ok)`, at INFO, where
  the base `warn` hides it and the module directive lets it through. So the
  turnover batch 8 had to infer from peer URLs becomes a timestamped line on
  nodeA, and lining those up against nodeD's URL change is the whole remaining
  question rather than an inference from it. The failure and prune lines are the
  surround rather than the substance — and that broadcast line doubles as the
  canary for whether the three modules loaded at all, since every other new
  counter fires only on a failure and the first run with the modules read zero
  on all four, confirming nothing. Still cheaper than a ninth batch: eight have
  now produced distributions rather than mechanism.

  **The arms still predict nothing**, for the third batch running: 6-for-6 and
  6-for-6 here, mirrored failures in batches 6 and 7. `roundTimeoutMs` has not
  separated an outcome in 36 trials.

  **A targeted run was dispatched for the URL lead and did not get its event —
  and ruled something out instead.** Run
  [`38045749074`](../../actions/runs/38045749074), `cap_ms=1500000`, first with
  [#227](../../pull/227)'s publication modules live: **12 for 12 crossed**, and
  **zero `No agents to gossip with` in any trial**. The blocking mode simply did
  not occur, so the broadcast-versus-URL comparison it was dispatched to make had
  nothing to compare. Recorded as a run that did not fire rather than as weak
  support for anything.

  **What it did produce is the *other* slow mode, for the second time, at almost
  exactly the same figure.**

  | run | trial | crossing | failed initiations | `No agents to gossip with` | initiations |
  |---|---|---|---|---|---|
  | [`38036069009`](../../actions/runs/38036069009) | `rt60000` 4 | **429.8s** | 1 | **0** | 73 |
  | [`38045749074`](../../actions/runs/38045749074) | `rt60000` 4 | **424.9s** | 1 | **0** | 73 |

  Two occurrences **4.9 seconds apart**, each with exactly one failed initiation,
  no blocking, and the same 73 successful initiations. §9 called the first one
  "slow for some other reason entirely and is not explained here"; it is now a
  *mode* rather than an oddity, and the repeated ~425s is the most specific
  unexplained number in this section. **n is 2, so nothing is built on it** —
  what would confirm a constant is a third at the same figure, and what would
  kill it is one at 200s or 700s with the same signature.

  **And the new modules earned themselves on a trial they were not dispatched
  for, by ruling out the mechanism that was fresh in mind.** nodeA broadcast new
  agent info three times — `10:49:27` to 0 peers, `10:49:28` to 0 peers,
  `10:49:58` to 1 peer — and the crossing was at roughly `10:57:0x`, **some 430
  seconds after the last broadcast.** So this slow crossing is **not** a URL
  turnover. Without `core_space.rs:703` that would have been a guess; with it, it
  is read off the log.

  **The decisive thing about this mode is that nothing was stalled.** Through those
  425 seconds nodeD ran **73 gossip initiations and 144 `NoDiff` rounds**, and its
  fetch chain was busy from end to end — **61 dequeued, 27 sent, 27 answered, 27
  stored**, with sends and stores spanning `10:50:33` to `10:57:07`, the whole
  trial. Ops were crossing continuously. **The claim was simply last.**

  So this is not an outage of gossip, not an outage of fetch, and not a peer
  exclusion. It is one op waiting out twenty-seven others, which makes the
  question **announcement timing or fetch ordering** — why this op is offered or
  requested after everything else — and that is a different question from every
  one this section has asked so far. Each previous mode was something failing;
  this is everything working and one entry at the back of the queue.

  *(The 34 drops in that trial — 61 dequeued against 27 sent, 56% — are the
  background rate established above and are not offered as an explanation: a
  trial dropping 74% crossed in 24.1s. Noted only so the figure is not read as
  new.)*

  *(One contrast worth a line, unexplained and not pursued:
  `rt15000` trial 6 crossed in 44.8s with the fetch queue at **0/0** — it never
  used the queue at all, where the fast trials that do that cross in under 10s.
  A 44.8s crossing with no fetch activity does not fit either the fast
  direct-publish shape or this 425s one.)*

  **The ~425s mode is solved, from logs already on disk, and it is the claim's own
  op being dropped and not re-offered for six minutes.** No new run: the two
  slow trials recorded above were re-read for the one thing nobody had checked —
  the history of **the specific op that was late**, rather than the aggregate
  counters. Both trials carry an identical five-line trace.

  | | batch 8, 429.8s ([`38036069009`](../../actions/runs/38036069009)) | batch 9, 424.9s ([`38045749074`](../../actions/runs/38045749074)) |
  |---|---|---|
  | claim op | `uhCQkqYTstrwlVvodxCelZTW2…` | `uhCQkOVdHZE9H3rFNehExQdB_…` |
  | dequeued | `08:02:20.027` | `10:50:55.394` |
  | *no* `sending fetch request` | **dropped** | **dropped** |
  | dequeued again | `08:08:21.872` — **+361.8s** | `10:57:03.404` — **+368.0s** |
  | *no* `sending fetch request` | **dropped again** | **dropped again** |
  | dequeued, sent | `08:08:29.167` (+7.3s) | `10:57:07.622` (+4.2s) |
  | stored | `08:08:29.186` (+19ms) | `10:57:07.633` (+11ms) |

  Three dequeues each, the first two silently dropped, the third sent and stored
  within milliseconds. **The entire ~425s is one op being dropped and then not
  offered again for ~365 seconds.** Two occurrences, intervals 6.2 seconds apart.

  **This reconciles the contradiction the fetch instrumentation created.** §9
  established above that the drop rate predicts nothing — a trial dropping 74%
  crossed in 24.1s, one dropping 78% did not cross — and that is still true and
  was still the right conclusion from aggregates. What it missed is that the
  aggregate was the wrong unit. **A trial can drop 74% of ops and cross fast
  because the claim's own op was not among them.** When it *is* among them, the
  trial waits out a re-offer. The per-op history explains what the per-trial rate
  could not, and no rate over a trial will ever recover it.

  **The ~365s is a gossip interval, not a fetch one, and the code says why.**
  `CoreFetchConfig` has exactly one field — `parallel_request_count`, default 2 —
  and **no retry timer at all**. On the unresponsive path the op is *removed*
  from the request set (`core_fetch.rs:346`) rather than deferred. So nothing in
  the fetch module will ever come back to a dropped op: a re-dequeue can only be
  a fresh `request_ops` call, which means gossip announced it again. The fetch
  queue has no memory, and that is the whole of why a drop costs minutes rather
  than milliseconds.

  **Which revives the bookmark reading from [#222](../../pull/222), in a narrower
  and better-evidenced form.** That entry proposed that
  `update_new_ops_bookmark` running *before* `fetch.request_ops`
  (`respond.rs:181` then `:187`) could let an op be skipped permanently, and it
  was set aside when the drop turned out not to cause failures. It does not cause
  failures — and it is exactly what a ~365s delay looks like. The bookmark has
  already advanced past the op, so the cheap `new_ops` path will not re-offer it,
  and recovery has to wait for whatever slower mechanism notices the discrepancy.
  **The hypothesis was wrong about the consequence and right about the
  mechanism**, which is the inverse of the error made about the 1200s expiry.

  **And that correlation has now been done, on the same logs, and it names the two
  paths.** Each dequeue sits milliseconds after a specific received gossip
  message, and the pairing is identical across both trials:

  | | first announce | the one that worked |
  |---|---|---|
  | batch 8 | `NoDiff` at `08:02:20.026` → dequeue **+1.5ms** | `Accept` at `08:08:29.164` → dequeue **+3.8ms** |
  | batch 9 | `NoDiff` at `10:50:55.391` → dequeue **+3.0ms** | `Accept` at `10:57:07.615` → dequeue **+7.0ms** |

  Two different messages, so two different call sites. A received `NoDiff` goes
  through `respond/no_diff.rs` into `handle_accept_response`
  (`respond.rs:187`) — the bookmark path. A received `Accept` goes through
  `respond/accept.rs:52`, which calls `request_ops` directly on
  `accept.new_ops`. **So the op is first offered by one mechanism, dropped, and
  then only ever re-offered by the other.** The bookmark path does not bring it
  back, which is what [#222](../../pull/222)'s reading predicted and what this
  pairing now shows rather than infers.

  **The asymmetry in which side started the round is real, and the explanation
  first built on it was wrong — measured and discarded in the same sitting.**
  Read off the state machine, a node receiving `NoDiff` is the one that
  *accepted* a round (`no_diff.rs` rejects an unsolicited one by checking
  `accepted_round_states`) and a node receiving `Accept` is the one that
  *initiated* (`initiated_round_state`, `initiate.rs:105`), so the op was
  announced to nodeD in a round nodeD did not start and delivered in one it did.
  The tempting next step was that the ~365s is therefore nodeD's initiation
  cadence toward that peer. **It is not, and the logs say so flatly:**

  | nodeD's initiations toward nodeA in the 424.9s trial | |
  |---|---|
  | count | **73** (against 1 toward nodeB) |
  | median gap | **5.5s** |
  | maximum gap | **6.0s** |

  nodeD initiated with the right peer every five or six seconds, without
  interruption, straight through the stall. **So the op sat undelivered across
  roughly sixty rounds with the peer that had it**, and the delay cannot be a
  cadence of anything nodeD does.

  **Which moved the question onto what nodeA puts in those sixty Accepts — and
  that is measurable from the same logs, which a first pass at this paragraph
  wrongly said needed a new instrument.** `new_since` and `updated_new_since` are
  printed in the message structs already. nodeD's bookmark toward nodeA across
  the whole trial took exactly two values:

  | `new_since` nodeD sent to nodeA | occurrences |
  |---|---|
  | `1791629412967360` | 2, at `10:50:34` and `10:50:35` |
  | `1791629434400057` | **71**, from `10:50:40` through `10:57:07` |

  **It advanced once, forty seconds in, and never moved again — including on the
  round that finally delivered the op.** The sixty rounds that omitted the op and
  the one round that carried it were sent with the *same* `new_since`.

  **So the bookmark is not the discriminator, and
  [#222](../../pull/222)'s ordering is finished as an explanation for this
  delay.** `retrieve_new_op_ids(&common_arc_set, since: accept.new_since, …)`
  (`respond/accept.rs:86`) was handed an identical `since` and returned the op
  once, then not for six minutes, then again. Same input, different output: the
  cause is in the other argument or in nodeA's store, not in the bookmark. That
  reading survived two entries on the strength of being mechanically plausible,
  and it is retired here on a measurement rather than on another plausibility.

  **What is left, and it is narrower than anything this section has had.** The
  remaining variable in that call is `common_arc_set`, which `update_storage_arcs`
  moves as snapshots are exchanged — so the candidate is that the op fell outside
  the common arc for those six minutes and came back inside it. **Not
  established**, and the honest statement of its difficulty is that arcs are the
  one input to that call which nothing currently prints.

  **The byte budget is eliminated, and eliminating it exposed that the previous
  entry retired the wrong hypothesis on the wrong test.** Both corrections are
  recorded here because the second is the finding.

  **First, the budget, dead in one grep.** `accept.max_op_data_bytes` is
  **constant at 104,857,600** — 100 MiB — across all 289 occurrences in the
  trial, and `respond/accept.rs`'s own `"Used {}/{} op budget to send {} op ids"`
  line shows actual consumption of **340 to 13,769 bytes**. nodeA's dominant line
  is `Used 3219/104857600 op budget to send 10 op ids`, 136 times. The limit is
  never approached, so `respect_size_limit_for_new_ops` truncation cannot be
  withholding anything. Checked before being written up as a candidate, which is
  the only reason it cost a grep instead of an entry.

  **Second, and this is the correction: the bookmark hypothesis is reinstated,
  with a timestamp.** The entry above retired
  [#222](../../pull/222)'s `update_new_ops_bookmark` ordering on the grounds that
  nodeD's `new_since` was *constant* across the rounds that omitted the op and
  the round that delivered it. **Constancy was the wrong test.** The question is
  not whether the bookmark moved; it is whether the op is **older than** it:

  | | value | wall clock |
  |---|---|---|
  | claim created (t0 = delivery − 424.9s) | — | **≈10:50:02.7Z** |
  | `new_since` nodeD advertised from `10:50:40` | `1791629434400057` | **10:50:34.400Z** |

  **The op is roughly 32 seconds older than the bookmark nodeD was advertising.**
  So `retrieve_new_op_ids(&arc, since: 10:50:34.400, …)` was never going to
  return it — not once in sixty rounds, correctly, because nodeD had told nodeA
  it already held everything up to 10:50:34.4. nodeA was not withholding the op.
  **nodeD had disclaimed it**, at `10:50:40`, while that very op sat in its fetch
  queue waiting to be dropped.

  That is `respond.rs:181` advancing the bookmark before `respond.rs:187`
  requests the fetch — [#222](../../pull/222)'s reading — and the six minutes of
  silence is not a delay in offering the op but the correct behaviour of a peer
  answering the question it was asked.

  **And the "same input, different output" argument that retired it was comparing
  two different tracks.** The first offer arrived on a received `NoDiff` and the
  delivery on a received `Accept`, which the entry above establishes are different
  call sites — and they are also fed by **different `since` values**, built by
  different responders in different messages. Holding one track's `new_since`
  constant and then pointing at the other track's delivery is not a controlled
  comparison, and it read as one. The error is recorded rather than quietly
  fixed because it is the same error this section has made before in a different
  dress: a figure that was genuinely constant, carrying an inference it could not
  support.

  **The batch 8 trial carries the same relation, and shows the before-and-after
  this one could not.** Its t0 is `08:01:19.367Z`, and nodeD advertised three
  distinct bookmarks to nodeA:

  | `new_since` | wall clock | vs t0 | rounds |
  |---|---|---|---|
  | `1791619261876925` | `08:01:01.876Z` | **t0 −17.5s** | 4 |
  | `1791619327008021` | `08:02:07.008Z` | **t0 +47.6s** | **68** |
  | `1791619702882175` | `08:08:22.882Z` | t0 +423.5s | 1 |

  **It begins below the op's timestamp, advances above it, and stays above for
  all 68 rounds of the stall.** That is the disclaimer happening in the record
  rather than reconstructed from a single value, and it is why batch 8 is the
  better of the two traces: batch 9's bookmarks were *both* above its t0
  (+10.3s and +31.7s), so that trial can show the silence but not its onset.
  **n is 2 for the silence.**

  **What it does not explain is the delivery, and the arithmetic says so
  sharply.** In batch 8 nodeD sent its highest bookmark — `t0 +423.5s`, which
  excludes the op by a wide margin — at `08:08:29.138`, received an `Accept`
  26ms later at `.164`, and dequeued the op at `.167`. **So nodeA put the op in
  an `Accept` answering an Initiate whose bookmark disclaimed it.**

  **Both explanations offered for that have now been read in the source, and both
  are false.** `respond/initiate.rs:110` passes
  `Timestamp::from_micros(initiate.new_since)` into `retrieve_new_op_ids` — so
  the Accept's `new_ops` **is** built from the Initiate's bookmark, not from
  something else. And `get_request_new_since` at `:105` — nodeA's own stored
  bookmark for nodeD — feeds only the *outgoing* `new_since` field at `:135`,
  never the retrieval. Nor is a fetch-level retry hiding the third dequeue:
  `core_fetch.rs:195`, inside `request_ops`, is the **only** producer for the
  outgoing queue, so three dequeues are three distinct announcements and the
  queue has no memory, as recorded above.

  **That assumption was mine, it has now been read, and it was wrong — so the
  arithmetic in this entry is measuring the wrong clock.**
  `kitsune2_api-0.5.0/src/op_store.rs:126` documents the predicate exactly:

  > The `start` timestamp is used to retrieve ops by their **`stored_at`**
  > timestamp rather than their **creation** timestamp. This means that the
  > `start` value can be used to page an op store.

  So `new_since` is a **pagination cursor over the serving peer's store**, keyed
  on when *that peer stored* each op — not a statement about what the requester
  possesses, and **not comparable to t0**, which is when the claim was authored.
  Every "the op is ~32 seconds older than the bookmark" comparison above puts a
  creation time next to a `stored_at` cursor.

  **What survives, and it is the structural half.** The ordering
  [#222](../../pull/222) identified is still there in the code and needs no
  arithmetic: `respond.rs:181` records the returned cursor and `:187` then
  requests the fetch, so **the cursor advances whether or not the op is ever
  fetched** — and `retrieve_op_ids_bounded`'s own doc says that returned value
  "should be used as the `start` value for the next call", which is precisely
  what makes an unfetched op unreachable on that track afterwards. The observed
  pattern survives too: cursor low, op announced, op dropped, cursor high for 68
  rounds, silence.

  **What does not survive is the proof.** "The op was older than the bookmark"
  is no longer established — it may well be true, and these logs cannot say,
  because nodeA's `stored_at` for that op is not in them. The same dissolves the
  delivery contradiction: an `Accept` built from a high cursor can legitimately
  carry the op if nodeA's `stored_at` for it is higher still, which an authored
  op's integration path could easily make true.

  **So this entry ends weaker than its middle reads, deliberately.** The
  mechanism is a cursor that advances past unfetched ops — structural, and
  argued from code. The timestamps were the wrong comparison and are retained
  only as the record of how the reading was reached. **Establishing it needs
  nodeA's `stored_at`**, which nothing currently prints and which is the one
  measurement this whole thread has been circling.

  **The clock has a name, and it is Holochain's integration pass.** The entry
  above retracted its arithmetic on finding that `new_since` pages the serving
  peer's store by `stored_at` rather than by creation time. Holochain's
  implementation says what `stored_at` is:
  `holochain_p2p-0.7.0/src/op_store.rs:305` calls it **"the integration
  timestamp"** in its own comment, and the query beneath it is
  `op_ids_since_time_batch(arc_start, arc_end, cursor_t, 500)`.

  **So the value deciding whether a peer offers an op is when that peer
  integrated it** — and on the node that *authored* the claim that is not the
  moment of authoring: `integrate_dht_ops_workflow` is a separate workflow with
  its own `when_integrated = Timestamp::now()`. Every reconstruction in this
  thread used t0, the authoring moment, which is why the arithmetic had to go.

  **Instrumented, with the limit first.** The workflow logs
  `tracing::debug!(?changed, %ops_ps, "ops integrated")` — **a count, never op
  identities** — so the filter now carries
  `holochain::core::workflow::integrate_dht_ops_workflow=debug` and the census
  counts `ops integrated`. That yields, per node, **when each integration pass
  ran and how many ops it took**, and yields nothing about any particular op's
  `stored_at`. `holochain_p2p`'s op store has only `warn!` lines, so no filter
  reaches per-op integration times; that needs Holochain patched.

  **Why a proxy is still the right measurement here.** A `peering-rate` trial is
  a fresh network carrying one claim, so an integration pass at t0 against one at
  t0+423s is exactly the discrimination the ~425s mode needs, and the counts
  bound which pass could have carried the claim.

  **And the honest ceiling on this line of work, recorded before it is reached.**
  This is the **third** instrument added to chase one mode, and its output is a
  proxy rather than the value. If integration-pass timings do not discriminate,
  the next step is patching Holochain to log per-op integration times — a
  different order of effort — and the better move at that point is an upstream
  report built on what is established: that a dropped fetch leaves an op
  unreachable on the track whose cursor has advanced past it, which is
  structural and argued from code rather than from any of the timestamps this
  thread has had to withdraw.

  **The integration instrument answered its question on the first run that used
  it, and the answer is the branch that keeps the puzzle open.** Run
  [`38055534977`](../../actions/runs/38055534977), 12 for 12 crossed at the 1500s
  cap, with **both** slow modes present in one batch: `rt60000` trial 4 at
  **929.1s** carrying the blocking signature (1 failed initiation, **894**
  `No agents to gossip with`, zero `NoDiff`), and `rt60000` trial 5 at **415.0s**
  carrying the other one.

  **Trial 5 is the first ~425s instance with no failed initiation at all** — 79
  initiations, zero failures, zero `No agents to gossip with`, 56 dequeued
  against 27 sent. So the failed connect that accompanied both earlier instances
  is **not** part of this mode. It was a coincidence of two samples.

  **What the instrument established, and this is what it was built for.** nodeA's
  integration passes in trial 5 run from `13:49:58` to `13:50:44` and then
  **stop entirely** for the remaining seven minutes. With t0 ≈ `13:50:39.6`
  (delivery minus 415.0s), the pass that logged `changed=11` at `13:50:44.309`
  is the one that took the claim — **roughly 4.7 seconds after it was
  authored.** So integration on the authoring node is **early**, it never moves
  again, and the possibility that this mode is integration lag — which the
  harness's own 0.0s check could not have seen, since it reads the link index
  rather than the DHT op store — is **ruled out.**

  **And the arithmetic then landed on a coincidence worth stating precisely.**
  nodeD advertised exactly **one** cursor to nodeA across the whole trial:
  `1791640244306176`, which is `13:50:44.306176Z`. The claim's integration
  timestamp is recoverable because `ops_ps` is logged alongside `changed`, so the
  pass duration is `changed / ops_ps` and `when_integrated` — captured at
  workflow start, logged at its end — is the log time minus that:

  | pass logged | changed | elapsed | `when_integrated` ≈ |
  |---|---|---|---|
  | `13:50:30.389Z` | 1 | 2.2ms | `13:50:30.387Z` |
  | `13:50:39.395Z` | 6 | 1.7ms | `13:50:39.394Z` |
  | **`13:50:44.308Z`** | **11** | **2.8ms** | **`13:50:44.306Z`** |

  **The op's `stored_at` and the cursor nodeD advertises are the same
  millisecond.**

  **Which looked exactly like a boundary race, and is not one.** The obvious
  reading is that an op landing on the cursor falls on the excluded side and is
  stranded — a tidy explanation for a seven-minute silence. **The SQL says
  otherwise.** `holochain_data-0.7.0/src/dht/inner/sync_queries.rs` builds
  `op_ids_since_time_batch` with `ChainOp.when_integrated >= ?` — **inclusive**,
  for both the `ChainOp` and `WarrantOp` arms, ordered `when_integrated ASC`.
  An op whose timestamp equals the cursor is **returned**. Reading that one line
  is the only reason this entry is not a confident write-up of the wrong
  mechanism.

  **So the mode is sharper and still unexplained.** What is now measured: the op
  was integrated early, its timestamp is fixed, it sits at or just after the only
  cursor nodeD ever advertised, and the retrieval predicate includes that
  boundary. **The op was eligible to be offered on every one of those rounds and
  was not delivered for seven minutes.** That is a narrower statement than this
  thread has managed before and it is not an explanation.

  **The blocking mode, meanwhile, is at n=4 and its recovery clusters.** Two
  trials hit the 600s cap in batch 7, one recovered at 943.0s in batch 8, and
  this one at 929.1s — the two measured recoveries **14 seconds apart**. Recorded
  because a second figure near 930s is the sort of thing that becomes a constant
  on a third sample, and because this mode has a mechanism already (one failed
  connect, the peer skipped, recovery on a URL turnover) where the 415s mode does
  not.

  **This is where this line of work should stop, and the stopping rule written
  one entry above is the reason.** The instrument discriminated — integration lag
  is out, which is a real result — and the remaining question needs per-op
  retrieval tracing inside Holochain's SQL layer, which means patching Holochain.
  **What is established and worth reporting upstream is the structural half**:
  `respond.rs:181` advances the new-ops cursor before `:187` requests the fetch,
  so a fetch that is dropped — and `core_fetch.rs:346` drops silently, with no
  log line — leaves an op whose re-offer depends on a cursor that has already
  moved. Four timestamp arguments have been built on top of that and withdrawn;
  the code reading has not moved once.

  **The upstream report is drafted, and what it deliberately does not say is the
  part worth recording.** It lives at
  `~/upstream-kitsune2-cursor-before-fetch-draft.md`, beside the withdrawn one,
  and it is **343 words**: one claim, one code path, two verbatim quotes, no
  symptom narrative. All three constraints come from `#638`'s post-mortem
  recorded above — *"too much text for such a small fix"*, and two unrelated
  things in one issue letting the unfixed half die when the other merged.

  **It is filed as a question, not a defect, and that is a judgement rather than
  modesty.** The claim is the ordering alone: `respond.rs:181` advances the
  new-ops bookmark, `:187` then requests the fetch, `core_fetch.rs:346` drops
  silently with no log line, and `CoreFetchConfig` has no retry timer. Asking
  whether that is intended cannot be wrong the way the withdrawn draft was wrong.
  The cost is real and should not be glossed: **a question gets a lower-priority
  answer than a defect report**, and filing it as a defect would require
  demonstrating the stranding, which is the Holochain-patch work the stopping
  rule above declined.

  **The first maintainer question is predictable and the answer is no.** "Have
  you observed this stranding an op?" — the one instance measured to that
  resolution had the op's integration timestamp and the cursor **in the same
  millisecond**, and `holochain_data`'s `op_ids_since_time_batch` compares
  `ChainOp.when_integrated >= ?`, inclusive. So in that instance the op was
  eligible and the ordering did not strand it. The draft never claims otherwise,
  and the sender should know it before posting rather than discover it in a
  reply.

  **And the send is a person's, for a recorded reason.** `kitsune2`'s
  `AI_POLICY.md` names *"having it post directly because it has your
  credentials"* as grounds for closing a contribution, and this account already
  drew that warning on `#638`. The draft carries a defend-these-as-your-own
  checklist, the same disclosure line the previous one used, two optional archive
  directories from run `38055534977`, and a note on what to cut if asked to
  shorten.


  **And this entry's own CI produced a fourth slow baseline, which could not be
  analysed — so the archiving gap is closed in the same change.** The
  `network` job on [#233](../../pull/233) failed with
  `partition-rejoin`'s Phase 0 baseline at **175.4s**, the harness printing
  `THE 175.4s IS THE FINDING, not this cap` and reporting the divergence
  assertion INCONCLUSIVE, exactly as the 426.0s occurrence did at the top of
  this section. The poll trace is unambiguous — zero at t+170s, one at t+175s.

  **175.4s is also the second crossing near 176s**, after the `real-gossip`
  forward leg of 176.8s recorded further up, on a different harness. Two figures
  1.4 seconds apart, and no claim built on them: this section has a ~425s pair
  and a ~930s pair already, and a third coincidence is a reason to keep counting
  rather than to start explaining.

  **What could not be done is the thing that worked all day on `peering-rate`.**
  The claim op's fetch history — dequeued, dropped, re-offered — is how the ~425s
  mode was characterised, and it needs the conductor logs. `network.yml` had no
  artifact: it tailed **100 lines per log, on failure only**, and because each
  harness step cleans `/tmp/epi-net` first, those tails describe the last
  harness alone. Of the fetch entries that mattered, **25 survived**.

  **Failure-only archiving would not have been enough either, and that is the
  part worth stating.** The most informative `network.yml` runs today were
  **green**: the 176.8s forward leg and the 50.1s baseline both passed, inside
  their windows, and both are unrecoverable. §9 already records this mistake in
  an earlier dress — the first flake batch saved conductor logs only when
  `wrong peer` matched, *"which is exactly why the run that mattered was lost"*.
  So `network.yml` now archives both harnesses' logs **on every run, pass or
  fail**, at 14 days' retention.

  **Which means this occurrence is recorded as a sighting and not as evidence**,
  and the next one will be analysable. That asymmetry — a mode with three
  instruments on it and a harness that threw the logs away — is the sort of thing
  that stays invisible until a red run asks for the one file nobody kept.

  **The archive earned itself on its first red run, and what it found corrects
  the drop figures published above.** The `network` job on
  [#234](../../pull/234) ([`38061088387`](../../actions/runs/38061088387))
  failed with `FAIL: nodeB receives nodeA's claim over the network (within
  330s)` — a `real-gossip` non-crossing, not a slow baseline — and this time the
  conductor logs were archived rather than tailed, so the claim could be traced.

  **nodeB was entirely healthy and still never got the entry.** 89 initiations,
  **zero** failed, 179 `NoDiff` rounds, 40 integration passes, 27
  `No agents to gossip with`. Nothing was stalled, refused or excluded.

  **And the op accounting is exact, which is what corrects the earlier figures:**

  | nodeB, distinct op ids | count |
  |---|---|
  | dequeued (`processing outgoing request`) | **44** |
  | sent (`sending fetch request`) | **44** |
  | stored (`processed incoming ops with op ids`) | **44** |
  | dequeued and never sent | **0** |
  | dequeued and never stored | **0** |

  Raw dequeue *events* numbered 70 against 44 sends. **Those 26 extra dequeues
  are re-announcements of ops nodeB had already acquired**, which
  `core_fetch.rs` correctly skips because the request is no longer in its state
  map. Not one distinct op was lost.

  **So `processing outgoing request` minus `sending fetch request` is not a drop
  count, and the 43%–78% "drop rates" recorded above are not drop rates.** That
  difference conflates two unrelated things: an op removed for an unresponsive
  peer at `core_fetch.rs:346`, and an op correctly skipped because it is already
  held. In this run it is **100% the latter**. The figures stand as a record of
  what was computed and should not be read as ops lost.

  **What survives, and is in fact strengthened.** The conclusion drawn from those
  rates was that they predict nothing — 74% "dropped" and crossed in 24.1s, 78%
  and never crossed. If they are not drop rates at all then they certainly
  predict nothing, and the argument is better than its evidence was. The ~425s
  trace also stands on its own terms: there the claim op's two no-send dequeues
  happened while the op was **not yet held**, so for that op they were genuine
  non-sends rather than skips, which is the one case where the distinction was
  checked per-op rather than in aggregate.

  **And the new mode is an announcement failure, not a fetch one.** Every op
  nodeB was ever told about, it fetched and stored. The claim op is **absent
  from the dequeue set entirely** — so across 330 seconds, 89 gossip rounds and
  179 `NoDiff` messages with a healthy peer, nodeA never offered it. That is
  upstream of everything this section has instrumented, and it is the first
  `network.yml` non-crossing anyone has been able to say that about.





  **So the account is half closed, and the halves should not be run together.**
  The six minutes of silence is explained at n=2: nodeD disclaimed the op and
  nodeA correctly withheld it. The delivery is **not** explained, and the
  obvious-looking story — "the bookmark eventually let it through" — is the one
  thing these timestamps rule out.


  **Still n=2, and one thing in the trace remains unaccounted for.** The middle
  dequeue — `08:08:21.872` and `10:57:03.404` — has no received message within a
  second of it in either trial, where the other two couple within 7ms. Both were
  dropped, so neither mattered to the outcome, and neither is explained. Recorded
  rather than smoothed over: a trace with three dequeues and two explanations is
  not a trace with three explanations.






  **Superseded by batch 5, and kept because the reasoning it records is what the
  batch was run to settle.** The integration caveat below was "the only thing
  between this and an upstream report" when written; it is now closed, and what
  stands between this and an upstream report is the fetch queue being invisible
  rather than the integration premise being unmeasured.

  **The integration caveat still stands and is now the only thing between this
  and an upstream report.** The harness confirms `create_claim` returned on
  nodeA; it does not confirm nodeA integrated the op into the shard gossip
  offers from. Across three trials and roughly 180 completed rounds spanning
  five minutes each, an integration lag is not a credible explanation — but it
  is still an assumption rather than a measurement, and closing it means having
  nodeA read its own claim back before the clock starts.

  **It also points away from gossip and towards transport.** `iroh connect timed
  out` is a QUIC-layer failure, and `MultipathNotNegotiated` — 2 to 4 occurrences
  in population B against 1 in A — is `noq_proto`, below kitsune2 entirely.
  Neither is something this protocol's validation, friction or arc logic can
  cause or fix.

  **And the "21 runs, no failures" figure was an artefact of this entry's own
  warning.** It was read off `gh run list`, which cannot see a failure that was
  re-run — and this session re-ran four of them. So the headline claim was wrong
  *because of* the hazard documented in the same paragraph: the only numbers
  worth anything here are the ones captured before pressing re-run, which is why
  the table above exists and why it is the first honest measurement of this
  distribution.

  **AND THE RECORDED HISTORY UNDERCOUNTS, BECAUSE RE-RUNNING A FAILED JOB
  OVERWRITES ITS CONCLUSION.** `gh run list` shows two `network` failures in the
  project's history, both from 2026-10-06. That is not the real number: every
  failure that was re-run — #190, #191, #192 and the one below — had its
  conclusion replaced by the re-run's, so the evidence of the failure rate was
  destroyed by the act of remediating it. The honest figures come from what was
  observed at the time, not from the run list, and anyone computing a flake rate
  from GitHub's API here will get a number that is too low by however many times
  somebody pressed re-run. Worth knowing before trusting that endpoint for any
  reliability claim.

  **The one post-fix failure is not either known cause, and that is the open
  thread.** `real-gossip`'s crossing never happened inside 330s, with
  `iroh connect timed out` at **zero** — so not the transport class that
  explained four of five non-crossings — and `Initiated gossip with` at
  **70**. A node that initiated seventy times in 330 seconds and still never
  received the entry rules out "it needed to retry more often", which is exactly
  what the lowered interval bought. It is one occurrence, which by this
  section's own standard is not a finding; the census is instrumented to
  recognise it if it recurs.

  **So the band is not a bug — it is a configured default**, and
  `partition-rejoin`'s three baseline failures today (125.3s, 125.3s, 120.3s)
  were the same default, on a harness that never varies `roundTimeoutMs`.
  `scripts/network.sh` now sets `initiateIntervalMs`, `initiateJitterMs` and
  `minInitiateIntervalMs` for the local test network. All three are needed, not
  just the first: `initiate_interval_ms`'s own doc comment says a low value only
  produces a burst, after which "when it has run out of peers, it will idle for
  a while" — bounded by the 300s per-peer floor, which on a four-node network is
  what actually binds.

  **The non-crossings decompose too, and only one of them is a gossip problem.**
  Counting `iroh connect timed out` per trial: **0 of 12** band trials, 1 of 8
  fast, 4 of 5 middle — and **4 of the 5 non-crossings**, which are precisely
  the four mode-1 trials. Those four are a *transport* failure (`iroh connect
  timed out`, `MultipathNotNegotiated`): gossip never gets a connection, which
  is why it sent one `Initiate` and went quiet. The single mode-2 trial has
  **zero** transport errors and is the only case left where gossip ran
  correctly — eight complete rounds, all concluding `NoDiff` — and was wrong.

  **And then the `NoDiff` trial turned out to be correct behaviour too, which
  removes the last candidate defect.** The paragraph that stood here called it
  "the only case left where gossip ran correctly and was wrong". It is not, and
  the check that settles it is a clock comparison the earlier reading skipped.

  Mapping peer URLs to nodes (each URL appears in exactly two logs — its owner's
  and its partner's — which pins all three uniquely) gives nodeD's partners as
  nodeA and nodeB. Then, against nodeD's own conductor clock:

  | nodeD.log offset | round | the entry existed? |
  |---|---|---|
  | 9.4s | `NoDiff` with **nodeA** | **no** — created at 17.0s |
  | 9.7s | `NoDiff` with **nodeA** | **no** |
  | 136.7s | `NoDiff` with nodeB | yes |
  | 263.9s | `NoDiff` with nodeB | yes |

  **Both rounds with the node that held the entry predate the entry.** They
  correctly reported no difference. After it existed nodeD gossiped only with
  nodeB — and whether *those* `NoDiff`s were right depends on whether nodeB had
  yet received it from nodeA, which nodeD's log cannot say. Nothing here
  demonstrates a wrong answer.

  **Why nodeD never asked nodeA again is the same constants as the band.** It
  initiated with nodeA at 3.5s and 9.5s, so `min_initiate_interval_ms` (300s,
  per peer) barred it until ~309s, and `initiate_interval_ms` put its next
  attempt past the 330s cap. It spent both of its nodeA initiations in the first
  ten seconds, before there was anything to fetch.

  **What that leaves: nothing for upstream.** The question "why does a node join
  the DHT and exchange nothing" was two phenomena wearing one name — the
  initiation constants (the band, and the `NoDiff` trial) and `iroh connect
  timed out` (four of the five non-crossings). Neither is a kitsune2 gossip
  defect. `scripts/network.sh` addresses the first for this repo's test networks
  and `partition-rejoin`'s baseline went from 125.3s to **10.0s** on that change;
  the second is a transport-layer observation, and a 2-vCPU runner on loopback
  is a plausible enough cause that it is not worth filing as a bug either.

  **So this entry closes, and the honest summary of how is that nothing was
  found to be broken.** Four hypotheses were falsified before this session and
  five more during it — the 300s reading, the 320-line outlier, the
  never-initiated reading, the cadence reading, and this `NoDiff` one. Every one
  failed the same way: a pattern read off a run with too few controls, or in
  this case off a log without checking a clock. What the question actually was,
  all along, is a test network running a protocol tuned for the open internet.

- **Cross-internet peer discovery has one measured crossing, after a lifetime of
  having none.** This was recorded for the
  life of the repository as the one thing nobody could check: every verification
  here is one machine, `sandbox.sh` being a single conductor and `network.sh`
  three or four against a bootstrap and iroh relay on 127.0.0.1. Loopback peers
  establish that gossip works and nothing whatever about peer *discovery* across
  NATs through a public rendezvous.

  **What made it testable was noticing that two CI jobs are two machines.**
  GitHub gives each job its own VM with its own address and no network path to
  the other — which is the situation two people installing the `.webhapp` are
  actually in. So `.github/workflows/cross-internet.yml` runs a matrix of two:
  one publishes an entry, the other polls for it, and **the DHT is the only
  channel between them**. They agree on a network seed and a domain by both
  deriving them from `github.run_id`; that is the entire coordination mechanism.

  **The infrastructure is Holochain's own default**, read out of
  `holochain_conductor_api-0.7.0/src/config/conductor.rs` rather than picked:
  bootstrap `https://dev-test-bootstrap2.holochain.org`, relay
  `https://use1-1.relay.n0.iroh-canary.iroh.link./`. A node started by
  `scripts/cross-internet-node.sh` therefore joins by the same path a Launcher
  install would — the path that was never exercised.

  **The seed is a safety requirement, not hygiene, and the script refuses
  without one.** The shipped `.happ` declares no network seed, so every
  installer lands on one shared DHT. Testing on that DHT would write test
  entries into the network real users join, and **Invariant #6 means they could
  never be removed.** A run-unique seed gives a genuine crossing of the public
  internet through public rendezvous infrastructure while writing nothing
  anywhere it cannot be taken back.

  **Two design points exist because the obvious version produces false
  negatives.** Setup takes 8–10 minutes and varies by a couple between runners,
  so both jobs wait until a fixed offset past the run's own `created_at` before
  starting their windows — otherwise a slow publisher and a fast reader miss
  each other and report a discovery failure that never happened. And the
  publisher **holds** for the whole window: Holochain is not a server, so once
  the publishing conductor exits there is no peer holding the entry, and a
  publisher that exited on success would produce exactly the reader-side failure
  being measured.

  **It is an experiment, never a gate**, for the reason `peering-rate` is: it
  depends on two third-party services, and either being down or rate-limiting a
  runner produces the same observable as a protocol fault. A red run is a prompt
  to read the conductor logs, which upload on `always()`.

  **IT RAN TWICE AND CROSSED BOTH TIMES, EACH INSIDE ONE POLL.** Run
  `37564173490`, two jobs:

  | | publisher | reader |
  |---|---|---|
  | DNA hash | `hC0kdkvws+au+3nTMDR8tirf…` | **identical** |
  | agent key | `hCAkZlX7D7U0J+VmQuhjKRy3…` | **different** |
  | | published into `XNet37564173490` at 03:07:03.70 | `t+0s` nothing · **CROSSED in 5.0s** at 03:07:09.14 |

  **"EACH INSIDE ONE POLL" IS THE ACCURATE READING AND THIS SECTION HAD IT
  RIGHT; the summary table under *Before mass adoption* flattened it to "5.0s"
  and that was corrected on 2026-10-21.** The timestamps above bound it without
  any new measurement: published at `03:07:03.70`, nothing at the `t+0s` check,
  present at `03:07:09.14` — so **the true crossing is somewhere in (0.3s,
  5.4s]** and 5.0s is where the second poll happened to land, not where the
  entry arrived. The figure is an upper bound and it **understates** this
  substrate.

  **Worth noting as a pattern rather than a one-off:** the detail site knew the
  resolution and the summary lost it, which is the same failure as the "blocked
  on" column's — a thing read correctly once, then summarised, and the summary
  is what everybody afterwards cites. READINESS §3's 421.1s is the same sampler
  making the opposite error, and all four harnesses that print figures from a
  poll loop now print their resolution beside them.

  All three of the checks this harness prints for exactly this purpose are
  clean: the two hosts reported the **same DNA hash**, so they were genuinely on
  one DHT; **different agent keys**, so it was two nodes rather than one
  conductor finding its own entry; and the bootstrap was answering, with
  `cross-internet-node.sh` confirming the generated config actually named the
  public services rather than silently falling back to localhost. The crossing
  took one poll interval — discovery through
  `dev-test-bootstrap2.holochain.org`, NAT traversal via iroh's canary relay,
  and the gossip of a single entry, all inside five seconds between two machines
  that had never heard of each other.

  **This is the first evidence in this repository's life that any of it works
  off one machine.** Forty-three harnesses preceded it and every one ran on a
  single host.

  **Run `37567632325` repeated it**: crossed on the first poll again, same DNA
  hash on both hosts, different agent keys, both jobs green. Two for two, and
  the aligned-start coordination worked twice rather than having happened to
  line up once — which was the other thing a second run was for.

  **"5.0s" IS THE POLL INTERVAL, NOT A LATENCY, and the first write-up of this
  got that wrong.** `cross-internet.mjs` polls every 5s, and both runs found the
  entry on the first poll after `t+0s`. So the crossing took *somewhere between
  0 and 5 seconds* and the harness cannot say where — exactly the distinction
  `peering-rate.mjs`'s header already draws about its own 3.0s figures ("the
  fast times are poll granularity, not latency"). Two runs bound it under five
  seconds; neither measures it.

  **Three things this does NOT establish, and they matter more than the result.**
  **Two runs** show the crossing can happen and are nowhere near a rate. Those were two **datacentre VMs with public addresses and good
  connectivity** — two laptops behind consumer routers is the harder case, the
  one relays exist for, and it is still unchecked; INSTALL.md says so to users
  rather than claiming their case is covered. And the publisher **held** for the
  whole window, so this measured discovery-then-gossip with both peers up, which
  is not a node that was offline coming back.

- **There is no Android or iOS build, and the blocker is one version upstream.**
  Holochain 0.7 is the release that made iOS possible at all — it added wasmer's
  wasmi interpreted backend, which satisfies Apple's prohibition on hot-loading
  binaries, the thing that had kept Holochain off iOS for years. So the substrate
  is ready and the UI is ready: `mobile-ui/` is responsive, PWA-installable, and
  already adapts to being hosted rather than configured, so a mobile shell would
  load it unchanged.

  **What cannot get there is the packaging.** The desktop installers are
  Kangaroo builds — Electron — and Electron does not target mobile, so this is a
  separate project on Tauri 2 plus `tauri-plugin-holochain` rather than an extra
  entry in a build matrix. **Re-checked 2026-10-07 and still
  true:** every branch of that plugin pins `holochain_types = "0.6"` — `main`,
  `develop`, `main-0.6` and `main-0.6.1` (at `0.6.1-rc`) — there is no 0.7
  branch, and the repository has had no push since **2026-07-16**. (The reading
  dated 2026-09-12 said `main` was last updated 2026-05-15; that was its last
  merge commit, not the repository's last push.) These zomes pin
  `hdk = "=0.7.0"`; a 0.6 conductor cannot run them. iOS is unclear even at 0.6
  — Android is supported, every iOS reference says "in development", and that
  project's own iOS how-to page 404s. It is also source-available rather than
  open source, which is why a licence question was recorded here as preceding
  the technical one — see below for why that is no longer the question.

  **Both questions were asked, and both came back answered** — by Paul d'Aoust in
  the Holochain chat on **2026-09-14**, which is also the standing answer to this
  section's own instruction to re-check the dated claims above rather than trust
  them. *When is a 0.7 branch expected* has no answer from darksoil, because
  darksoil have shifted from building tools for Holochain developers to building a
  couple of p2p applications full-time, and nobody could confirm who is
  maintaining the shipyard tool. `tauri-plugin-holochain` is believed to be the
  core of p2p shipyard and would be the core of iOS support too — offered
  explicitly as not certain, and recorded that way. **Waiting for an upstream 0.7
  branch was therefore never a plan**; Android is a priority on the Holochain side
  and has been discussed there with some urgency. *Is iOS shipped* is no: there is
  no official support, but it is not undemonstrated either — two people have it
  working independently, one of them with an LLM's help. So the honest status is
  unpaved rather than impossible.

  **And the first account of what unblocks it was wrong — corrected eight days
  later by the same person who gave it.** The first report, on 2026-09-15, was
  that Holochain had *forked* darksoil's Tauri plugin, updated it to 0.7, and was
  waiting on darksoil to consent to distributing it. The correction, on
  2026-09-23: not a fork. It is a **cleanroom implementation** of their own, and
  the only thing being asked of darksoil is **permission to use the name** of the
  now-outdated library.

  **That distinction is load-bearing rather than pedantic, and it retires the
  blocker this section recorded.** A fork awaiting consent to distribute is
  blocked on a copyright licence to somebody else's source — which is exactly the
  "licence question precedes the technical one" recorded above. A cleanroom
  implementation awaiting permission to reuse a name is blocked on something
  trademark-shaped: a different question, with a different answer, and no bearing
  on whether the code may ship at all. The source-available licence still governs
  *darksoil's* code; it governs nothing about the replacement. **Note the word
  that carried the error both times — "apparently".** Both reports were secondhand
  and said so, and on the first one that label was the only accurate part. A
  dependency's status arriving through a third party is worth recording with its
  date and its source precisely because this is how it goes wrong.

  **The one concrete opening here was offered rather than found, and nobody has
  taken it.** The same conversation suggested asking the two people who already
  have iOS working whether they would share their source, while the official path
  is still being built. That is the only step in this entire item that does not
  wait on somebody else's schedule or somebody else's permission — which is reason
  enough to record it as an action rather than as background.

  **The darksoil migration itself has now been measured, which matters only as a
  fallback — the official path is a cleanroom implementation and does not need
  it.** Recorded because the size was never known, and an unknown cost is how
  "blocked upstream" turns into "assumed impossible".

  `holochain_runtime` — the sibling crate in darksoil's repository where the
  conductor is actually embedded, 14 files and ~84KB of Rust — was taken at
  `main`, migrated to 0.7, and compiled: **`cargo check` exits 0**. Both wasmer
  backends build, including **`wasmer-wasmi`**, the interpreted backend this
  section credits with making iOS possible at all; it is confirmed present in
  0.7's feature list. The delta is ~70 lines, kept as [`docs/holochain-runtime-0.7.patch`](docs/holochain-runtime-0.7.patch) — committed rather than left on one machine, because a measured figure with no artefact behind it is the kind of claim this repository does not keep. That file states what it is verified to do (`cargo check`, both backends) and what it is not (anything at runtime):

  | kind | change |
  |---|---|
  | versions | `holochain`, `mr_bundle`, `holochain_types`, `holochain_keystore`, `holochain_conductor_api`, `holochain_util` 0.6.1 → 0.7; `holochain_client` 0.8 → 0.9; `lair_keystore_api`/`lair_keystore` 0.6.3 → 0.7 |
  | features | `wasmer_sys` → `wasmer-sys` **plus** `wasmer-sys-cranelift`, since 0.7 requires a compiler sub-feature; `transport-iroh` dropped, iroh no longer being optional; `holochain/sqlite` gone and `sqlite-encrypted` → `holochain/encryption` |
  | pins | the `ed25519`/`pkcs8` hard pins removed — their own comment said to drop them once `iroh-base-holochain` unpinned, and 0.7 uses `kitsune2_transport_iroh` 0.5, so that crate has left the tree |
  | source | `InstallAppPayload` gained `restore_from_dht: bool` → `false`; `CoordinatorZomeDef::wasm_hash()` removed, replaced by matching `as_any_zome_def()` for `WasmZomeDef.wasm_hash` and returning `ZomeError::NonWasmZome` exactly as 0.7's own `get_wasm_zome_hash` does; `Conductor::shutdown(self: Arc<Self>)` now takes the Arc by value and needs a `.clone()` |

  Three source edits and one helper. The lair bump alone cleared three of the
  seven original errors, all of them "expected `LairClient`, found a different
  `LairClient`" — two lair versions in one tree rather than an API change.

  **What this does not establish, since the gap is the entire remaining risk.**
  `cargo check` is not a build, not a test run, and no evidence anything works at
  runtime. Only `holochain_runtime` was migrated; `tauri-plugin-holochain` itself
  is untouched, as are `hc-pilot` and the scaffold crates. **No mobile artifact
  was produced and none could be here** — iOS cannot be built on Linux at all,
  and this machine has no JDK, Android SDK/NDK, `adb` or Tauri CLI. It bounds a
  cost; it does not move the roadmap.

  **Two consequences to weigh even once it is unblocked**, neither of them a
  packaging problem: mobile nodes run **zero-arc**, so they hold and serve no DHT
  data and depend on reliable full-arc peers — and cross-internet peer discovery
  now has **one measured crossing** (5.0s, two datacentre VMs — not the
  consumer-router case; see the §9 entry below). And the desktop
  builds are unsigned today, which is survivable for sideloading and impossible
  for the App Store.

### Phase 1: Foundation (Current)
- [x] Integrity zome with all entry types
- [x] Coordinator zome with CRUD, N4L export, bridge integration
- [x] Bridge service with real-time and polling modes
- [x] Validation rules enforcing the nine invariants that have mechanisms — **this said "all 10" until 2026-10-26 and was false for as long as it stood**: Invariant 9 (*death is required*) has no validation rule and never has, which is why it is now labelled a declared aspiration rather than an invariant (Appendix A)
- [x] WorldlineTrace with HRR hooks (payloads empty)
- [x] **Coordinator zome deduplicated** — the file previously had `Mew`/`Retraction`/`Constitution` functions and the `SignalPayload` enum each defined 2–3 times across incremental edits that appended "updated" versions without removing the old ones, which would not have compiled (`E0119`/`E0428`). Consolidated to one copy of each, keeping the more complete version where they differed (e.g. `promote_mew_to_claim` links the resulting Claim from the agent anchor; the superseded `enrich_mew_to_claim` didn't).
- [x] **Fixed systemic `EntryHash`/`ActionHash` return-type mismatch** — every `create_X` function declared `ExternResult<EntryHash>` while returning `create_entry()`'s actual `ActionHash`. Fixed across all 12 affected functions.
- [x] **Getter/creator hash mismatch resolved.** The five getters that look up a single entry by its own hash (`get_claim`, `get_evidence`, `get_critique_species`, `get_mew`, `verify_trace_checksum`) now take `AnyDhtHash` instead of `EntryHash`. Holochain's hash encoding is self-describing about which hash type it is, so `get()` resolves an `ActionHash` (what every `create_X` returns) or an `EntryHash` (what link bases and the N4L exporter use) to the same record — callers no longer need to compute one from the other first. Functions that take a hash as a *link base* rather than a direct lookup (`get_retractions_for_claim`, `get_twitter_replies_for_claim`) were left as `EntryHash`-only, since that's the actual key the corresponding links are created under, not a getter/creator mismatch. (`get_critiques_for` — see below — is the exception: it does accept `AnyDhtHash`, since scale-invariant critique made this genuinely a getter/creator-shaped case again.)
- [x] **Coordinator zome tests added and verified against a real build.** `dna/coordinator/src/lib.rs`'s `#[cfg(test)] mod tests` covers the N4L export layer (`ToN4L` for `Claim`/`Critique`/`WorldlineTrace`/`Retraction`, including cross-reference aliasing and quote-escaping), `compute_merkle_root` (determinism, order-sensitivity, per-field sensitivity), and `bridge_link_type_for` (the `BridgeRecord` link-type decision, extracted out of `record_twitter_mirror` so it's testable without a `get()` mock) — **17 tests, `cargo test --lib`, all passing**, run for real (rustc/cargo 1.98.0), not just type-checked. A `MockHdkT`-based integration-test file for `create_claim`/`create_mew`'s host-calling behavior was attempted and had to be removed: hdk 0.4.4's own bundled `mockall::mock!` block doesn't compile against the `HdkT`/`HdiT` traits this hdk version itself resolves — a bug in the published crate (see coordinator's `Cargo.toml`), not something fixable from this project. `record_twitter_mirror`'s `get()` branch, `get_unbridged_claims`, and `get_unbridged_mews` remain untested at the runtime-behavior level for the same reason (all three need a mocked `get()`/`query()` returning a fake `Record`).
  Getting a real compiler in the loop (this environment's toolchain was upgraded from rustc 1.61.0/2022 to 1.98.0, and `epistemic_integrity`'s `hdi` pin was corrected from a loose `"0.4"` — which resolved to 0.4.6 in isolation — to the exact `=0.5.4` that `hdk 0.4.4` actually requires, since without a Cargo workspace unifying versions the two zome crates were silently resolving to physically different, incompatible `hdi`/`holo_hash` instances) surfaced and fixed real bugs no amount of reasoning alone had caught, across both zomes: `#[hdk_entry_defs]`/`#[unit_enum(...)]` were this hdi version's old macro names (now `#[hdk_entry_types]` + `#[unit_enum(...)]` together, no separate derive); `EntryCreationAction`'s `.author`/`.timestamp`/`.prev_action` are methods, but the concrete `Create`/`CreateLink` action structs `OpEntry`/`OpRecord` actually hand over expose them as plain fields — every validator now takes `&Create` directly instead of the mismatched `&EntryCreationAction`; `must_get_valid_record` requires an `ActionHash` specifically and silently doesn't accept the `EntryHash`s this codebase uses for cross-references (fixed via `must_get_entry`, its `EntryHash`-native counterpart); `get_links` takes one `GetLinksInput` (built via `GetLinksInputBuilder::try_new`) instead of three positional arguments; `create_entry` needs an owned `EntryTypes` value, not a reference; pattern-matching `AnyLinkableHash::Entry(hash)` doesn't exist — downcast via `EntryHash::try_from(link.target)` instead; timestamps are `i64` via `Timestamp::as_seconds_and_nanos().0`, not `u64`; and `bridge_link_type_for` had a real regression from an earlier fix pass, caught by its own test: propagating a `to_app_option::<Claim>()` deserialize error via `?` when probing "is this a Claim, or if not a Mew?" turned "wrong type, try the next" into a hard error instead of falling through. Both zomes now build cleanly — no warnings — natively and for the actual deployment target, `cargo check --target wasm32-unknown-unknown`.
- [x] **Scale-invariant `Critique` target shipped** — see §2.6's table and its "how it actually works" note for the full design. `Critique.target_claim: EntryHash` (Claim-only) became `Critique.target: AnyLinkableHash` plus a `target_type: CritiqueTargetType` discriminator (needed because `ToN4L::to_n4l` has no DHT access to discover the target's real type itself), with `validate_critique` independently re-deriving and cross-checking that discriminator so it can't be spoofed. `LinkTypes::ClaimToCritique` → `TargetToCritique` (one link type, reused across all five target kinds, superseding the never-wired-up `MembraneToCritique` stub); `get_critiques_for_claim` → `get_critiques_for(target: AnyDhtHash)`. Two new tests specifically exercise the cross-scale case — a critique targeting another critique resolves its N4L cross-reference under the `"critique"` alias prefix, and asserts it does *not* resolve under `"claim"`, the old hardcoded behavior. All 19 tests pass; both zomes still build clean, natively and for `wasm32-unknown-unknown`.
- [x] **Conductance atrophy shipped** — see §2.6's "how it actually works" note for the full design. New `LinkTypes::Reinforcement` link type (a SynapticLink's own ActionHash → the reinforcing agent), created via `reinforce_synaptic_link` and subject to its own SWO temporal friction budget (separate from SynapticLink's own, since reinforcing is meant to be a cheaper act) enforced both coordinator-side and, unbypassably, in `validate_create_link` — which also confirms the target is the reinforcing agent themselves and the base really is a SynapticLink creation, not an arbitrary hash. `get_effective_conductance` computes the actual read-time value from a pure, directly-unit-tested `compute_effective_conductance`/`decay_factor` core (`2^(-elapsed/half_life)`, 30-day default half-life) — nine new tests confirm the half-life lands exactly where claimed, decay is monotonic and never plateaus, and a recent reinforcement measurably outweighs an old one. `create_synaptic_link` now returns the link's own ActionHash instead of discarding it (`create_critique` still doesn't surface this through its own return value, so `find_synaptic_link` exists for callers to recover it after the fact). 29 tests pass; both zomes still build clean, natively and for `wasm32-unknown-unknown`. Not done in this pass: wiring `get_effective_conductance` into `get_discourse_health` or any other read path as an actual filter — this ships the mechanism, not its integration everywhere it could matter.
- [x] **`AttestationPolicy` shipped** — see §2.6's "how it actually works" note for the full design. New opt-in `attestation_policy: Option<AttestationPolicy>` field on `get_discourse_health`'s payload (its own struct now, `GetDiscourseHealthPayload`, replacing the bare `domain: String` argument); `None` is exactly the old, unfiltered behavior. `AttestationPolicy { require_attestation_from, min_attestations, max_attestation_depth }` is a real, bounded, depth-limited web-of-trust check (`count_attestations_pure`), not just a membership flag — transitive attestation is genuinely computed, with a cycle guard and a hard node-visit cap (`MAX_ATTESTATION_SEARCH_NODES`), and it only ever walks outward from the specific candidate being checked rather than across "all agents," which Holochain has no way to enumerate. New standalone `is_agent_attested` extern for callers who just want the check directly. Deliberately **not** built as a protocol-computed default anywhere — that would itself be the one-bit reputation score Invariant #1 rules out; this stays entirely in the caller's hands, matching the `get_critique_species_adoption_count` precedent (raw data out, interpretation client-side). Seven new unit tests cover the walk directly against an in-memory fixture graph, including a two-agent mutual-attestation cycle that must terminate rather than loop forever. 36 tests pass; both zomes still build clean, natively and for `wasm32-unknown-unknown`. Not done in this pass: membrane-scoped discourse health (still keyed by a free-text `domain: String`, not a `Membrane` entry) — a related but separate idea from `AttestationPolicy` itself, left for its own pass.
- [x] **`get_grounding_path` shipped** — see §2.6's "how it actually works" note for the full design. New read-only `get_grounding_path(claim: AnyDhtHash) -> GroundingPath` walks a Claim's `evidence_hashes` for a path terminating in real `Evidence`, treating a cited Claim (something `validate_claim` already allowed, since it only checks that `evidence_hashes` resolve to *something*, not that it's `Evidence` specifically) as another link to walk through rather than a dead end. Tries every branch (not just the first) before reporting ungrounded, bounded by a depth cap and a shared node-visit cap (`MAX_GROUNDING_SEARCH_NODES`) with a cycle guard — same bounded-search shape as `AttestationPolicy`. Never scores, never gates: an ungrounded claim stays exactly as valid as before. Eight new unit tests cover the walk directly against an in-memory fixture graph: direct grounding, walking through a cited claim, a bare claim, a dangling citation, finding a grounded branch after an earlier one fails, a two-claim citation cycle that must terminate, the depth cap cutting off a chain that would otherwise ground, and Evidence itself as a trivial path. 44 tests pass; both zomes still build clean, natively and for `wasm32-unknown-unknown`.
- [x] **`BridgeRecord` loss-tracking fields shipped** — see §2.6's "how it actually works" note for the full design. `carried_fields`/`dropped_fields: Vec<String>` and `original_length`/`excerpt_length: u32` added to `BridgeRecord`; `bridge/src/index.ts` now actually computes the set difference (via a small `computeFieldLoss` against `MEW_FIELDS`/`CLAIM_FIELDS` constants) when it builds the tweet text, instead of the fields not existing at all. `validate_bridge_record` checks the two constraints derivable from the entry's own data (`excerpt_length <= original_length`; no field in both lists) via a new pure `bridge_record_loss_fields_consistent` — the integrity zome's first test module, five new tests, run and passing. This closes out every item from the Fractal Impedance Matching section's original follow-up list — nothing remains open there.
  **Also found and fixed, incidentally, by actually running `tsc` for the first time this project** (echoing the Rust side's own "getting a real compiler in the loop" discovery): `bridge/src/index.ts` imported `AppAgentCall` from `@holochain/client`, which doesn't exist as an export of the installed version — a hard compile error — alongside `RoleName`/`ZomeName`/`FunctionName`, none of which were ever actually used anywhere in the file; all four removed. More significantly, `AppWebsocket.connect()`'s `token` option is typed `AppAuthenticationToken = number[]`, a real byte token obtained via `AdminWebsocket#issueAppAuthenticationToken` — not an arbitrary string. The `'bridge-auth-token'` placeholder this bridge had always passed was never a valid token, meaning **this bridge has never actually been able to authenticate against a real conductor**, a functional gap invisible to `cargo`-only verification since it's TypeScript, not Rust. `token` is optional, so it's now omitted (works for a single-app/no-auth-required conductor setup); a genuine admin-auth flow (connect an `AdminWebsocket`, call `issueAppAuthenticationToken`, pass the resulting `number[]`) is not implemented — a separate piece of work, not something to guess at without a real conductor to verify against. `npx tsc --noEmit` now passes clean.
- [x] **Membrane-scoped discourse health, and AttestationGrant (budget + tenure), shipped** — see §2.6's "how it actually works" notes for the full design of both. `GetDiscourseHealthPayload.domain: String` became `membrane: AnyDhtHash`, resolved to the real `Membrane` entry's own `domain` field — closing the gap flagged in the `AttestationPolicy` bullet above (an aggregate previously checkable against nothing). `is_agent_attested`/`IsAgentAttestedPayload` gained the same `membrane` field, since that's what makes the second half of this pass checkable at all: a new `LinkTypes::AttestationGrant` link type (Membrane → candidate agent), created via `grant_attestation`, requires the granter to prove — via a self-supplied-but-independently-verified `AgentToMembrane` join action, the same shape `assert_expertise`'s `WorldlineTrace` proof already uses — that they've belonged to the membrane long enough (a pure `tenure_satisfied` helper, five new integrity-zome tests), and is subject to its own SWO friction budget (5 grants/7 days/granter), enforced unbypassably in `validate_create_link`. `direct_attesters_of` now unions `AttestationGrant`-derived attesters with the existing `SynapticLink`-derived ones; `count_attestations_pure` itself needed zero changes, since the membrane is captured in a closure at the call site rather than threaded through the pure recursive walk. New convenience extern `get_my_membership_action` recovers a caller's own join action if they didn't keep `join_membrane`'s return value. All 44 existing coordinator tests still pass unchanged (this pass reshaped `direct_attesters_of`'s signature and closures, not `count_attestations_pure`'s own logic, so nothing there needed new tests beyond `tenure_satisfied`'s); the integrity zome's test count went from 5 to 10 with the new `tenure_satisfied` coverage. Both zomes still build clean, natively and for `wasm32-unknown-unknown`. This closes both gaps identified as genuinely unbuilt after cross-checking the Fractal Impedance Matching discussion against the shipped code — nothing from that discussion remains open.
- [x] **Bridge admin-auth flow shipped** — closes the gap flagged two bullets above ("this bridge has never actually been able to authenticate against a real conductor"). `HolochainClient#connect` now does the real flow against the installed `@holochain/client` 0.17.1: connects an `AdminWebsocket` to a separate, newly-required `HOLOCHAIN_ADMIN_URL` (the admin interface is a different port from the App API's `HOLOCHAIN_URL` — the conductor's config declares both independently, so one can't be derived from the other, documented in the new `bridge/.env.example`); calls `issueAppAuthenticationToken({ installed_app_id })` and passes the resulting byte token into `AppWebsocket.connect`, replacing the always-invalid `'bridge-auth-token'` string placeholder.
  **A second, deeper gap surfaced while implementing this, invisible until a real `callZome` was actually attempted:** this client's `callZome` signs every request via `getSigningCredentials(cell_id)` (`zome-call-signing.js`), which throws `NoSigningCredentialsForCell` unless `AdminWebsocket#authorizeSigningCredentials` has been called for that cell first. Fixing only the connection token would have left every `callZome()` in this file failing on its first real call regardless — the bridge would trade an authentication error for a signing error. `connect` now also reads the freshly-authenticated `AppWebsocket`'s own `appInfo()` (previously best-effort/non-fatal — now load-bearing, since `cell_info` is what gets authorized, so a failure here is now a hard startup error rather than a swallowed warning), extracts every provisioned/cloned cell's `CellId` via `CellType`, and calls `authorizeSigningCredentials` on each before the service starts listening for signals.
  **Still open:** none of this has been run against a real conductor yet — verified only by `npx tsc --noEmit` passing clean against the installed client library's own type definitions, the same verification bar the previous pass in this bullet's sibling above was held to. Live-conductor verification is the same gap Phase 2 already flags for the SSTorytime side (below) — this bridge and that integration are both blocked on the same missing piece: an actual running `hc` conductor in this environment.
- [x] **`ConductancePolicy` shipped — `get_effective_conductance` wired into `get_discourse_health` as an actual filter, closing the gap the Conductance Atrophy note above and the "not done in this pass" line beside it both flagged as still open.** New opt-in `conductance_policy: Option<ConductancePolicy>` field on `GetDiscourseHealthPayload`, following the exact shape `attestation_policy` already established: `None` (the default a caller gets by simply omitting the field) is exactly the old, unfiltered behavior — every critique in the domain counts regardless of decay. `Some(ConductancePolicy { min_effective_conductance })` excludes a critique from every tally (`total_critiques`, `critique_mode_distribution`, the abstract/embodied ratio) whose `SynapticLink` — the one `create_critique` always creates, found the same way `find_synaptic_link` already finds it — has an effective conductance below the threshold at read time. Deliberately a threshold filter, not a weighted sum: the existing counts are plain `u32`s, and a binary "does this pass the caller's own bar" check is the same shape `AttestationPolicy`'s `min_attestations` already uses, kept consistent rather than introducing a second aggregation style. This is not a protocol default and never silently discounts anything on a caller's behalf — the same Invariant #1 reasoning `AttestationPolicy`'s own header comment gives, applied to conductance instead of attestation. The two policies are independent and stack: a critique must pass whichever of `attestation_policy`/`conductance_policy` are actually `Some` to be counted.

  **The half-life became the reader's too, on 2026-10-19 — READINESS item 10, and it closed a tension SPEC §7 had carried against this very bullet.** `min_effective_conductance` let a reader choose their own bar, but the rate at which elapsed time discounted a connection was still `CONDUCTANCE_HALF_LIFE_SECS = 30 days`: one constant, applied to every membrane, converting time into a number readers act on with **no promiser behind it** — which is exactly what §7's first note on Invariant #1 rules out. `ConductancePolicy.half_life_secs: Option<u64>` fixes the shape rather than the constant. `None` is thirty days and therefore **exactly** the previous behaviour; supplying it states *"for the purposes of what I am about to count, connections are stale on this schedule"*, so the threshold has an agent behind it. A climate-science membrane's reader and a market-commentary one no longer have to forget at the same speed. **The membrane-declared version was the queued plan and was deliberately not taken**: `Constitution` is an integrity entry, so a field on it changes the DNA hash, and §11.1 is explicit that a different hash is a different network — every installed hApp reinstalls and no claim carries over. `PROTOCOL_VERSION` stays 9 and the integrity zome is untouched. **What it costs is cross-reader comparability, accepted deliberately**: two readers with different half-lives get different effective conductances for the same link and neither is wrong, because the number was never a property of the link alone — what stays byte-identical for everyone is what the DHT holds, the base conductance and the `Reinforcement` events. `get_effective_conductance`'s signature is deliberately unchanged, because `agent-sdk` 0.1.4 on the registry calls it with a bare `ActionHash`. 67 → 72 coordinator tests; the five new ones pin that every half-life halves at its own half-life, that a non-positive one falls back rather than dividing by zero, and that the reader's rate reaches the reinforcement terms and not just the base. **Half the complaint survives and is recorded rather than quietly closed**: a reader who supplies no policy still gets thirty days with no promiser, because unlike an attestation filter a half-life has no neutral "off" position — time passes whether or not anybody promised a rate. The strict reading would be *no promiser, no decay*, which changes what every existing conductance read returns; SPEC §7 carries it as the remaining half of the tension.
  **Verified live, not just wired.** The `hc`/`holochain` toolchain turned out to already be installed in this environment (at `~/.cargo/bin`, just not on the shell's default `PATH` — the earlier note above was a false negative, corrected once checked directly) — a rebuilt wasm and freshly packed `.happ` were brought up via `scripts/sandbox.sh` against a real `hc sandbox` conductor, then exercised end to end with a real `AdminWebsocket`/`AppWebsocket` client, the same admin-auth flow `bridge/src/index.ts`'s `HolochainClient#connect` already uses: `publish_constitution` → `create_membrane` → two real `create_claim`s → two real `create_critique`s (each creating its own `SynapticLink` at initial conductance 1.0) → `reinforce_synaptic_link` on only one of them. `get_effective_conductance` read back **1.0** for the untouched link and **2.0** for the reinforced one — a real, measured gap, not assumed. `get_discourse_health` with `conductance_policy: null` counted both critiques (`total_critiques: 2`), exactly the old unfiltered behavior; called again with `conductance_policy: { min_effective_conductance: 1.5 }` — a threshold placed between the two real measured values — it counted exactly one (`total_critiques: 1`, `critique_mode_distribution` dropping from `Logical: 2` to `Logical: 1`), correctly excluding the unreinforced critique and keeping the reinforced one. No new unit tests were added for the new filter's own plumbing (`critique_effective_conductance`) for the same reason `get_discourse_health` itself has never had runtime-behavior unit tests — it's real host calls end to end, not extractable pure logic the way `compute_effective_conductance`'s own nine tests already cover; this live run is that coverage. All 57 existing tests still pass unchanged; both zomes still build clean natively and for `wasm32-unknown-unknown`.

### Phase 2: SSTorytime Integration
- [x] **`export_to_n4l` output verified against the real `N4L` Go binary** — see §5.2's "Verification status" note for the full account. Run end-to-end with a built-from-source `N4L` binary and a live PostgreSQL backend, against a real sample generated by actually calling this crate's `ToN4L` impls. Found and fixed two real defects: every `ToN4L` impl was missing N4L's mandatory `- <chapter title>` opening declaration (fatal, blocked 100% of output — `export_to_n4l` now emits one), and `WorldlineTrace`/`Constitution` baked loop indices directly into relation-name strings, which can never match N4L's fixed, pre-declared arrow vocabulary (fatal — fixed by moving indices to N4L's comma-delimited context-tag syntax on static, registered names instead). Also confirmed and documented that `arrows-epistemic.sst` must be merged into SSTorytime's 6 hardcoded config filenames, not merely placed alongside them — the real binary silently never reads a 7th file. A full multi-entry-type sample (including indexed `WorldlineTrace` periods and `Constitution` promises/conditions) now parses through `N4L -v` with exit code 0 and zero errors. All 44 coordinator unit tests still pass, including the one updated to match the new relation format.
- [x] **Local SSTorytime instance per agent, N4L ingestion pipeline, 3D graph visualization, and local cone paths navigation — all four shipped as `sstorytime/`, see its own README for usage.** All four turned out to be a deployment/wiring problem, not new algorithm or rendering code: SSTorytime already ships a real N4L compiler, an HTTP graph browser (`cmd/server`, HTML5-canvas-based — "3D" refers to semantic spacetime's own domain/modality/time coordinate space, §2.2, not literal WebGL), and a cone-path solver (`cmd/pathsolve`, backed by `GetConstraintConePathsAsLinks`/`GetFwdConeAsNodes`). What was missing was the glue: `sstorytime/setup.sh` clones+builds SSTorytime pinned to a specific commit, merges `n4l/arrows-epistemic.sst` into its 6 hardcoded config files (idempotently, rebuilt fresh each run — never appended-to in place), generates the visualization server's TLS cert, and creates the `sstoryline` Postgres role/db if missing. `sstorytime/ingest.sh` runs the real `N4L -u` upload path. `sstorytime/serve.sh` and `sstorytime/cone-path.sh` wrap the other two binaries.
  **Verified end-to-end, not just wired:** all four scripts were actually run against `sstorytime/fixtures/sample_export.n4l` (the same sample verified in §5.2) on a real local Postgres instance. `setup.sh`/`ingest.sh` ran clean (exit 0, zero warnings) only after a real finding this pass surfaced: `arrows-epistemic.sst` had redefined three arrows — `has description`, `describes`, `has condition` — that SSTorytime's own stock vocabulary already provides under the same long name, which N4L flags as a redefinition warning during upload (non-fatal, but a real collision). `has description` is genuinely used (`Membrane::to_n4l`) and now simply resolves via the stock arrow instead of a redundant local one — no Rust code change needed, since `to_n4l` only emits relation text, never a short code. `describes` and `has condition` were dead entries, never emitted by anything, and were removed outright. After that fix: `ingest.sh` uploaded cleanly (33 nodes, 741 arrows); `serve.sh`'s `/searchN4L` endpoint, queried directly, correctly returned our ingested Claim/Critique with real relation names (`is critiqued by`, `target type`, `critique mode`, ...) and spatial coordinates; `cone-path.sh` found five real paths between our Claim and Critique nodes with computed betweenness centrality. One usage caveat surfaced and documented in `cone-path.sh`'s own header: `-begin`/`-end` match via Postgres full-text search against node text, so they need a short keyword (`"pelvic"`), not the full literal sentence a node contains — a full-sentence match silently fails at node lookup before any path search runs, confirmed directly rather than assumed.
  **What's still open:** all of this is verified against a fixed fixture sample, not a live Holochain conductor — ingesting real `export_to_n4l` output from a running `hc` conductor needs the Holochain toolchain installed, which this pass deliberately did not take on (see `sstorytime/README.md`'s own note on this). That remains this project's next real integration gap, not a hidden one.
- [x] **Live-conductor verification closed — the gap flagged above and the bridge's own "still open" note (§5.4) are both resolved.** Holochain toolchain (`hc`/`holochain` 0.4.4) installed; `hc dna pack`/`hc app pack` run for real, surfacing and fixing the stale bundle paths in `dna/dna.yaml`/`happ.yaml` (both still pointed at a repo-root `target/` that can never exist under this project's two-crate, no-workspace layout — see those files' own new comments). A real `hc sandbox` conductor was brought up (`--in-process-lair`, since a standalone `lair-keystore` binary isn't part of the `hc`/`holochain` release artifacts and wasn't separately installed) and a real `create_claim` zome call executed against it end-to-end — proof the wasm actually runs under the real Holochain host, not just links (§6.2's `.cargo/config.toml` note) or type-checks.
  **Two real, previously-invisible bugs surfaced only by actually running the bridge against this live conductor, both now fixed:** (1) `HolochainClient#connect` in `bridge/src/index.ts` never set `wsClientOptions.origin` on either websocket connection — the underlying `ws` client, unlike a browser, sends no `Origin` header by default, and a real conductor's admin/app interface hard-rejects a handshake with none (`HolochainError [ConnectionError]: ... Unexpected server response: 400`) even under an `allowed_origins: Any` policy, since "Any" means any origin *value* is accepted, not that the header may be absent. Invisible to `tsc --noEmit` (a runtime handshake behavior, not a type error) and to every prior check in this project, all of which stopped at compilation. (2) `@holochain/client`'s declared `"libsodium-wrappers": "^0.7.13"` resolves, as of this pass, to `0.7.16` — whose published npm tarball ships a broken ESM entrypoint (`dist/modules-esm/libsodium-wrappers.mjs` imports a sibling `./libsodium.mjs` that the tarball never includes), which is fatal at import time for any consumer, since `@holochain/client` is itself pure ESM (`"type": "module"`) and Node's ESM loader has no fallback here. Fixed via a `bridge/package.json` `overrides` pin to `libsodium-wrappers@0.7.13` — the last version before the package split its ESM/CJS builds apart, still within `@holochain/client`'s own declared range, with no `exports` map so Node's ESM loader correctly falls back to the working CJS build via interop.
  **Verified, not just fixed:** with both fixes applied, a standalone harness replicating `HolochainClient#connect` exactly (`AdminWebsocket.connect` → `issueAppAuthenticationToken` → `AppWebsocket.connect` with the real token → `appInfo()` → `authorizeSigningCredentials` per cell) ran clean against the live sandbox conductor, followed by a real signed `callZome` (`export_to_n4l`). The real `bridge/` now also builds clean (`npm run build`) with the fix in place. Real conductor output was then written to `sstorytime/fixtures/live_conductor_export.n4l` and ingested via `sstorytime/ingest.sh --wipe` into the local SSTorytime instance (6 nodes, 741 arrows) — `serve.sh`'s `/searchN4L` endpoint, queried directly, correctly returned the live-conductor claim with its real relations (`asserted by`, `has domain`, `has confidence`, `has dht hash`, `has tag`) and actual DHT hash, closing the loop this section's "what's still open" note above named as the next integration gap. Twitter-side posting itself remains unverified — no live Twitter API credentials were exercised this pass — but that's a credentials/API-access question, not a code-correctness one; the Holochain-facing half of the bridge is now proven against a real conductor.

### Phase 3: HRR Implementation
- [x] **Local HRR compressor, vector binding/unbinding protocol, worldline binding, and a first real increment of peer HRR query support — all shipped in `dna/coordinator/src/lib.rs`, verified against a live conductor, not just unit-tested.** Plate 1995 circular convolution (`hrr_bind`)/circular correlation (`hrr_unbind`)/superposition (`hrr_superpose`) over fixed 512-dimension `f32` vectors (2048 bytes — well under `validate_worldline_trace`'s existing 64KB `trace_payload` cap), with atomic symbol vectors derived deterministically from a symbol string via SHA-256-seeded splitmix64 (no new dependency — `sha2` was already in use for `compute_merkle_root`) rather than any external RNG or FFT crate, matching this codebase's established preference for small, hand-rolled, directly-tested pure math over new dependencies. Nine new unit tests cover the actual guarantees this depends on: determinism, unit length, low similarity between unrelated symbols (empirically < 0.3 at this dimension), single-pair bind/unbind fidelity (empirically ~0.75 — a real measured number, not an assumed theoretical one, and the test asserts against what was actually observed), a superposition of three bound pairs still resolving each one's own correct period index as its top match, and an exact (non-lossy) byte codec round-trip — the codec is plain serialization, only the HRR math itself is lossy by construction.
  `generate_worldline_trace` now populates `WorldlineTrace.trace_payload` (the superposed `(domain_tag ⊛ period_index)` vector across every real period the chain scan already computes) and `binding_key` (a versioned scheme descriptor, `"hrr-v1;dim=512;pos=period_index"` — not a secret, since every quantity the scheme needs is a pure function of that string alone; its job is forward compatibility, so a future scheme bump fails loudly on an old trace instead of silently misreading its bytes). New `query_worldline_resonance(agent, domain_tag, max_periods)` extern is the first real "peer HRR query support" increment: given a peer's `AgentPubKey` — the same public identifier `get_agent_worldline_trace`/`assert_expertise` already take — it unbinds that peer's trace and ranks candidate period indices by resonance, the literal capability §2.5 names ("peers can unbind this vector to find relevant time periods without traversing the full chain"). Read-only, approximate by construction, and never a substitute for `period_boundaries` itself, which remains the exact answer — the same "receiver, not truth engine" split §2.5 draws everywhere else for HRR.
  **Verified live, not just wired:** with three real claims created in distinct domains (`LumbarRehab`, `Nutrition`, `HipMobility`) against a real `hc sandbox` conductor (`scripts/sandbox.sh`), `generate_worldline_trace` produced a real 3-period trace with a `trace_payload` of exactly the expected 2048 bytes; `query_worldline_resonance`, called once per domain, correctly ranked each domain's own real period index first every time, by a wide margin over the noise floor (~0.47–0.52 similarity for the correct period vs. ~0.01–0.08 for the wrong ones) — the actual "index, not exact store" capability this section claims, confirmed against real DHT data, not a fixture.
  **A real, pre-existing, previously-undetected bug surfaced and fixed along the way, unrelated to HRR itself:** `get_agent_worldline_trace` (and, it turned out, seven other functions across this file — `get_claims_by_agent`, `get_my_latest_worldline_checkpoint`, `get_critiques_for`, `get_twitter_replies_for_claim`, `get_mews_by_agent`, `get_retractions_for_claim`, `get_agent_constitution`) all read a link's target via `EntryHash::try_from(link.target)`, but every one of their corresponding `create_link` calls actually targets the entry's own `ActionHash` (`create_entry`'s return value, passed straight through, never converted) — a genuine hash-type mismatch that made the `TryFrom` fail and, caught by nothing but a silently-swallowed `if let Ok(...)`, made every one of these eight functions return empty/`None` unconditionally, on any real conductor, regardless of how much real data actually existed. Invisible to `cargo check`/`cargo test` (a failed `TryFrom` is a valid, non-panicking runtime `Err`, and none of these functions were ever exercised in this project's unit tests, which need live host calls this crate's `Cargo.toml` already documents as unmockable this pass) — caught only because `query_worldline_resonance`'s own live verification depended on `get_agent_worldline_trace` actually working, surfaced the same way `get_claims_by_agent` was cross-checked directly against the same live conductor to confirm the bug wasn't HRR-specific. Fixed uniformly (`ActionHash::try_from` in place of `EntryHash::try_from` at all eight sites) and re-verified live: `get_claims_by_agent`, previously returning `[]` against three real claims from their own author, now returns all three. `get_critiques_for`'s own doc comment previously asserted the opposite of what the code actually did ("always an EntryHash in practice, since create_critique never converts it") — corrected in place, with the real story left in the comment rather than just deleted, matching this codebase's existing convention of documenting confirmed-wrong assumptions where they were made, not just silently fixing them.
  **Deliberately not built in this pass:** neighborhood binding — §2.5 is explicit that it's a separate, independent roadmap item, not an implied consequence of worldline binding shipping (shipped in its own pass, next bullet). `query_worldline_resonance` is a first increment of peer query support, not its final shape: it takes an `AgentPubKey` the caller already has (the same "no way to enumerate peers" limitation `AttestationPolicy`/`get_grounding_path` already live with), and an FFT-based O(n log n) convolution was deliberately skipped in favor of the current O(n²) direct sum — HRR_DIM=512 keeps that cheap enough for something that only ever runs locally, never in a validation hot path.
- [x] **Neighborhood binding shipped — §2.5's independent second HRR use case, and its own constraint table, both closed out.** New `build_neighborhood_binding(claim_hash)` compresses a Claim's local neighborhood — its direct `evidence_hashes` citations plus every `get_critiques_for` result — into a `NeighborhoodBinding`, reusing every HRR primitive worldline binding already shipped (`hrr_bind`/`hrr_superpose`/`hrr_cosine_similarity`), with its own versioned `binding_key` (`"hrr-neighborhood-v1;dim=512;pos=source_hash"`). Deliberately writes nothing to the DHT — §2.5's constraint table requires neighborhood binding be "a reading lens, never a second record," so this recomputes fresh from real data on every call rather than introducing a new persisted entry type; a caller who wants to reuse one caches it locally, which is what "runs locally" already means for worldline binding too. New `recall_neighborhood(corpus_payload, binding_key, candidates)` is the associative "what's near this claim" query: given caller-supplied `(hash, role)` candidates — not the binding's own already-labeled `source_hashes`, which would make the probe answer a question the caller already had the answer to — it scores each by correlating the corpus directly against that candidate's own bound-pair vector, the standard VSA "clean-up" membership test. Both mandatory constraints from §2.5's table are met structurally: `build_neighborhood_binding`'s output always carries its real `source_hashes`/`neighbor_kinds`, and every `NeighborRecall` echoes back the exact `source_hash` its score is about — never a bare number with nothing to check it against. Four new unit tests cover the pure math directly (role-symbol separation, hash-symbol determinism, a binding_key compatibility guard) plus the actual discrimination property recall depends on: a real member scores clearly above the same hash probed under the wrong role, and clearly above a hash that was never bound in at all.
  **Verified live, not just wired:** against the same real `hc sandbox` conductor, with a real `Evidence` entry, a real `Claim` citing it, and a real `Critique` targeting that claim all created live, `build_neighborhood_binding` correctly found exactly one Evidence neighbor and one Critique neighbor with a 2048-byte corpus; `recall_neighborhood`, probed with four candidates, scored the two real members at 0.72 (the critique, correct role) and 0.67 (the evidence, correct role) against 0.03 (the evidence hash probed under the wrong role) and −0.005 (a hash never bound in at all) — the exact discrimination pattern the unit tests predicted, confirmed against real Claim/Evidence/Critique data, not a fixture.
  **Not tested, by §2.5's own account:** the sybil-resonance property §2.5's constraint table names ("a probe over real, independently-created bindings should measurably fail to recall a claim whose only reinforcement comes from within its own sybil ring") is explicitly recorded there as an unverified design hypothesis, not a built mechanism — nothing above claims to test or guarantee it; it inherits whatever that property turns out to be from the same superposition math already in use, no new claim is made about it here.
- [x] **Peer HRR query support completed for neighborhood binding, closing the gap `query_worldline_resonance` already closed for worldline binding.** New `query_neighborhood_resonance(claim_hash, candidates)` collapses `build_neighborhood_binding` + `recall_neighborhood`'s two-step local pipeline into one call — "is X near claim C" in a single round trip, with no intermediate `NeighborhoodBinding` for the caller to fetch back and re-pass in. Unlike `query_worldline_resonance`, this takes no `AgentPubKey`: a Claim's evidence and critiques are ordinary public DHT data, readable by any agent via the exact same `get()`/`get_critiques_for` calls `build_neighborhood_binding` already makes — there's no agent-specific "whose neighborhood is this" question the way there is for a `WorldlineTrace`, so `claim_hash` alone is the only identity this needs. Still a reading lens, not a second record: builds the binding fresh on every call, same as `build_neighborhood_binding` itself. The actual scoring logic was extracted into a shared pure `score_neighborhood_candidates`, now the one function both `recall_neighborhood` and this call it — and now what `neighborhood_recall_scores_true_members_above_impostors`'s own test exercises directly, rather than a parallel reimplementation of the same probe. The two-step pipeline stays available for a caller who wants to cache one corpus and probe it repeatedly without rebuilding it each time.
  **Verified live:** against a real `hc sandbox` conductor, with a real `Evidence` entry and a real `Claim` citing it, `query_neighborhood_resonance` — called once, with no prior `build_neighborhood_binding` call — correctly scored the real evidence hash at a clean 1.0 (mathematically exact here, not approximate: with only one bound pair and no superposition noise, `hrr_superpose`'s normalization doesn't change direction, so `cosine_similarity(normalize(x), x) = 1.0` precisely) against −0.01 (same hash, wrong role) and −0.04 (an unrelated hash never bound in at all).

### Phase 4: Advanced Features
- [x] **Immune system (AntibodyPattern) shipped — §4.2's Biological → Digital mapping named this "deferred"; this is the first real increment.** New `AntibodyPattern` entry type: an agent's own recognition that some entry exhibits a known bad-faith *pattern* — deliberately a distinct type from `Critique`, not a rename of it. A `Critique` adjudicates a claim's *content* (Invariant #4's five typed receptor modes — is it true, well-reasoned, well-evidenced); an `AntibodyPattern` instead flags a *structural or behavioral* pattern (`AntibodyPatternKind`: `SpamFlood`, `SybilCluster`, `Plagiarism`, `CoordinatedManipulation`, `Impersonation` — each grounded in a pattern this design's own SWO/sybil-farming discussion, §2.3, already names) independent of whether the content itself is right or wrong. Conflating the two would blur a distinction this protocol needs: disagreeing with a claim is not an accusation of bad faith, and an accusation of bad faith is not, by itself, a claim that the content is false. `target`/`target_type` reuse `AnyLinkableHash`/`CritiqueTargetType` exactly as `Critique` does — an `AntibodyPattern` can point at anything a `Critique` can (Claim, Critique, Constitution, Membrane, or CritiqueSpecies), cross-checked against the DHT the same unspoofable way `validate_critique` already establishes. **Deliberately cannot target an `AgentPubKey` directly** — an antibody naming an agent, rather than a specific entry that agent authored, would function as exactly the canonical, comparative reputation mark on an *identity* Invariant #1 rules out, the same reasoning §2.3 already gives for why identity creation itself was never made to cost something. `rationale` is required non-empty, the same accountability requirement `Critique.content` already carries.
  New `publish_antibody_pattern`/`get_antibody_patterns_for` externs mirror `create_critique`/`get_critiques_for` exactly, including the same two-layer SWO temporal friction (coordinator-side pre-check + real, unbypassable DHT-side enforcement in `validate_antibody_pattern`, via the same `count_recent_actions_since_checkpoint` machinery every other rate-limited entry type in this codebase already uses). `get_antibody_patterns_for` is a raw, unfiltered read — never scores, ranks, or gates (Invariant #1) — the same "reading lens, caller decides what to trust" shape `AttestationPolicy`/`ConductancePolicy` already establish. `ToN4L` is implemented for `AntibodyPattern` too (a `(flags)`/`(is flagged by)` relation plus `pattern kind`, both newly registered in `n4l/arrows-epistemic.sst`), and `export_to_n4l` gained an opt-in `include_antibody_patterns` field on `N4LQuery`, matching `include_critiques`/`include_evidence`'s existing shape — this is now the ninth entry type with a real `ToN4L` impl. Two new unit tests cover the N4L cross-reference the same way `critique_to_n4l`'s own tests do: a claim-target and a critique-target (scale invariance) each resolve under the correct alias prefix. All 64 tests pass (62 + 2 new); both zomes build clean natively and for `wasm32-unknown-unknown`.
  **Verified live, not just wired — DHT through to the real N4L graph, not stopping at the coordinator zome.** Against a real `hc sandbox` conductor: created a real Claim, published a real `AntibodyPattern` flagging it (`SpamFlood`, with a real rationale), and confirmed `get_antibody_patterns_for` returns exactly that one pattern for the flagged claim (and none for an unrelated second claim created in the same run — scoping isn't accidental). Exported real N4L output via `export_to_n4l` with `include_antibody_patterns: true`, re-ran `sstorytime/setup.sh` to pick up the two newly registered arrows, and uploaded the export through the real `N4L -u` binary (`sstorytime/ingest.sh --wipe`) — clean upload, zero errors. Queried `serve.sh`'s `/searchN4L` endpoint directly and confirmed the flagged claim's own node carries a real `is flagged by` edge to the antibody pattern node, itself correctly showing `target type: Claim`, `pattern kind: SpamFlood`, `asserted by`, and `has dht hash` — the complete path from a live zome call through to a queryable graph edge, not just a string that happens to contain the right words. Fixture saved to `sstorytime/fixtures/live_antibody_export.n4l`.
- [x] **Synaptic plasticity — closed out as substantially already shipped, not built as a new mechanism this pass.** What this roadmap line asked for is exactly what `Reinforcement` + `get_effective_conductance` (§2.6, shipped in Phase 1) already deliver: a `SynapticLink`'s real, read-time strength genuinely changes over time — it rises when `reinforce_synaptic_link` is called, and drifts back down through `decay_factor`'s `2^(-elapsed/half_life)` otherwise, recomputed fresh on every read. The one thing that literally doesn't happen is mutating the `f32` stored in the `LinkTag` itself — a deliberate design choice (Holochain `LinkTag`s are immutable once written), not an oversight this roadmap line was pointing at.
  **One real gap was identified and deliberately left unbuilt, not missed:** every existing way to move effective conductance is either an active *positive* signal (`reinforce_synaptic_link`) or passive time-based decay — there is no active *negative* signal, the LTD-like inverse of the reinforcement (LTP-like) mechanism already built ("I looked at this and it doesn't resonate"). This was considered and rejected for this pass: an explicit "this doesn't resonate" link, wired into the same effective-conductance computation `AttestationPolicy`/`ConductancePolicy` already read from, would function as a disguised downvote on a critique's *strength* rather than its *content* — precisely the canonical, comparative signal Invariant #1 rules out, applied to conductance instead of an agent's own reputation. The typed `Critique` mechanism is this protocol's actual answer to "I disagree" (Invariant #4 — every critique is typed, not flattened to a single bit); adding a second, untyped, single-bit disagreement channel that happens to also move a number would undercut that, not extend it. If this needs to be revisited, it should be scoped as its own explicit roadmap item with its own Invariant #1 analysis, not folded into "synaptic plasticity" by default.
- [x] **Cross-domain critique links shipped — the first Phase 4 item, and the mechanism §2.3's "mesh topology between domains (cross-domain critique links)" line named but never built.** Nothing needed to change to make cross-domain critiquing *possible*: `Critique.target` has been `AnyLinkableHash` since the scale-invariant Critique work (§2.6), so an agent could already critique a Claim in a domain other than their own with zero validation changes required — Invariant #2's "no imposition" axiom means nothing here was ever going to gate that anyway. What was actually missing was the ability to *see* the mesh — a real, queryable answer to "which critiques in this domain came from agents whose own claims live elsewhere," rather than the metaphor sitting unbacked by any function. New read-only `get_cross_domain_critiques(membrane: AnyDhtHash) -> Vec<CrossDomainCritique>`, in the same reading-lens shape `get_grounding_path` already established: never scores, ranks, or gates anything (Invariants #1 and #2), just reports real structure. A critique counts as cross-domain if its author has authored at least one real Claim in a domain other than the one being critiqued into — a literal, directly checkable definition, not a fuzzier heuristic like "critiques mostly outside their home domain" (which would require defining "home domain" for an agent with claims in several, a question this design doesn't need to answer). `CrossDomainCritique` reports every *other* domain the critiquing agent has claims in, deduplicated — never the membrane's own domain, since that's not "cross" anything. The dedup/filter logic is a pure `distinct_other_domains` function, split out the same way `bridge_link_type_for`/`compute_effective_conductance` already separate pure logic from host calls — five new unit tests cover it directly: home-domain-only claims produce no result, repeats are deduped, first-seen order is preserved, no claims at all is the empty case, and an agent with claims in both the home domain and elsewhere reports only the elsewhere part. Per-author claim-domain lookups are cached within one call, the same `attestation_cache` pattern `get_discourse_health` already uses, since several critiques scanned together commonly share an author.
  **Verified live, not just wired.** Against a real `hc sandbox` conductor: one agent created a Claim in `DomainA`, a second Claim in `DomainB`, then critiqued the `DomainA` claim. `get_cross_domain_critiques` on `DomainA`'s membrane correctly returned exactly that one critique, with `critiquer_home_domains: ["DomainB"]` — and did *not* list `DomainA` itself, confirming the home-domain exclusion works on real DHT data, not just the pure unit tests. All 62 tests pass (57 + 5 new); both zomes build clean, natively and for `wasm32-unknown-unknown`.
- [x] **Token/cost layer — a mutual-credit ledger was built, live-verified, and then removed; the direction that replaces it is non-transferable regenerating capacity.** See `docs/metabolic-biosignalling-currency-brief.md` for the full account, which is kept precisely because what was learned is more valuable than the code was. The short version, in the order it landed. An entirely DHT-native mutual-credit ledger was built — `MutualCreditTransfer` (countersigned, so both parties must accept the same session, closing Holochain's real double-spend risk), `CreditBurn` (single-signer), and `get_credit_balance` with per-transaction demurrage — plus a burn-to-extend coupling to `SynapticLink` friction. **A live two-agent conductor pass found three defects that 96 passing unit tests could not**, all of which compiled clean: `create_entry` can never produce a countersigned entry (the app must build `Entry::CounterSign` itself — the commit *succeeded* as a plain single-signer entry and was caught only by this DNA's own `validate`, so the requirement held while the mechanism meant to satisfy it never ran); a chain in a countersigning session accepts the session entry and nothing else; and `to_app_option` silently returns `Ok(None)` for countersigned entries, so every balance read exactly 0 while everything else looked correct. All three live where pure, host-call-free unit tests structurally cannot reach — in what the *host* does with an entry, not what the app computes.
  **Then the layer was removed, for reasons that arrived in sequence.** The burn coupling turned out to be **unreachable** by any honest client — `create_critique` is the only caller of `create_synaptic_link`, `Critique` creation carries its own hard 20/hour cap with no burn tier, and that cap is checked first, so the paid tier opened at exactly the count where another `Critique` had already become impossible — and worse than inert, since the one client that *could* reach it (hand-crafting `CreateLink` actions) got ten extra links for burns nothing funded. Removing it made the protocol stricter. That left the ledger with **no consumer at all**, and exposed a third problem: `get_credit_balance` returned a canonical per-agent scalar, identical for every caller because the demurrage half-life is a protocol constant, over an agent set any client can enumerate with `get_membrane_members`. That is Invariant #1's leaderboard, prevented only by the protocol declining to sort rather than by construction — unlike `AttestationPolicy`, whose answers are caller-scoped and legitimately differ between observers. A defect with a fix argues for fixing; a defect in a mechanism with no consumer argues for removal — and those two facts decided it. A third reason was originally recorded and has since been corrected as overstated: that a checkable balance is *unachievable* on this substrate. It isn't. Countersigning put every transfer on both parties' chains, so a balance here was a chain-local fold of the same shape as the friction limits that work fine; what was missing was a bound on that fold (a running total validated inductively), not the possibility of one, and the fork-based double-spend that genuinely does need global consensus is an exposure friction already shares. See the docs brief §4.2. The removal stands without that reason.
  **What was proposed to replace it, and why it was then rejected too.** The successor named at removal time was non-transferable regenerating capacity: one per-agent budget, spent at differing rates by differing acts, refilling over time, unable to move between agents. The biology argued for it — cells do not trade ATP, metabolic energy is local, and when ATP itself crosses a membrane it *stops being energy and becomes signal* (purinergic signalling); this protocol's signalling layers are the parts that work, and the currency layer made energy itself transferable, the one thing metabolism does not do. **How far that licenses the metaphor is bounded deliberately:** it may rule mechanisms out; it has not earned the right to specify one, since letting a metaphor propose rather than veto is how the burn tier arrived in the first place. The docs brief §5.1 records that limit and one live tension it creates — the purinergic cascade *inverts* its signal (CD39/CD73 degrade ATP to adenosine, which acts on opposing receptors), while this protocol deliberately has no inverting signal at all, §9's "synaptic plasticity" item having rejected one as a disguised downvote under Invariant #1. Noticing the correspondence is not evidence for building it. It also dissolved every technical problem the ledger had: no transfers means no double-spend and no global balance, and it never needs to answer a question about another agent, so it has no leaderboard surface at all. **It was nevertheless not built**, once the question it depended on was actually answered: *which act should cost more than another, that separately tuned flat caps cannot already express?* Nothing did. The protocol already differentiates sharply — `AttestationGrant` at 5/week plus a 30-day tenure bar against `Reinforcement` at 40/hour is roughly a 1000× differential — so capacity would re-encode a working judgment while adding **substitutability**, which is a defect here rather than a feature: these caps do not ration a shared resource, they each bound a distinct flooding surface (critique-flooding at 20/hour, conductance-farming at 40/hour), and letting unspent allowance for one become extra allowance for another means every bound becomes its own limit plus whatever was declined elsewhere. That is structurally the same failure as the burn tier — buying past a limit undermines what the limit protected — and building it immediately after removing that tier would have been the wrong lesson. The finer within-type pricing it would enable (costlier cross-domain critique, costlier critique of a `Constitution`) is pricing this protocol should actively not want, chilling critique exactly where Invariant #2 and governance most need it. Burst tolerance, the one thing rolling windows genuinely cannot express, is a property of bucket shape rather than of unified budgets, and can be had per-limit without any substitutability if it is ever actually wanted. **The cost model is therefore flat per-act caps plus accountability (`Constitution`/`required_promises`) plus vouching (`AttestationGrant`) — the model that already existed.** One apparent asymmetry surfaced while answering the question, was investigated, and turned out not to be one: `create_claim` carries no friction while `Critique` is capped at 20/hour. Described as "the protocol rate-limits disagreement but not assertion" that reads like a value judgement about speech acts, and it was briefly recorded that way here — but the mechanism encodes something else entirely. Friction applies to acts that write onto a base another agent owns or that move a shared signal, and to nothing else: `Critique`, `SynapticLink` and `AntibodyPattern` all attach to someone else's target, `Reinforcement` moves a conductance value others read, `AttestationGrant` writes about another agent into a membrane's trust graph. `Claim`, `Mew`, `Retraction`, `Constitution` and `Evidence` are unlimited because each only extends its own author's anchor. `Critique`'s cap in particular exists to close a bypass of `SynapticLink`'s — every critique creates a conductance edge — not because critique is held to be costlier speech. **That is Invariant #2 (no imposition) expressed as rate limits: fill your own shelf freely, writing on someone else's shelf is metered.** Left unchanged deliberately. Claim-flooding remains possible and pollutes the unfiltered `get_claims_by_domain` listing, but the correct shape of a fix would be a read-layer lens there — the containment strategy §2.3 already describes — not friction on the generative act, and no such flood has been reported on a protocol with no deployed network. **§2.3 now states the other half of this explicitly**, because for a long time only this entry said it: containment is a property of *traversals*, and an index read is not a traversal, so the by-domain listing is exactly where it does not reach. `scripts/live-verify/friction-limits.mjs` stands guard on the one property that must not regress: throughput is not purchasable by any mechanism.
  **A dead run instruction survived that removal through 75 commits and 36 merged PRs, and is fixed here.** Removing the ledger correctly deleted this item's own account of `scripts/live-verify/credit-transfer.mjs` — but §6.6, in the *Build & Run Instructions*, still told the reader to run that file against a live conductor, and it no longer exists. Two occurrences, one swept and one missed. The shape is worth naming because it is not a typo: the same fact lived in two genres, a **changelog** entry describing what was done and an **operating instruction** telling someone what to do, and the removal pass only looked in the genre it was editing. A stale changelog entry is merely wrong about history; a stale instruction sends the next person to a file-not-found in the section they are most likely to be following literally. Checked exhaustively rather than by eye this time — every path-like token in §6, and then in every tracked markdown file outside the historical brief, resolved against the filesystem. This was the only dead reference. **The `docs/` brief keeps its references to `credit-transfer.mjs` and `burn-friction.mjs` deliberately** — it opens with a banner stating the layer was built, verified and removed, so its mentions are past-tense record of verification that really happened, which is the one genre where naming a deleted file is correct.

  **A "cascading" trust extension built alongside the ledger was removed with it.** `WeightedAttestationPolicy`/`get_attestation_weight` added transitivity and epoch decay to the existing `AttestationPolicy` walk, borrowing two of MeritRank's three mechanisms (arXiv 2207.09950); SourceCred and EigenTrust were investigated and ruled out immediately, since a single canonical score per agent is exactly what Invariant #1 forbids. What condemned the graded version was a defect of its own, not the ledger's: it returned a number that could differ between two callers passing **identical** inputs, because `weighted_direct_attesters_of` read links in unsorted `get_links` order and a shared first-path-wins `visited` set then decided which paths contributed. That is *undeclared nondeterminism* — a different and worse thing than `is_agent_attested`'s deliberate caller-scoping, where observers differ because they **chose different roots**, which is precisely what Invariant #1 intends. The defect was fixable (sort the traversal, memoize per node-and-depth), so this was a judgement about unused code rather than a condemnation: the function had no caller, had never been run against a conductor, and existed to serve the currency layer's cascading-trust story, which was itself removed — so the fix, a live verification pass, and a re-decision on its MeritRank framing would all have been spent on code nobody called. `is_agent_attested` continues to answer the trust question in a form that is used, correct, and caller-scoped. A graded variant, if wanted later, should be shaped by the caller that wants it and built deterministic from the start; the reasoning is preserved in the docs brief §4.4.
- [x] **Mobile UI for practitioners shipped — first increment, `mobile-ui/`, see its own README for the full account.** A mobile-responsive web app (installable as a PWA) connecting directly to a conductor's Admin/App WebSocket APIs from the browser, using the same admin-auth flow `bridge/src/index.ts`'s `HolochainClient#connect` already established (issue an app auth token, authorize zome-call signing credentials per cell) — a real, working shape for developing against a practitioner's own local conductor, explicitly **not** the production multi-tenant auth model (a real deployed hApp UI is normally loaded by the Holochain Launcher, which never exposes the Admin API to UI code at all — documented as a deliberate simplification, not a hidden one, in `mobile-ui/src/holochain.ts`'s own header comment). Vanilla TypeScript + Vite, no UI framework — this codebase's established minimal-dependency preference (see the HRR section's own reasoning) applied to the UI layer too, appropriate at this screen count. Scope of this first increment: browse `Claim`s by domain, publish a `Claim`, view and add typed `Critique`s on a claim, with the conductor connection config persisted in `localStorage`. Membranes, discourse health, AntibodyPatterns, and HRR queries are real gaps, not oversights, left for a later pass.
  **A real, previously-invisible bug was found and fixed by actually running this in a browser, not just building it.** Node's `ws` client sends no `Origin` header by default, which is why `bridge/src/index.ts` passes an explicit `wsClientOptions.origin` — but a browser's native `WebSocket` constructor treats its second positional argument as a `protocols` list (string or array of strings), not an options bag, so passing the same `wsClientOptions` object here failed immediately with `Failed to construct 'WebSocket': The subprotocol '[object Object]' is invalid.`, before any connection was even attempted. Invisible to `tsc --noEmit` (a runtime browser-API mismatch, not a type error) and to every build-time check — caught only by actually connecting a real browser to a real conductor. A browser's native WebSocket sends a real, truthful `Origin` on its own regardless (and gives no way to override it from JS at all), so the fix was simply not passing `wsClientOptions` in this client.
  **Verified live, not just built:** every screen (Connect → Browse → New Claim → add Critique → config persists across reload) was driven end to end by a real, Playwright-controlled Chromium (the system's own `/usr/bin/chromium`, not a bundled download) against a real `hc sandbox` conductor — ten checks, all passing, run against both the Vite dev server and the actual production `dist/` build via `vite preview`, confirming the fix above holds in the real shipped artifact and not just the dev server's own module graph. A real `Claim` was published, appeared correctly in the browse list with its confidence level, and a real `Critique` added to it rendered with the correct mode and content — the complete practitioner loop, against real DHT data, not a fixture. Screenshotted at a 390×844 (iPhone-class) viewport to confirm the layout actually reads as mobile, not just responds to a media query in principle — one real layout defect surfaced this way (the header title wrapped awkwardly against the connection-status text at that width) and was fixed, re-verified against the same ten checks afterward.

### Phase 5: Generalization
- [x] **THE PRIMARY BROWSE PATH WAS CHAIN-LOCAL — five reads could not see other agents at all; two are now fixed.** Found while scoping the critique-taxonomy UI, proven with two real agents, and the most consequential defect this project has surfaced to date. Now specified in `SPEC.md` §10.0.

  `get_claims_by_domain` is built on `query(ChainQueryFilter)`, which by Holochain's definition scans **the calling agent's own source chain and never the DHT**. So **on any network with more than one agent, browsing a domain returns only your own claims.** For a protocol whose entire purpose is independent agents cross-checking one another's disclosures, that is close to a contradiction of the premise: §4.3's account requires agents to *find* each other's claims in order to critique them, and the ordinary entry point cannot.

  The same shape affects `get_critiques_by_mode`, `get_membranes`, `get_all_critique_species` and `get_all_constitutions`. So the "shared, evolving vocabulary of critique types" that the taxonomy roadmap item describes is in fact each agent's private list, and `domains/bootstrap.mjs`'s 11 seeded `CritiqueSpecies` are visible only to the agent that ran it.

  **The data is not missing — only unfindable.** Others' claims are fully present on the DHT, gossiped and reachable: `get_claims_by_agent` (link-based) retrieves the very same entries the domain read cannot see. Nothing is lost; there is simply no by-domain index.

  **Why it survived this long, which is the part worth learning from.** Every conductor this project has verified against ran exactly one agent, and on one agent a chain query and a DHT query are behaviourally identical. Both shapes take a filter and return `Vec<Record>`; nothing in a signature distinguishes them. Every live-verification harness in `scripts/live-verify/`, all of them genuinely exercising a real conductor, was structurally incapable of noticing — this is the sharpest instance yet of the pattern §9 keeps recording, where correct-looking code is fine in the environment it is tested in and wrong in the one it is for. It is the same family as the Launcher bug (an admin-auth flow that worked everywhere except where it would actually ship), one layer deeper.

  **Proven, not inferred:** `scripts/live-verify/read-scope.mjs` installs a second agent on the same conductor and pairs every chain-local read with a link-based read of the *same* entry by the *same* agent at the *same* moment — `get_claims_by_agent` returns the claim while `get_claims_by_domain` returns nothing, `get_agent_constitution` finds the constitution while `get_all_constitutions` does not. That pairing is what rules out "not yet gossiped" and turns an observed zero into evidence. Twelve checks, three of them controls.

  **And since confirmed on a real network, which is where this claim was always actually about.** The pairing above is an indirect answer to "not yet gossiped" — a good one, made necessary by there being no network to gossip over. `scripts/live-verify/real-gossip.mjs` now answers it directly: on two conductors demonstrably exchanging claims in both directions, `get_all_constitutions` on one still returns only its own. See the multi-node networking entry below.

  **THE FIX, and the two design decisions inside it.** `create_claim` now writes a `DomainToClaim` link from a domain anchor (`Path::from("domain_<name>")`), and `get_claims_by_domain` reads that index instead of the caller's chain. `create_critique_species`/`get_all_critique_species` got the same treatment via a single `TaxonomyToSpecies` anchor, because that read blocked the taxonomy UI this was found while scoping.

  *Not `MembraneToClaim`*, the declared-but-unused link type that looked like the obvious candidate. A Claim's `domain` is free text and a Membrane need not exist for it — the practitioner UI publishes into unfounded domains as a matter of course — so indexing by Membrane would have left exactly those claims unfindable: the same bug with extra steps. A domain anchor covers every claim regardless.

  *No chain-query fallback*, deliberately, and this is the decision worth keeping. Unioning the link read with the old query looks like belt-and-braces and would in fact restore the exact blindness that hid the bug: on a single-agent conductor the fallback returns your own claims whether or not the index works, so a broken index would go on passing every test forever. The read is link-only so that a failure to index is a failure someone can see.

  **An index is only worth reading if it cannot be poisoned**, so validation enforces three properties rather than trusting `create_claim`: the target must resolve to a real `Claim`; the base anchor must be the one that claim's *own declared domain* derives (or any claim could be filed under any domain — the same failure arriving by another route); and the link author must be the claim's author (§5.2, since a third party filing others' claims is bounded by nobody's friction budget). All three are proven refused, live, through a new `attempt_false_domain_index` prober in the same spirit as `attempt_unaccountable_membrane` — and each refusal is confirmed to come from **DHT validation**, not a coordinator guard, which is the distinction PR #44's audit established as the only one that counts.

  **Verified live with two agents:** `scripts/live-verify/domain-index.mjs`, 22 checks. Both agents see both claims in a shared domain; an unused domain reads empty rather than erroring; all three poisoning attempts are refused by validation; the index is confirmed unchanged afterwards; and — the taxonomy's real test — agent 2 adopts a species agent 1 proposed and the adoption count reads 1, which is the shared vocabulary actually being shared. `read-scope.mjs` was updated to assert the *corrected* behaviour for the two fixed reads rather than being retired, so it stays the live map of `SPEC.md` §10.0 and goes red if either index regresses. 77 unit tests still pass (67 coordinator + 10 integrity).

  **Three reads remain chain-local, deliberately:** `get_critiques_by_mode`, `get_membranes`, `get_all_constitutions`. Each would be one global index over an unbounded, ever-growing set, and whether that firehose should exist at all is a real design question — unlike "the claims in this domain" and "the vocabulary of critique types", which are bounded and obviously wanted. Named in `SPEC.md` §10.0 rather than left to be rediscovered. *(Two, as of the entry at the end of this section: the question is answered per function and `get_membranes` is now indexed. Treating the three as one class is what kept it open.)*

  **Migration:** there isn't one, and there cannot be. Changing the integrity zome changes the DNA hash, so a fixed conductor is a different network from a pre-fix one — Holochain offers no in-place migration across that boundary. For a protocol with no deployed network this costs nothing today; it is recorded because it will not be free later, and `SPEC.md` §11's own note that no protocol version or migration path is defined is now a gap with a worked example attached.
- [x] **Protocol specification document shipped — `SPEC.md`, at the repo root.** Deliberately a different genre from this document: `README.md` is the narrative account (the *why* — philosophy, code walkthrough, changelog); `SPEC.md` is the precise, implementation-agnostic *what, exactly* — every entry type's field-level schema, every link type's real base→target direction and tag content, every validation rule (author binding, referential integrity, the scale-invariant target cross-check, SWO temporal friction's exact windows/counts), the Ten Invariants restated as binding conformance requirements, the HRR encoding scheme (dimension, symbol derivation, both versioned `binding_key` strings), the N4L export mapping, and a complete zome function reference (51 externs) — precise enough that an independent implementation, in a different language or off Holochain entirely, could target compatibility without reading a line of this project's Rust.
  **Verification, for a document, meant something different here: not build/test, but line-by-line cross-checking every claim against the actual source rather than against memory of it** — the same discipline this project applies to code, applied to documentation instead. That pass caught and fixed six real, would-have-been-wrong claims before publishing: `CritiqueToSpecies` and `SpeciesToParent`'s *names* both read as the inverse of their actual `create_link` base→target direction (verified from the real call sites, not inferred from the name); `CritiqueToEvidence`, `ClaimToEvidence`, and `MembraneToClaim` are declared in `LinkTypes` but never actually created or read by any current coordinator function — an easy, plausible-sounding mistake to make from the enum alone, caught only by grepping for real usage; `ClaimToRetraction` turned out to serve two distinct semantic purposes depending on which entry is its base, undocumented anywhere before now; and `AgentToMembrane`/`AttestationGrant`'s link targets and tag contents were subtly different from what a first pass assumed (an agent *anchor*, not a raw `AgentPubKey`, for the former; a real membership-action hash carried in the tag, not an empty tag, for the latter). `SPEC.md` states the corrected, verified facts and flags the naming/direction mismatches explicitly so a future reader doesn't repeat the same inference.
  **Not done in this pass, stated in the document itself** (§11): no automated check keeps `SPEC.md` in sync with `dna/` as the implementation evolves — it is a manually maintained snapshot of the commit noted at its own top, and there is no protocol-wide version number or migration path defined for a genuinely breaking future change. Both are named as real, open gaps in the spec's own text, not silently left unstated.
- [x] **New domain templates shipped — `domains/`, see its own README for the full schema.** Nothing in `dna/` is domain-specific (a `Membrane.domain` is a plain `String` — see `SPEC.md`), so this isn't new zome code: it's a template format plus a bootstrap tool (`domains/bootstrap.mjs`, same admin-auth connection flow `bridge/src/index.ts`/`mobile-ui/src/holochain.ts` already est