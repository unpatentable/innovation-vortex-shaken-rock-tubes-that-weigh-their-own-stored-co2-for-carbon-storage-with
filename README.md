# Vortex-Shaken Rock Tubes That Weigh Their Own Stored CO2 for Carbon Storage Without Wells

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Carbon Sequestration](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=carbon-sequestration)

---

### Why We Invented This Technology
Docket: open problem #12307 from the problem list (no invention yet). Multi sibling 3/3.

### The Innovation
## Abstract
Captured CO2 is turned into carbonate inside sealed vertical tubes of damp alkaline granules, spring-mounted in a water flume. One water flow does three jobs. Slow flow removes reaction heat. Short fast bursts shed vortices that lock onto each tube's natural frequency and shake the granules past their yield point, so they do not weld together. In still water, each tube is plucked gently below that yield point, and its frequency drop gives the mass of CO2 gained. The tube is therefore reactor, shaker and scale, with no internal moving parts. Nothing is injected underground, so no Class VI well is needed. Design uptake is 120 kg CO2 per tonne of steel slag. All performance figures are design estimates.

## Background & Prior Work
The incumbent is Class VI saline injection. Expected margin: a replicated installation should store its first weighed tonne in about half the time of Class VI permit review alone.

Basis: 24-month EPA review goal (recalled) ÷ 12 months to permit and build a replicate lane (estimate, after development) = 2×. Against carbonated demolition concrete, 120 kg/t (design) ÷ about 10 kg/t (recalled) = 12× less feed per tonne stored.

Closest prior work covers parts of this design. [US 12606442](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12606442) carbonates slag in rotor-driven Taylor-Couette vortices. FR3113465, seen only as cited in [FR3144528](https://eureka.patsnap.com/patent/FR3144528A1), covers vibration-assisted carbonation of concrete fines. [EP0126191](https://patents.google.com/patent/EP0126191A2/en) runs a vibratory bed at resonance. None was found using external vortex shedding, or using the reactor's own frequency to weigh stored CO2.

## Competitive Landscape & Strategic Edge
Mineral-storage developers such as Carbfix and Cella use basalt, which still requires wells. Neustark, CarbonCure and Carbon8 carbonate concrete or residues above ground. Accounting usually relies on gas balances or sampling: [JP2024528416A](https://eureka.patsnap.com/patent/JP2024528416A) uses flow and concentration sensors, and the [Rainbow Standard](https://docs.rainbowstandard.io/methodologies/mineralization-of-alkaline-materials-ex-situ/ghg-quantification) accepts thermogravimetry. The blind spot is treating cooling, agitation and verification as three systems. Carbonation heat already forces the operator to supply cooling water, and that water can also shake and help weigh the rock. The strategic edge is a direct mass record for every batch, independent of the CO2 flow meter and readable by a third party with a calibrated weight.

## Core Concept
**The yield switch.** The central mechanism is a two-state use of granular friction. Below roughly 0.6 g of sideways acceleration, the granules move with the tube as a rigid mass, so the tube is a scale. Above that level the bed shears and the tube is a mixer. Because silo-wall friction caps stress with depth, the threshold should stay near the friction coefficient times g along a tall narrow tube (estimate, to be tested). Vortex lock-in supplies the high state and a small pluck supplies the low state. The weighing idea comes from dental resonance frequency analysis, which reads implant stability from vibration frequency.

**Apparatus (primary embodiment).**
- **Tube:** HDPE, 300 mm outside diameter, 7 mm wall, 4 m wetted length, closed top and bottom. It has a top fill port, a bottom discharge valve, one flexible CO2 inlet and a metered bleed.
- **Mounting:** swing links and paired coil springs above the waterline. Motion is free across the flow, up to ±200 mm, and stiffly restrained along it.
- **Surface:** two roughness strips along the tube, about 1–2 mm high and starting near ±20–40° from the front, to sustain vortex-driven motion at high Reynolds number.
- **Lane:** 1.2 m wide, 4.5 m water depth, five tubes in line at 1.2 m spacing. Gates connect many lanes to one shared low-head propeller pump.
- **Reference tube:** one identical sealed tube per hall section, filled with inert sand. It is plucked with the others to cancel temperature, water-density and spring drift, and is cleaned on the same schedule.

**Feed.** Basic oxygen furnace slag is ground below 150 µm, wetted to about 12% of dry mass, and drum-granulated to 2–6 mm. Granulation matters: loose damp fines may be too cohesive to shear at 1 g. Bulk yield strength should be below 2 kPa in a shear test. Other candidates are lime kiln dust, concrete fines, brucite-bearing tailings and heat-activated serpentine, each needing its own uptake target. Each metre of tube holds about 97.5 kg dry solids and 11.7 kg water.

**Vortex burst.** Moving mass is about 120 kg/m, and the surrounding water adds about 71 kg/m, giving 191 kg/m. Springs of 11.8 kN/m per metre of tube set a still-water natural frequency of 1.25 Hz:

f = (1/2π)·√[k/(m + m_added)]

At water speed U = 2.0 m/s, shedding frequency is about 0.2·U/D = 1.33 Hz. Reduced velocity U/(f·D) is 5.3, rising to 5.5 as the tube gains mass, so it should stay within the usual lock-in range of about 4–8. At an amplitude of 0.5 D (150 mm) and 1.3 Hz, peak acceleration is (2π·1.3)²·0.15 = 10 m/s², or 1.0 g. The minimum useful amplitude is about 0.3 D, which gives 0.6 g. If a tube falls short, raise the water speed and stiffen the springs together to keep reduced velocity at 5–6.

**Weighing.** After a burst the gates close and the water settles. A travelling carriage then displaces each tube by 0.1 D (30 mm) and releases it. Peak acceleration is about 0.19 g, below yield. An accelerometer records the ring-down, repeated about 20 times. With r = f/f_ref, the sample-to-reference frequency ratio:

- Calibration: hang a traceable 20 kg mass on the tube. M₀ = m_cal / [(r₀/r_cal)² − 1].
- Mass gain: ΔM = M₀·[(r₀/r)² − 1].

Because the tube is sealed, pre-wetted and fed only dry CO2, ΔM is CO2 plus any trace gas that reacts. At 120 kg/t the gain is 11.7 kg/m and frequency falls 2.9%, or 37 mHz. A 2 mHz error equals about 5% of target uptake. Unreacted CO2 gas in the pores is only about 0.4% of the target gain.

**Operating sequence.**
1. Fill, seal, leak-test, calibrate, and record r₀.
2. Hold cooling water at 45 °C and 0.1–0.2 m/s, well below lock-in.
3. Admit dry CO2 at 0.1–0.3 bar gauge. Throttle it so reaction heat stays below 250 W per metre, about 1.6 kg CO2 per hour per tube.
4. After the first 5 kg/t of uptake, when the granules have hardened slightly, run a 60 s burst at 2 m/s. Repeat about every 2 h, for about 25 bursts in 48 h. Burst early if uptake rate falls more than 30% below its last post-burst value while the feed valve is open.
5. Pluck and weigh every 6 h. Falling ring-down damping relative to the reference warns that granules are bonding, so shorten the burst interval.
6. Stop when uptake is below 1 kg/t over 6 h.
7. Vent, purge with humid nitrogen, and weigh again. Credit only the mass that remains.
8. Discharge the granules. Check one batch in twenty by thermogravimetry, and withhold credit if the two methods differ by more than 5% of target uptake.

The bleed removes nitrogen and oxygen left over from capture. It is metered and returned to the capture unit.

**Optional embodiment.** Stopping bursts early lets the granules bond into a solid rod for use as a block. This risks jamming the tube, so it needs a removable liner and is not the primary design.

## Physics & Logical Feasibility
**Heat:** 11.7 kg CO2 per metre at about 100 kJ/mol releases 27 MJ, averaging 154 W/m over 48 h. At the 250 W/m cap, with bed conductivity of 0.8 W/m·K (assumed), the core runs about 30 K above the water, near 75 °C. Without cooling, the heat could raise the bed by roughly 200 K and dry it out.

**Drive:** with a lift coefficient of 0.4 in phase with motion (assumed), vortices deliver about 1.4 W/kg. Sustaining 0.5 D therefore requires total damping below about 6% of critical. This is the weakest assumption and the first test.

**Limit, stated plainly:** vortex generation does not make minerals dissolve faster. It prevents caking and exposes surfaces. Raw basalt and olivine are too slow for this 48-hour cycle, so capacity is limited by reactive feed. This design hedges well shortages but cannot replace saline storage at gigatonne scale.

## Implementation Readiness & Key Constraints
Estimated development cost is $8.5 million over about 36 months:
- **Months 0–9, $0.6M:** one instrumented tube. Pass if amplitude reaches at least 0.3 D when filled, the bed visibly shears, and frequency weighing agrees with a load cell within 5% of target uptake.
- **Months 9–18, $1.8M:** one five-tube lane with real slag and captured CO2. Pass at 100 kg/t or more with no jams in 30 batches.
- **Months 18–36, $5.5M:** 29 lanes (about 143 tubes) sharing one 75 kW pump, designed for about 1,000 t CO2 per year.
- **Throughout, $0.6M:** permits, life-cycle assessment and independent verification.

The main challenges are granular damping, wake effects between tubes, granule strength and biofouling. The workaround for well permits is structural: all material stays in above-ground vessels. Air, water, waste and local construction approvals still apply.

## Utility & Purpose
The design serves capture projects that have CO2 but no approved well, especially DAC and BECCS plants near steelworks, lime kilns or suitable mine waste. Each 4 m tube stores about 47 kg CO2 per batch, or 7 t per year at 150 batches. Operators can add lanes in small steps instead of waiting for one large permit. Buyers of carbon removal receive a mass record for every batch, with a purge test for loosely held CO2. Steel producers gain an outlet for slag, whose free lime causes harmful swelling when used untreated. Communities can inspect stored carbon directly instead of relying on underground plume models.

## Potential Applications & Impact
The first use is a storage hall beside a slag yard, taking CO2 by truck or pipe. Carbonated granules could become construction aggregate where leaching and strength tests allow, and otherwise go to a lined stockpile. BECCS plants could use existing cooling-water circuits for the low-speed flow. A single instrumented tube would also be a useful research tool, since it tracks uptake continuously without opening the sample.

The wider idea is a vessel whose contents are rigid when weighed and mobile when shaken, both driven from outside. It could apply to other heat-releasing or caking solid–gas processes, such as lime hydration, sorbent regeneration and thermochemical heat storage. For carbon markets, traceable weighing could shift mineral storage from modelled claims toward physical inventory.

## Market/Adoption Feasibility (If Applicable)
This is not cheaper than a working Class VI well, recalled at roughly $10–20 per tonne. Estimated pilot cost, excluding capture, is about $310/t: capital $250, feed handling $42 and electricity $22. At larger scale, capital might fall to about $90/t, giving roughly $155/t before aggregate sales or slag disposal fees. Bursts use about 122 kWh/t CO2 and grinding about 125–165 kWh/t. At 0.4 kg CO2/kWh, that offsets 10–12% of the gross storage. Adoption is most plausible where wells are unavailable, transport is costly, or slag disposal is already paid for. Pipe, springs, pumps and accelerometers are commodity parts.

## Risk & Counterarguments
- **"A rotating drum is simpler."** It may agitate more efficiently, but it needs large rotating gas seals, separate cooling and separate accounting. A side-by-side trial should decide.
- **Insufficient shaking:** granular damping could suppress lock-in. If tubes cannot exceed 0.3 D, the design fails.
- **False mass readings:** fouling, leaks or oxidation could mimic CO2 gain, hence the reference tube, leak tests and thermogravimetry.
- **Safety:** CO2 can asphyxiate, so halls need ventilation, alarms and automatic shutoff.
- **Environment:** slag may leach chromium, vanadium or alkalinity, and grinding makes dust.
- **Credits:** tax and registry eligibility for above-ground storage needs case-specific confirmation, and slag already carbonating outdoors requires a baseline deduction.

## Open Questions & Future Research Directions
- What is the sideways yield acceleration of damp granules in tall tubes, and how does it change as they carbonate?
- How much damping does the bed add at 0.3–0.5 D?
- Does shaking raise final uptake, or only prevent caking? Unshaken control tubes are essential.
- Which spacing gives equal motion along a five-tube lane?
- Can damping reliably predict bonding before a jam?
- How do brucite tailings and heat-activated serpentine compare with slag after their mining and heating emissions are counted?
- Would steel tubes at 5–10 bar improve uptake enough to justify pressure-vessel cost?

## Novelty Threshold Justification
**Medium Novelty**, as a cross-domain synthesis with a specific new mechanism. Vortex carbonation ([US 12606442](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12606442)), vibration-assisted carbonation (FR3113465) and resonant vibratory beds ([EP0126191](https://patents.google.com/patent/EP0126191A2/en)) are known and not claimed as new. What appears new is the combination of:
1. Sealed carbonation tubes shaken by vortices shed in their own external cooling water.
2. Deliberate switching across the bed's yield point, so one tube alternates between mixer and rigid scale.
3. Stored CO2 determined from the reference-corrected frequency drop.

Three searches cannot prove absence. FR3113465 should be read in full.

## References & Prior Art Checks
**Found by search (excerpts only)**
- [Huijgen thesis](https://publications.tno.nl/publication/34627852/n8PO43/b07008.pdf): 74% calcium conversion at 19 bar, 100 °C, <38 µm.
- [Missouri S&T slag study](https://scholarsmine.mst.edu/context/civarc_enveng_facwork/article/4454/viewcontent/Aqueous_carbonation_of_steel_slags__A_comparative_study_on_mechanisms.pdf): 3.3–3.6 mmol CO2/g in stirred slurry at 2 bar, or 145–158 kg/t. This supports, but does not prove, the 120 kg/t target.

**Recalled**
- Bernitsas, VIVACE vortex-vibration energy converter and roughness strips.
- Govardhan and Williamson, vortex-induced vibration amplitude and damping.
- Meredith, implant resonance frequency analysis.

**Prior art searched:**
1. "vortex-induced vibration tube reactor mineral carbonation CO2 steel slag granular agitation cross-flow water cooling." Used: US 12606442, Huijgen, Missouri S&T.
2. "patent CO2 mineralization reactor vibration vessel carbonation granular alkaline material measure mass gain resonant frequency stored CO2 quantification." Used: JP2024528416A, Rainbow Standard.
3. "vibrating bed carbonation CO2 recycled concrete or slag granules vessel vibration, flow-induced vibration of tube filled with granular material, natural frequency shift weighs contents patent." Used: FR3144528 (citing FR3113465), EP0126191. The tool reported shortening this query and dropping the flow-induced vibration terms.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/vortex-shaken-rock-tubes-that-weigh-their-own-stored-co2-for-carbon-storage-without-wells)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-vortex-shaken-rock-tubes-that-weigh-their-own-stored-co2-for-carbon-storage-without-wells)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-vortex-shaken-rock-tubes-that-weigh-their-own-stored-co2-for-carbon-storage-without-wells)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Vortex-Shaken-Rock-Tubes-That-Weigh-Their-Own-Stored-CO2-for-Carbon-Storage-Without-Wells.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Vortex-Shaken-Rock-Tubes-That-Weigh-Their-Own-Stored-CO2-for-Carbon-St.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Vortex-Shaken-Rock-Tubes-That-Weigh-Their-Own-Stored-CO2-for-Carbon-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/RkHekXc-dRw7TrprJin57V9_WBwgZLy5N9NjA4IaAUc)
- [View Implementation Guide on Arweave](https://arweave.net/XD14yz1uFYJF-oBjkSVdj6Dyt7IEPaGctrq-wVOktdw)

**Suggested Citation:**
> Unpatentable.org (2026). *Vortex-Shaken Rock Tubes That Weigh Their Own Stored CO2 for Carbon Storage Without Wells.* Defensive Publication Series.
> https://unpatentable.org/innovation/vortex-shaken-rock-tubes-that-weigh-their-own-stored-co2-for-carbon-storage-without-wells

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Carbon Sequestration",
  "published": "2026-12-30",
  "arweave_main_tx": "RkHekXc-dRw7TrprJin57V9_WBwgZLy5N9NjA4IaAUc",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "XD14yz1uFYJF-oBjkSVdj6Dyt7IEPaGctrq-wVOktdw",
  "value_unlocked": "$0.29B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
