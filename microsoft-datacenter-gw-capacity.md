# Microsoft Datacenter Power Capacity (GW): Current, Historical, and Pipeline

**Prepared:** July 16, 2026
**Audience:** Investment professional
**Method:** Multi-source web research; each central claim was adversarially fact-checked by a 3-reviewer panel against the cited primary source. Claims marked **[verified 3-0]** survived unanimously. Claims marked **[unverified]** were extracted from named sources but their verification pass did not complete — treat as sourced-but-unaudited.

---

## 1. The headline problem: Microsoft discloses no total GW number

Microsoft has never published its total datacenter power capacity. Every "Microsoft has X GW" figure in the market is an estimate. What Microsoft *does* disclose, and what third parties measure, lets you triangulate it from three independent directions:

1. **Earnings-call capacity additions** (quarterly GW soundbites, started FY25)
2. **Audited electricity consumption** (annual Environmental Data Fact Sheet, in MWh)
3. **Bottom-up site models** (SemiAnalysis et al., built from permits/satellite/property records)

---

## 2. Best estimate today (mid-2026)

**~8–10 GW of total operational facility capacity**, of which roughly 4.5–5 GW is being drawn on average at any moment.

Triangulation:

- **From company guidance:** On the FY26 Q3 call (April 2026), Nadella said Microsoft "added another gigawatt of capacity this quarter, and remain on track to double our overall footprint in just two years." **[verified 3-0]** Adding ~1 GW/quarter (~8 GW over 8 quarters) while calling that a doubling implies a current base of roughly **8 GW**.
- **From audited consumption:** FY25 (ended June 30, 2025) company-wide electricity was **37.03 TWh → ~4.2 GW average continuous draw**. **[verified 3-0]** At a typical 50–65% utilization of installed facility capacity, that implies ~6.5–8.5 GW installed as of mid-2025; adding the ~2 GW disclosed since (FY26 Q2 + Q3, plus an undisclosed Q1) lands at **~8–10.5 GW by mid-2026**.
- Both methods converge on the same range independently.

**IT load vs facility power:** Microsoft's FY25 global average datacenter PUE was **1.17** **[verified 3-0]**, so ~8–10 GW facility capacity ≈ ~6.8–8.5 GW critical IT load. Note Microsoft's earnings-call GW figures do not specify which basis they use; SemiAnalysis quotes critical IT power.

---

## 3. Capacity at different points in time

### 3a. Audited anchor: implied average power draw (company-wide electricity ÷ hours/year)

Source: Microsoft Environmental Data Fact Sheets (2025 and 2026 editions, Deloitte-assured). **[verified 3-0]** This is consumption (average load) across all Microsoft operations — datacenters dominate. It is a *floor* for installed capacity, not capacity itself.

| Fiscal year (ends June 30) | Electricity (TWh) | Implied avg draw | YoY growth |
|---|---|---|---|
| FY20 | 10.77 | ~1.2 GW | — |
| FY21 | 13.62 | ~1.6 GW | +26% |
| FY22 | 18.15 | ~2.1 GW | +33% |
| FY23 | 23.57 | ~2.7 GW | +30% |
| FY24 | 29.83 | ~3.4 GW | +27% |
| FY25 | 37.03 | ~4.2 GW | +24% |

A ~28% CAGR; electricity intensity rose from 75 to 122 MWh per $M revenue FY20→FY24, i.e., the buildout is outpacing revenue growth. **[verified 3-0]**

### 3b. Company-disclosed capacity additions (nameplate)

| Period | Disclosed addition | Source |
|---|---|---|
| FY25 (July 2024–June 2025) | **>2 GW** | Nadella, FY25 Q4 call **[verified 3-0]** |
| FY26 Q2 (Dec 2025 qtr) | **~1 GW** | Nadella, FY26 Q2 call **[verified 3-0]** |
| FY26 Q3 (Mar 2026 qtr) | **~1 GW**; "on track to double overall footprint in two years" | Nadella, FY26 Q3 call **[verified 3-0]** |

Current run-rate: **~3–4 GW of additions per year, accelerating.**

### 3c. Largest owned campuses (FY25, sizeable individually)

From the FY25 per-location electricity table (owned datacenters only) **[verified 3-0]**:

| Campus | FY25 electricity | Implied avg draw |
|---|---|---|
| Boydton, VA | 3.11 TWh | ~355 MW |
| Des Moines, IA | 2.15 TWh | ~245 MW |
| San Antonio, TX | 1.44 TWh | ~165 MW |
| Quincy, WA | 1.38 TWh | ~158 MW |
| Dublin, Ireland | 1.31 TWh | ~149 MW |
| Hollands Kroon, NL | 1.29 TWh | ~147 MW |

Key structural fact: the owned-site table sums to only **~15.9 TWh, ~43% of the 37.0 TWh company total** — leased/colocation capacity accounts for the majority of Microsoft's power footprint. **[verified 3-0]** Any model that only counts Microsoft-built sites misses more than half the story.

---

## 4. Planned / contracted pipeline

**Company guidance (the cleanest number):** doubling the total footprint by roughly mid-2028 implies **~8–10 GW of additions over 2026–2028**, i.e., sustained ~1 GW+/quarter. **[verified 3-0]**

**Sourced pipeline detail (from SemiAnalysis's building-by-building model — extracted but not fully re-verified before this report):**

- ~**5 GW of pre-leased capacity under binding contracts** scheduled to begin operations 2025–2028 (as of April 2025). **[unverified]**
- Microsoft signed **>60% of all new leased turnkey datacenter capacity** from Q1 2023–Q2 2024 — the biggest leasing spree of any hyperscaler — then reversed to **<25% of hyperscaler pre-leasing by late 2025**. **[unverified]**
- Microsoft **paused >3.5 GW** of capacity that would have come online by 2028, including **~1.5 GW of near-term self-build** projects (2025–26 in-service dates); ~950 MW of frozen IT capacity is documented at identifiable sites via imagery. **[unverified]**
- The widely reported "2 GW of Microsoft lease cancellations" (TD Cowen, early 2025) largely involved **non-binding LOIs, not firm contracts** — a critical distinction when netting cancellations against pipeline. **[unverified]**
- **Fairwater self-build design:** ~300 MW of IT capacity per GPU building (Wisconsin; QTS-built sister site in Georgia); next-gen designs are two >600 MW buildings; the Wisconsin campus exceeds **2 GW IT** at full buildout. **[unverified]**

**Third-party "neocloud" contracted capacity (off Microsoft's balance sheet but serving its workloads):**

- **Nebius:** multi-year, multi-billion-dollar agreement announced September 8, 2025; dedicated capacity from Vineland, NJ, deliveries starting late 2025. **[verified 3-0]** Track alongside **CoreWeave** (Microsoft historically its dominant customer — watch CoreWeave's disclosed backlog and customer-concentration figures), **Oracle** (OpenAI-related capacity Microsoft accesses), plus IREN and Lambda deals disclosed by those counterparties.

**Upper-bound proxy:** Microsoft has contracted **up to 40 GW of renewable energy** across 26 countries, of which **19 GW is online**, to match 100% of consumption. **[verified 3-0]** Caution: renewable nameplate GW ≠ datacenter GW (wind/solar capacity factors are 20–40%, so ~19 GW nameplate renewable ≈ ~5–7 GW average delivered — consistent with the ~4.2 GW FY25 average draw). Use the growth *rate* of this number as a directional check, not its level.

---

## 5. Methodology: how to build and maintain this estimate yourself

### Step 1 — Anchor on audited consumption
Pull the electricity table (MWh) from Microsoft's annual **Environmental Data Fact Sheet** (published each July for the fiscal year just ended). Divide by 8,766 hours → average GW draw. This is the hardest number available; everything else scales off it.

### Step 2 — Convert average draw to installed capacity
Apply a utilization/load-factor assumption (datacenter fleets typically run 50–70% of installed facility capacity on average, lower during aggressive buildouts because new shells sit partially filled). This is the biggest judgment call in the model — flex it 50–70% for a range.

### Step 3 — Layer on company-disclosed additions
Since FY25, Nadella has given GW-addition soundbites nearly every quarter, and Amy Hood's capex commentary (including finance leases — over $11B of the $34.9B FY26 Q1 capex was datacenter leases) tells you the self-build vs leased mix. Also track the "double our footprint" style guidance for the forward pipeline.

### Step 4 — Cross-check with a bottom-up site model
**SemiAnalysis's Datacenter Industry Model** is the industry standard: 5,000+ facilities tracked via property records, permits, power usage data, FOIA requests, and satellite imagery; outputs self-build vs leased capacity in MW (critical IT power) for Microsoft and peers. **[verified 3-0]** A subscription gives you the level *and* the split that Microsoft never discloses. TD Cowen's datacenter channel checks are the other widely used tracker for lease signings/cancellations.

### Step 5 — Track counterparties for off-balance-sheet capacity
CoreWeave (backlog + Microsoft revenue concentration in filings), Nebius, Oracle, IREN, Lambda press releases and earnings. This capacity serves Microsoft workloads but never appears in Microsoft's own site counts.

### Step 6 — Watch leading indicators for the pipeline
Utility interconnection requests and rate filings, county/municipal permits, land purchases, and long-lead equipment orders front-run in-service dates by 2–4 years. (This is what SemiAnalysis systematizes.)

### Unit hygiene (where most published numbers go wrong)
- **IT (critical) load vs total facility power:** differ by PUE (Microsoft FY25 global average: 1.17). Always label which one you're quoting.
- **Capacity (GW) vs consumption (TWh):** consumption ÷ hours = *average* draw, a floor for capacity.
- **Operational vs contracted vs LOI:** binding leases ≠ letters of intent; the 2025 "cancellation" headlines mostly concerned non-binding LOIs.
- **Renewable PPA GW ≠ datacenter GW:** nameplate renewable capacity delivers only its capacity factor.
- **Owned vs leased boundary:** Microsoft's per-site environmental disclosures cover owned sites only (~43% of consumption); the company total includes leased.

---

## 6. Bottom line

| Metric | Estimate | Confidence |
|---|---|---|
| Operational capacity, mid-2026 (facility power) | **~8–10 GW** | Triangulated from verified disclosures; range reflects utilization assumption |
| Operational capacity, mid-2026 (IT load) | ~6.8–8.5 GW | Derived via PUE 1.17 |
| Average power draw, FY25 (audited) | **~4.2 GW** | High — audited MWh ÷ hours |
| Historical trajectory | ~1.2 GW avg draw (FY20) → ~4.2 GW (FY25), ~28% CAGR | High |
| Current addition rate | ~3–4 GW/year, accelerating (~1 GW/quarter) | High — quarterly company disclosures |
| Pipeline to ~2028 | **~8–10 GW of additions** (footprint doubling), incl. ~5 GW binding pre-leases + multi-GW self-build (Fairwater ~2 GW+ Wisconsin alone) + neocloud contracts | Medium — guidance verified; component detail unverified |

---

## Sources

**Primary (company/counterparty):**
- Microsoft FY25 Q4 earnings call — https://www.microsoft.com/en-us/investor/events/fy-2025/earnings-fy-2025-q4
- Microsoft FY26 Q2 earnings call — https://www.microsoft.com/en-us/investor/events/fy-2026/earnings-fy-2026-q2
- Microsoft FY26 Q3 earnings call — https://www.microsoft.com/en-us/investor/events/fy-2026/earnings-fy-2026-q3
- Microsoft 2026 Environmental Data Fact Sheet (FY25 data) — https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/2026-Microsoft-Environmental-Data-Fact-Sheet-PDF.pdf
- Microsoft 2025 Environmental Data Fact Sheet (FY24 data) — https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/2025-Microsoft-Environmental-Data-Fact-Sheet-PDF.pdf
- Microsoft 2026 Environmental Sustainability Report — https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/2026-Microsoft-Environmental-Sustainability-Report-PDF.pdf
- Nebius–Microsoft agreement announcement — https://nebius.com/newsroom/nebius-announces-multi-billion-dollar-agreement-with-microsoft-for-ai-infrastructure
- SemiAnalysis Datacenter Industry Model (methodology page) — https://semianalysis.com/datacenter-industry-model/

**Secondary (analysis/news):**
- SemiAnalysis, "Microsoft's AI Strategy Deconstructed" — https://newsletter.semianalysis.com/p/microsofts-ai-strategy-deconstructed
- SemiAnalysis, "Microsoft's Datacenter Freeze" — https://newsletter.semianalysis.com/p/microsofts-datacenter-freeze
- SemiAnalysis, "AI Datacenter Energy Dilemma" — https://newsletter.semianalysis.com/p/ai-datacenter-energy-dilemma-race
- SemiAnalysis, "Stop Saying Half of 2026 US Datacenter…" — https://newsletter.semianalysis.com/p/stop-saying-half-of-2026-us-datacenter
- DataCenterDynamics on FY26 Q2 capacity — https://www.datacenterdynamics.com/en/news/microsoft-brings-1gw-of-data-center-capacity-online-in-q2-2026/
- DataCenterDynamics on FY26 Q1 lease spend — https://www.datacenterdynamics.com/en/news/microsoft-spent-111bn-on-data-center-leases-alone-in-q1-2026/
- DataCenterDynamics on TD Cowen cancellation reports — https://www.datacenterdynamics.com/en/news/microsoft-cancels-up-to-2gw-of-data-center-projects-says-td-cowen/
- DataCenterDynamics on renewables matching — https://www.datacenterdynamics.com/en/news/microsoft-matches-100-of-2025-power-use-with-renewables-with-more-than-40gw-of-contracted-capacity/
- Datacenter Frontier on lease cancellations — https://www.datacenterfrontier.com/hyperscale/article/55270517/does-it-matter-if-microsoft-is-cancelling-ai-data-center-leases
- Futurum Group on FY26 Q3 — https://futurumgroup.com/insights/microsoft-q3-fy-2026-earnings-show-cloud-growth-with-capacity-still-tight/
