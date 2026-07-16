# Microsoft Datacenter Power Capacity (GW): Current, Historical, and Pipeline

**Prepared:** July 16, 2026 (rev. 2 — incorporates Wells Fargo capacity deep-dive of Feb 22, 2026)
**Audience:** Investment professional
**Method:** Multi-source web research; each central claim was adversarially fact-checked by a 3-reviewer panel against the cited primary source. Claims marked **[verified 3-0]** survived unanimously. Claims marked **[unverified]** were extracted from named sources but their verification pass did not complete — treat as sourced-but-unaudited. Claims marked **[WF]** come from Wells Fargo Securities, "Mapping Capacity Across Software-Centric AI Infra—MSFT, ORCL, CRWV" (Feb 22, 2026; licensed research, do not redistribute) — single-source broker estimates, not independently verified.

---

## 1. The headline problem: Microsoft discloses no total GW number

Microsoft has never published its total datacenter power capacity. Every "Microsoft has X GW" figure in the market is an estimate. What Microsoft *does* disclose, and what third parties measure, lets you triangulate it from three independent directions:

1. **Earnings-call capacity additions** (quarterly GW soundbites, started FY25)
2. **Audited electricity consumption** (annual Environmental Data Fact Sheet, in MWh)
3. **Bottom-up site models** (SemiAnalysis et al., built from permits/satellite/property records)

---

## 2. Best estimate today (mid-2026)

Two numbers, answering two different questions:

- **Energized (nameplate) capacity: ~12–13 GW** — capacity that exists and is powered, including recently commissioned shells still filling with racks. Wells Fargo's bottom-up model puts Microsoft at **~11.2 GW active at YE2025 (~5 GW owned + ~6 GW leased)**, on a path to ~15.5 GW by YE2026, which interpolates to ~13 GW at mid-2026. **[WF]** This is the better *leading indicator of revenue* — it monetizes over the following quarters.
- **Producing (filled) capacity: ~8–10 GW facility basis** — the consumption-anchored estimate below. This is the better measure of capacity *generating revenue today*.

The ~3–4 GW wedge between the two is fill lag: energized shells whose racks are still arriving. Wells Fargo's own consumption cross-check (identical math to ours) lands at 5–11 GW as of mid-2024 at 30–70% utilization, and their headline model implies energized capacity runs at only ~43–48% average draw. **[WF]** "Capacity constrained" (sellable compute < demand) coexists with ~45% draw-to-nameplate precisely because of this ramp lag.

Triangulation for the producing-capacity estimate:

- **From company guidance:** On the FY26 Q3 call (April 2026), Nadella said Microsoft "added another gigawatt of capacity this quarter, and remain on track to double our overall footprint in just two years." **[verified 3-0]** Adding ~1 GW/quarter (~8 GW over 8 quarters) while calling that a doubling implies a current base of roughly **8 GW** — though if additions accelerate (Wells Fargo models +4.3 GW in CY26 and +6.2 GW in CY27), the doubling base is consistent with 10–11 GW. Wells Fargo confirmed with management that the "2x footprint" comment refers to **MW of capacity**, not sites or floor space. **[WF]**
- **From audited consumption:** FY25 (ended June 30, 2025) company-wide electricity was **37.03 TWh → ~4.2 GW average continuous draw**. **[verified 3-0]** At 50–65% utilization of installed facility capacity, that implies ~6.5–8.5 GW installed as of mid-2025; adding the ~2 GW disclosed since (FY26 Q2 + Q3, plus an undisclosed Q1) lands at **~8–10.5 GW by mid-2026**.

**IT load vs facility power:** Microsoft's FY25 global average datacenter PUE was **1.17** **[verified 3-0]**, so ~8–10 GW facility capacity ≈ ~6.8–8.5 GW critical IT load. Note Microsoft's earnings-call GW figures do not specify which basis they use; SemiAnalysis quotes critical IT power, and Wells Fargo's lease-derived figures are effectively an IT basis too (leases are priced per kW of critical load).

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

### 3a-bis. Bottom-up anchor: Wells Fargo's active-power series (year-end, ~IT basis) **[WF]**

| Calendar YE | Active power | of which 1p (Microsoft's own apps/R&D) | of which 3p (Azure external) |
|---|---|---|---|
| 2021 | 4.0 GW | 1.1 | 2.9 |
| 2022 | 5.1 GW | 1.2 | 3.9 |
| 2023 | 6.0 GW | 1.4 | 4.6 |
| 2024 | 8.2 GW | 1.9 | 6.3 |
| 2025 | 11.2 GW | 2.3 | 8.9 |

Net new: +3.0 GW in CY2025. First-party workloads (Copilot, M365, MAI model training) absorb ~20% of capacity, trending to ~16% by 2030. Cross-checks on the 2025 level: lease-expense capitalization gives ~5.8 GW active leased; SP451 site data gives ~4 GW owned across 149 sites (~800 MW added in 2025, ~30 MW/site); field-check heuristic of ~50 MW per availability zone × 210 AZs ≈ 10.5 GW. **[WF]**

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

**Company guidance (the cleanest number):** doubling the total footprint by roughly mid-2028 implies **~8–10 GW of additions over 2026–2028** off the producing base, i.e., sustained ~1 GW+/quarter. **[verified 3-0]** Wells Fargo, working off the larger energized base and modeling acceleration, forecasts **+27 GW of additions 2026–2030 (to 38.3 GW by YE2030)**, front-loaded +4.3 GW in CY26 and +6.2 GW in CY27 — i.e., they read the same doubling guidance as +11 GW through 2027. **[WF]**

**Contracted leased capacity (from lease accounting — the firmest pipeline number):** Microsoft had **15.0 GW of total contracted leased capacity at Dec 2025, of which only 5.8 GW was active** — leaving **~8 GW of signed leases yet to commence**, derived from the ~$155B of undiscounted lease obligations not yet commenced in the 10-Q (÷ ~10-yr average duration ÷ ~$2M per MW-year). **[WF]** This is binding, disclosed quarterly, and auditable — the closest thing to a hard order book for Microsoft capacity.

**Sourced pipeline detail (from SemiAnalysis's building-by-building model — extracted but not fully re-verified before this report):**

- ~**5 GW of pre-leased capacity under binding contracts** scheduled to begin operations 2025–2028 (as of April 2025). **[unverified]**
- Microsoft signed **>60% of all new leased turnkey datacenter capacity** from Q1 2023–Q2 2024 — the biggest leasing spree of any hyperscaler — then reversed to **<25% of hyperscaler pre-leasing by late 2025**. **[unverified]**
- Microsoft **paused >3.5 GW** of capacity that would have come online by 2028, including **~1.5 GW of near-term self-build** projects (2025–26 in-service dates); ~950 MW of frozen IT capacity is documented at identifiable sites via imagery. **[unverified]**
- The widely reported "2 GW of Microsoft lease cancellations" (TD Cowen, early 2025) largely involved **non-binding LOIs, not firm contracts** — a critical distinction when netting cancellations against pipeline. **[unverified]**
- **Fairwater self-build design:** ~300 MW of IT capacity per GPU building (Wisconsin; QTS-built sister site in Georgia); next-gen designs are two >600 MW buildings; the Wisconsin campus exceeds **2 GW IT** at full buildout. **[unverified]**

**Third-party "neocloud" contracted capacity (off Microsoft's balance sheet but serving its workloads):**

- **Nebius:** multi-year, multi-billion-dollar agreement announced September 8, 2025; dedicated capacity from Vineland, NJ, deliveries starting late 2025. **[verified 3-0]** Track alongside **CoreWeave** (Microsoft historically its dominant customer — watch CoreWeave's disclosed backlog and customer-concentration figures), **Oracle** (OpenAI-related capacity Microsoft accesses), plus IREN and Lambda deals disclosed by those counterparties. Wells Fargo tallies **1 GW+ of neocloud contracts signed by Microsoft in 2H25 alone** and cites the neocloud shift as speed-to-market driven, expecting the owned/leased mix (historically ~50/50) to rebalance toward owned over time. **[WF]**

**PPA schedule as a barometer of owned buildout:** Microsoft has contracted **up to 40 GW of renewable energy** across 26 countries, of which **19 GW is online** (per the Feb 18, 2026 sustainability blog and the 2026 Environmental Sustainability Report), to match 100% of consumption. **[verified 3-0]** Wells Fargo compiled the deal-by-deal go-live schedule and estimates the cumulative PPA portfolio grows **9.3 GW (2025) → 12.3 → 15.3 → 18.4 → 21.2 → 23.2 GW (2030)** — i.e., **+14 GW of net PPA additions over 2026–2030 (~3 GW/yr)**, which they read as a barometer for owned-datacenter additions since Microsoft procures offsets roughly in step with new load. Largest components: the **Brookfield framework (10.5 GW alone, ramping ~2 GW in 2026 to the full 10.5 GW by 2030)**, Constellation's Crane Clean Energy Center (Three Mile Island restart, ~0.8 GW from 2028), AES Cajuina wind (1.0 GW, 2025), Helion's Orion fusion plant (2028), plus dozens of 0.1–0.5 GW solar/wind deals (Ørsted, RWE, Vattenfall, ENGIE, Chelan/BC Hydro, etc.). **[WF]** Caution (both ours and Wells Fargo's): renewable nameplate GW ≠ datacenter GW — wind/solar capacity factors are 20–40%, and the 100%-matching is on an annual MWh basis. Use the *net-add schedule* as a directional forward indicator of owned builds, not a capacity level.

**Owned-site pipeline (third-party data):** SP451 tracks 149 owned-and-operated Microsoft datacenters at YE2025 (~4 GW) with **100+ further owned sites slated to come online through 2029 (~+3.5 GW at ~30 MW/site)** — nearly doubling owned capacity. Microsoft's "400+ datacenters" claim implies 250+ of its sites are leased. **[WF]**

---

## 5. Methodology: how to build and maintain this estimate yourself

### Step 1 — Anchor on audited consumption
Pull the electricity table (MWh) from Microsoft's annual **Environmental Data Fact Sheet** (published each July for the fiscal year just ended). Divide by 8,766 hours → average GW draw. This is the hardest number available; everything else scales off it.

### Step 2 — Convert average draw to installed capacity
Apply a utilization/load-factor assumption (datacenter fleets typically run 50–70% of installed facility capacity on average, lower during aggressive buildouts because new shells sit partially filled). This is the biggest judgment call in the model — flex it 50–70% for a range.

### Step 3 — Layer on company-disclosed additions
Since FY25, Nadella has given GW-addition soundbites nearly every quarter, and Amy Hood's capex commentary (including finance leases — over $11B of the $34.9B FY26 Q1 capex was datacenter leases) tells you the self-build vs leased mix. Also track the "double our footprint" style guidance for the forward pipeline.

### Step 4 — Capitalize the lease disclosures (ASC 842) — leased capacity, current and contracted
The Wells Fargo method, reproducible from the 10-Q/10-K every quarter **[WF]**:
1. Take annualized **operating + finance lease expense**, attribute ~80% to datacenters → Microsoft: ~$11.6B (Dec 2025).
2. Divide by **~$2M per MW per year** (hyperscale powered-shell lease cost, benchmarked off CBRE data and disclosed CoreWeave landlord deals averaging $1.86M/MW) → **~5.8 GW active leased**.
3. Take **"leases signed but not yet commenced"** (~$155B undiscounted at Dec 2025), divide by average duration (~10 yrs) and the same $2M/MW-yr → **~8 GW contracted leased capacity yet to come online**.
Sensitivities: the $2M/MW assumption is the crux — newer AI-ready capacity leases higher (implying fewer MW per dollar), and the 80% datacenter attribution of finance leases is an estimate. Treat outputs as ±20%.

### Step 5 — Use the PPA go-live schedule as a forward barometer of owned builds
Compile Microsoft's renewable PPAs by estimated power go-live year (company announcements + Data Center Dynamics tracking). Net PPA additions (~3 GW/yr through 2029, +14 GW cumulative 2026–2030, anchored by Brookfield's 10.5 GW framework) approximate the pace of owned-capacity additions, since Microsoft procures offsets in step with new load. **[WF]** Remember the caveat: annual MWh matching, not capacity matching.

### Step 6 — Cross-check with bottom-up site models
**SemiAnalysis's Datacenter Industry Model** is the industry standard: 5,000+ facilities tracked via property records, permits, power usage data, FOIA requests, and satellite imagery; outputs self-build vs leased capacity in MW (critical IT power) for Microsoft and peers. **[verified 3-0]** A subscription gives you the level *and* the split that Microsoft never discloses. **SP451** provides owned-site go-live data (149 Microsoft sites, ~4 GW YE2025). TD Cowen's datacenter channel checks are the other widely used tracker for lease signings/cancellations. Quick sanity check from field work: ~50 MW per availability zone × 210 Microsoft AZs ≈ 10.5 GW. **[WF]**

### Step 7 — Track counterparties for off-balance-sheet capacity
CoreWeave (backlog + Microsoft revenue concentration in filings), Nebius, Oracle, IREN, Lambda press releases and earnings. This capacity serves Microsoft workloads but never appears in Microsoft's own site counts.

### Step 8 — Watch leading indicators for the pipeline
Utility interconnection requests and rate filings, county/municipal permits, land purchases, and long-lead equipment orders front-run in-service dates by 2–4 years. (This is what SemiAnalysis systematizes.)

### Step 9 — Convert capacity into financial estimates
The constants that make GW forecasts actionable for a model **[WF]**:
- **Revenue: ~$10–12B per GW-year** of 3p capacity (Azure has held ~$11B/GW since pre-AI years; CoreWeave screens $11–12B/GW). Example: 18 GW of 1p+3p capacity at YE2027 × ~$11B/GW on the ~dedicated-3p portion drove Wells Fargo's estimate that consensus CY27 Azure revenue was ~$20B too low.
- **Capex: ~$35–40B per GW** for owned-heavy builds (Microsoft), ~$30B/GW for lease-heavy operators. Map net-new GW × $/GW against guided capex to test whether capacity targets and capex guidance are internally consistent — in Feb 2026 this gap led Wells Fargo to raise Microsoft CY27 capex estimates +22%.
- **First-party absorption: ~20% of capacity** (Copilot/M365/MAI R&D) monetizes indirectly at higher rev/watt, ~16% by 2030.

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
| Energized (nameplate) capacity, mid-2026 | **~12–13 GW** (~11.2 GW YE25: ~5 owned + ~6 leased) | Medium — Wells Fargo bottom-up (lease capitalization + SP451); single-source |
| Producing (filled) capacity, mid-2026 (facility power) | **~8–10 GW** | Triangulated from verified disclosures; range reflects utilization assumption |
| Producing capacity, mid-2026 (IT load) | ~6.8–8.5 GW | Derived via PUE 1.17 |
| Average power draw, FY25 (audited) | **~4.2 GW** | High — audited MWh ÷ hours |
| Historical trajectory | ~1.2 GW avg draw (FY20) → ~4.2 GW (FY25), ~28% CAGR; WF active-power series 4.0 GW (YE21) → 11.2 GW (YE25) | High (draw) / Medium (WF series) |
| Current addition rate | ~3–4 GW/year, accelerating (~1 GW/quarter; WF models +4.3 GW CY26, +6.2 GW CY27) | High — quarterly company disclosures |
| Contracted leased pipeline | **~8 GW signed but not yet commenced** (15.0 GW contracted vs 5.8 GW active leased, Dec 2025) | Medium — WF lease capitalization; auditable inputs |
| PPA barometer | +14 GW net PPA adds 2026–2030 (Brookfield 10.5 GW anchor); 40 GW contracted / 19 GW online | Medium-High — deal-level schedule; MWh-matching caveat |
| Pipeline to ~2028–2030 | **~8–10 GW of additions through 2028** off producing base (footprint doubling); **WF: +27 GW 2026–2030 → 38.3 GW by YE2030**, incl. ~5 GW binding pre-leases + multi-GW self-build (Fairwater ~2 GW+ Wisconsin alone) + neocloud contracts | Medium — guidance verified; component detail single-source |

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

**Broker research (licensed — do not redistribute):**
- Wells Fargo Securities, "Mapping Capacity Across Software-Centric AI Infra—MSFT, ORCL, CRWV: Capacity Buildout Still Early Innings" (Michael Turrin et al.), Feb 22, 2026. Key exhibits: 1–2 (capacity forecasts), 22–23 (Microsoft lease capacity analysis), 24–26 (PPA schedule), 27 (renewable portfolio map, per Microsoft's Feb 18, 2026 blog), 28–30 (SP451 owned go-lives), 31–32 (CSR MWh-based capacity bounds).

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
