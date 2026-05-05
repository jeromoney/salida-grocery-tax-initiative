# Salida Grocery Tax Initiative

A campaign to place a ballot measure before City of Salida, Colorado voters that eliminates the **City Sales Tax** on **Food for Home Consumption**. The campaign's deeper purpose is **public education on tax progressivity** — using the regressive nature of grocery sales tax as the concrete case study to teach the difference between progressive, flat, and regressive taxes.

> **Note**: This project originally targeted Chaffee County (see superseded sections in `docs/adr/`). It was redesigned at Q18 to target the City of Salida instead, after precedent research revealed that (1) Salida is a statutory city using a different and easier petition path under Title 31, (2) signature requirements collapse from ~600 to ~125–150, and (3) the Loveland (Nov 2023) precedent transfers more cleanly to a city-level effort.

## Core thesis

A **sales tax on groceries is a regressive tax**: it consumes a larger share of low-income household budgets than high-income ones, because food spending does not scale linearly with income. The campaign uses this concrete instance to teach voters the broader vocabulary of tax structure: **progressive** (rate rises with income), **flat** (single rate regardless of income), and **regressive** (effective rate falls as income rises). Winning the ballot measure and moving public understanding of progressivity are *both* defined as success.

## Language

**City Sales Tax**:
The 3.0% sales tax levied by the City of Salida. **This is the layer The Initiative targets.**
_Avoid_: "the sales tax" (ambiguous — Salida shoppers pay state + county + city stack)

**County Sales Tax**:
The 2.75% Chaffee County sales tax that also applies to Salida sales (out of scope for this initiative).
_Avoid_: "Chaffee tax", "county tax"

**State Sales Tax**:
Colorado's 2.9% state rate, which already exempts groceries.

**Food for Home Consumption**:
The category exempted from City Sales Tax under The Initiative. Defined by reference to C.R.S. § 39-26-707 — functionally aligned with SNAP-eligible food. Excludes prepared/hot foods, restaurants, alcohol, tobacco, vitamins, pet food.
_Avoid_: "groceries" (colloquial — use only in messaging, not in ordinance text)

**The Initiative**:
The single ballot measure being pursued in Salida to eliminate the **full 3.0% City Sales Tax** on **Food for Home Consumption**, including the portion currently dedicated to the **Streets Fund**.
_Avoid_: "the proposition", "the measure" (use consistently)

**Streets Fund**:
The internal City of Salida fund that receives ~32% of City Sales Tax revenue (~0.96 percentage points of the 3.0%), legally restricted to construction, operation, maintenance, and repair of city streets and street-related infrastructure. **The Initiative reduces revenue flowing into this fund proportionally to the grocery share of taxable sales.** Whether the 32% allocation is voter-entrenched or a city-policy allocation is an open legal question requiring counsel review.

**Statutory City**:
A municipality governed under Colorado's Title 31 (C.R.S.), as opposed to a home-rule city operating under a voter-adopted charter under Article XX of the Colorado Constitution. **Salida is a statutory city** (verified against the Colorado Municipal League's home rule matrix). This determines the citizen-initiative procedural path.

**Citizen Petition**:
The C.R.S. § 31-11-101 et seq. process for placing a measure on the ballot in a Colorado statutory municipality. Signature requirement: **5% of votes cast for Secretary of State in Salida at the previous general election** (~125–150 valid signatures estimated). After submission, City Council either adopts the ordinance directly or refers it to the ballot — they cannot block.

**Designated Representatives**:
Two registered Salida electors named on the **Citizen Petition** as official representatives of record. Required by C.R.S. § 31-11-105. **Currently unresolved** — only the originator is identified.

**Audit Trail**:
The public record of prompts, AI outputs, and human decisions maintained throughout the campaign. Treated as a campaign asset, not internal workpapers.

**Progressive Tax**:
A tax whose effective rate rises with the taxpayer's ability to pay (e.g., federal income tax brackets).

**Flat Tax**:
A tax with a single rate applied uniformly regardless of income (e.g., Colorado's 4.40% state income tax).

**Regressive Tax**:
A tax whose effective rate falls as income rises, because the taxed activity consumes a smaller share of higher incomes. **Sales tax on Food for Home Consumption is the canonical regressive tax** and the case study at the heart of The Initiative.

## Relationships

- **The Initiative** modifies only the **City Sales Tax**, not **County Sales Tax** or **State Sales Tax**
- **The Initiative** exempts only **Food for Home Consumption** — all other taxable goods continue to be taxed at the full 3.0% City Sales Tax rate
- After **The Initiative** passes, food sold for home consumption in Salida is taxed at: 0% state + 2.75% county + 0% city = **2.75% total** (down from 5.75%) — the full 3.0% City Sales Tax goes to zero on food, including the Streets Fund portion
- Salida is a **Statutory City**, so **The Initiative** uses the C.R.S. § 31-11-101 path, not the charter-amendment path Loveland used or the C.R.S. § 30-11-103.5 county path
- **Food for Home Consumption** mirrors the state's existing exemption category, so retailer POS systems already segregate these items at the register

## Target election

**November 2, 2027** (Colorado coordinated odd-year election).

## Critical-path calendar

| Phase | Window | Milestone |
|---|---|---|
| Drafting & infrastructure | May 2026 – Aug 2026 | Public GitHub repo + GitHub Pages site live; Audit Trail published; petition draft v2 (Salida-scoped) in repo |
| Public education kickoff | Sept 2026 onward | First op-ed in Mountain Mail and/or Ark Valley Voice |
| Issue Committee formation | ~Sept 2026 | Register with the Salida City Clerk under Colorado campaign-finance law (triggered by ~$200 in expenditures or contributions) |
| Fundraising | Sept – Dec 2026 | Raise ~$5K–$10K total (legal review, printing, site, modest event budget) |
| Counsel engagement | ~Jan 2027 | Engage Colorado election counsel for petition review (gated on fundraising) |
| Designated Representatives | by Feb 2027 | Second registered Salida elector recruited and named |
| Petition form approval | ~March 2027 | Submit petition to Salida City Clerk; circulation clock starts on approval (180 days under Title 31) |
| **Signature circulation** | **April – mid-July 2027** | Target: **300–400 collected** vs. ~125–150 required (5% of Salida SoS turnout). Validity buffer ~75% |
| Submission & verification | ~July 2027 | City Clerk verifies signatures; cure period if needed |
| Council action | within 20–60 days of certification per Title 31 | Council either adopts ordinance directly OR refers to ballot (cannot block) |
| Ballot certification | early Sept 2027 | Measure certified for the November ballot |
| Final education push & GOTV | Sept – Nov 2, 2027 | Community events, closing op-ed, election-day push |
| Election | **Nov 2, 2027** | Voters approve The Initiative (or Council pre-adopted, ending the ballot phase) |
| Effective date | **Jan 1, 2028** | Self-executing exemption takes effect; retailer POS reconfiguration complete |

## Campaign organization

**Solo originator** (one registered Salida elector) operating without a formal entity until campaign-finance thresholds require an Issue Committee. A second Designated Representative will be recruited from the originator's personal network of registered Salida electors before petition filing.

### Originator background (publishable under radical-transparency posture)

- Healthcare professional
- Volunteer with Chaffee County Search and Rescue
- Former employee of Oveja Negra (Salida-based bikepacking gear company)
- Former U.S. Census enumerator

The originator views their background as "fairly irrelevant." Flagged for revisit — under the AI-authored, radical-transparency posture, the originator's bio is necessarily part of the public record, and SAR + Salida-small-business + Census ties are credibility-positive in Salida specifically.

## Funding posture

The campaign requires fundraising **before** legal counsel can be engaged. Paid private Colorado election counsel is the chosen path for petition review (estimated spend $2K–$5K), but engagement is gated on a fundraising step. Pro bono outreach to public-interest legal organizations (e.g., Bell Policy Center) is a parallel inquiry. Crossing the $200 expenditure or contribution threshold triggers Issue Committee registration with the Salida City Clerk under Colorado campaign-finance law. Donations collected via Donorbox embedded on the campaign site, with the donor list publicly committed to the Audit Trail (subject to legally-appropriate redaction).

## Form of the enacted law

**The Initiative**, on voter approval (or Council pre-adoption), becomes a self-executing amendment to the Salida Municipal Code's sales tax chapter. The amendment exempts sales of **Food for Home Consumption** (as defined in C.R.S. § 39-26-707) from the **full 3.0% City Sales Tax** — including the portion currently allocated to the **Streets Fund**. **Effective date: January 1, 2028.** **No sunset.**

The fiscal effect on the Streets Fund is acknowledged and accepted: the campaign's position is that road maintenance is a legitimate municipal expense but should not be funded via a regressive tax on food.

## Fiscal posture

The campaign **does not propose a revenue offset**. The argument is structural: this tax should not exist on food in the first place, and the city can absorb the loss within ordinary revenue growth and operational adjustments. This posture aligns with the educational frame — the question being put to voters is structural (what *kind* of tax is appropriate on necessities), not transactional (what *trade* are we proposing). The Loveland 2024 precedent (Measure 2E backfill defeated 68%–32%) confirms voters reject replacement taxes after grocery exemptions, so an offset would be politically disastrous regardless.

## Fiscal context (Salida)

City and shared County sales tax accounts for **65.7% of operating revenue** in Salida's General/Streets/Capital Improvement/Economic Development funds (41.1% of total city revenue per the 2025 budget). The City projects ~3% annual sales tax growth. Specific City Sales Tax revenue dollar figure for 2025 has not yet been extracted from the city's open-budget portal — flagged as research dependency before petition filing. The estimated revenue exposure of The Initiative (3.0% × ~8–12% grocery share of taxable retail sales in a tourism-dominant city) needs to be calibrated against the actual City budget; expect a meaningfully smaller absolute number than the original Chaffee County estimate.

## Precedent in Colorado (see `research/precedent-colorado-grocery-tax-repeals.md`)

- **Loveland (Nov 2023)**: Citizen petition (charter amendment route — home-rule city) repealed 3% city grocery tax. Passed **65% YES**. Closest policy precedent; legal mechanism differs because Loveland is home-rule.
- **Loveland (Nov 2024)**: City-referred replacement tax (Measure 2E) **FAILED 68% NO**. Direct evidence supporting our "no offset" posture.
- **Parker (2024)**: Citizen-led repeal effort *stalled* at ~800 of 6,800 signatures. Solo-organizer failure mode — flagged for our own circulator strategy. Salida's much smaller signature requirement (~125–150) materially mitigates this risk.

## Streets Fund rebuttal frame

The strongest single line of opposition is "you'll make the potholes worse." The campaign answers this with a sequenced, three-layer rebuttal — never improvise on this question:

1. **Principle (lead)**: "Salida deserves good roads, and Salida deserves a fair tax structure. Funding roads on the backs of grocery shoppers — including low-income families — is unjust regardless of the road outcome. The structural question is whether necessities should be taxed at all, not whether streets are valuable."
2. **Facts (when pushed)**: The actual annual revenue impact on the Streets Fund is approximately [TBD — fill in once verified]. Quote the published math from the campaign repo. The Streets Fund's larger funding picture continues largely intact.
3. **Alternatives (only if asked "then how would you fund roads?")**: Non-regressive options exist — increased property tax mill levy (with senior/disabled exemption), higher vehicle registration fees, impact fees on new development, state grant pursuit. Offer as ideas, not as part of The Initiative. Never lead with these.

Sequencing matters. Lead with principle. Retreat to facts. Only then offer alternatives. Inverting the order converts the campaign into a competing-tax-proposal fight, which is the wrong terrain.

The campaign deliverable is `messaging/streets-fund-qa.md` — one page, distributed to every volunteer circulator and supporter; ship by petition launch (April 2027 at latest).

## Voter education channels

The progressivity lesson is delivered through a sequenced, multi-channel mix:

1. **Campaign website** — central asset, hosts the Audit Trail and an interactive progressivity calculator
2. **Op-ed series in the Mountain Mail and Ark Valley Voice** — three to five pieces; primary channel for reaching odd-year Salida voters
3. **Printed one-pager + petition booklet** — every signature-gathering interaction doubles as a teaching moment
4. **In-person community events** — Tax 101 sessions at coffee shops, the Salida Regional Library, the SteamPlant, farmers' market; reinforce other channels and generate local press

## Public narrative angle

**The Initiative is positioned as the first AI-authored, human-sponsored citizen ballot measure** — petition language, fiscal analysis, and strategic plan primarily generated by an AI model under direction and final approval of the human originator. The campaign's distinguishing public claim is **radical transparency**: every AI-generated artifact is published alongside (1) the prompt that produced it, (2) the human reviewer's accept/modify/reject decision, and (3) the reasoning. This converts "did a chatbot write your tax law?" from an attack into a verifiable audit trail.

## Campaign infrastructure

A single **public GitHub repository** is the campaign's source of truth. It contains the Audit Trail, all AI conversations, petition drafts, fiscal analyses, op-ed drafts, ADRs, and this CONTEXT document. The voter-facing **campaign website** is rendered from the same repo via GitHub Pages. Git commit history serves as evidence of the campaign's transparency claim.

## Out of scope (explicitly)

- Chaffee County Sales Tax (2.75%) — see ADR-0007 for sequencing rationale; potential follow-on campaign
- Buena Vista, Poncha Springs, unincorporated Chaffee — out of jurisdiction for The Initiative
- State sales tax (already exempts groceries)
- Special district taxes

## Flagged ambiguities

- "groceries" used colloquially in messaging but legally framed as **Food for Home Consumption** (C.R.S. § 39-26-707).
- "Salida tax" was used initially to mean either city or stacked rate — resolved: **City Sales Tax** = the 3.0% city layer only.

## Open dependencies

- Verify Salida's actual SoS turnout (Nov 2022) to nail down the exact signature requirement under § 31-11-104
- Extract specific 2025/2026 City Sales Tax dollar revenue from Salida's open-budget portal
- Estimate grocery share of Salida taxable retail sales (note: tourist-heavy economy may push this lower than typical)
- Counsel review of C.R.S. § 31-11-101 et seq. petition compliance and Salida-specific Clerk's office practices
- Recruit second Designated Representative (registered Salida elector)
- Recruit volunteer circulator team (target 5–8 by Feb 2027)
