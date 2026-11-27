# Buoyancy-Rectified Capacitive Salt Pump Column for Spacerless Brackish Water Desalting

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Planetary Boundaries](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=planetary-boundaries)

---

### Why We Invented This Technology
Roughly 20-35 million people in coastal Bangladesh, and over 25 million at risk across the Bangladesh, India and Vietnam deltas by one review, drink groundwater and pond water turned brackish by sea-level rise, cyclones and shrimp farming. A case-control study there found women drinking water above 900 mg/L sodium had about 5.5 times the odds of pre-eclampsia or gestational hypertension compared with those under 300 mg/L, and population hypertension rises with salinity. If nothing changes, the toll is avoidable maternal deaths, strokes, and families spending scarce income and hours buying or hauling water. Village reverse-osmosis plants have largely stayed pilot-scale because of cost, energy demand and maintenance failures. The problem is newly addressable because of recent advances in selective, low-energy electrochemical desalination (direct-solar batteryless electrodialysis, capacitive and redox-flow deionization), which could remove sodium from low-salinity brackish water at a fraction of RO's energy; these advances are from my own knowledge, as my one search did not return sources on them.

### The Innovation
## Abstract
A sealed, quiescent column of vertical carbon electrodes with open millimetre gaps desalts 1–5 g/L water without membranes, spacers or pumps. A two-phase clock charges, then discharges, all plates together. Salt-depleted wall films rise during charge and salt-enriched films sink during discharge, so buoyancy acts as a diode and each clock cycle moves salt one "stroke" downward, as in a charge pump. Fresh water collects in a top header and brine plus settled silt in a bottom sump. A photovoltaic panel charges the stack directly as a current source, and a one-bit conductivity gate fixes product quality across seasonal salinity swings. Performance figures are scaling estimates, not test results.

## Background & Prior Work
Capacitive deionization (CDI) suits 1–5 g/L water but normally uses pumped flow through sub-millimetre spacer channels, often with ion-exchange membranes, which clog in turbid water and need a supply chain. Oren and Soffer's electrochemical parametric pumping (1978, 1983) used a carbon-electrode column with a four-step cycle of charge, pump forward, discharge, pump in reverse. It reached head-to-head concentration ratios up to 150, but only with mechanically reversed, synchronized flow through a separator. Electrogravitational demineralization (1950s, recalled, not surfaced by search) used ion-exchange membranes to create rising depleted and sinking enriched layers under direct current. Buoyant stratification at vertical electrodes is well documented in copper electrolysis and lead-acid batteries, where it is treated as a nuisance.

This concept differs in three ways. It has no membrane or separator. Depletion and enrichment are separated in time on the same plates, not across a membrane. Natural convection replaces the reversing pump.

## Competitive Landscape & Strategic Edge
Village options today are reverse-osmosis kiosks (membranes, pressure pumps, technicians), commercial membrane CDI modules, solar stills (large area per litre) and rainwater storage (dry-season shortfall). CDI research has pursued faster cycles, thinner channels and better membranes. All of these raise fouling sensitivity and the precision of parts needed. The blind spot is that concentration polarization and stratification are treated as losses. Running slowly, on the sun's timescale, makes them the separation mechanism and removes every narrow passage. The trade is higher electrode area and electricity per litre in exchange for no pumps, no membranes, two valves and plates that can be brushed clean. That trade favours places where photovoltaics are cheap and technicians are absent.

## Core Concept
**Architecture.** Each module is a sealed, foam-insulated vertical tank 0.6–1.0 m tall. It holds parallel vertical electrode sheets with open, spacer-free gaps of 5–8 mm. Electrodes are activated-carbon cloth (2–3 plies) or binder-bonded activated-carbon coatings at 0.4–0.6 kg carbon/m², on 0.2–0.5 mm graphite-foil collectors, bused alternately as anode and cathode. A product header above the plates holds 10–15% of the gap volume. A conical brine and sludge sump below holds 15–20%. Feed enters through a horizontal perforated diffuser at about 0.3 of the height, from an elevated constant-head tank that stays hydraulically connected. The only actuators are two normally-closed pinch valves on silicone tubing, one at the top for product and one at the bottom for brine, each with a flow restrictor.

**Mechanism.** The column runs on a two-phase, non-overlapping clock.
- **Phase φ1 (charge):** every plate electrosorbs ions. A film depleted by δc_c forms on each face. It is lighter (Δρ/ρ ≈ 7×10⁻⁴ per g/L NaCl) and rises as a laminar boundary layer until it meets ambient water of equal density, a stroke ℓ_c = δc_c/(dc/dz).
- **Phase φ2 (discharge):** every plate releases ions. The enriched film sinks ℓ_d = δc_d/(dc/dz).

Because all plates share one phase, rising and sinking films never coexist. Interior deficits and surpluses cancel over a cycle. The net effect is transport J = Γ(ℓ_c + ℓ_d) per cycle from header to sump, where Γ is the salt electrosorbed per unit column height. Steady product per cycle is P = J/(c_F − c_P).

In digital-design terms, the electrodes are the flying capacitors of a Dickson charge pump, the strata are its storage nodes, and buoyancy is the diode. Salt descends a concentration ladder longer than one electrosorption stage could span. Discharge is deliberately fast, because δc_d has no upper bound while δc_c cannot exceed the local concentration. Dense films therefore fall most of the way to the sump in one stroke.

**Operating point (estimates from laminar free-convection scaling).** For a height of 0.6 m and δc ≈ 0.5 g/L:

| Quantity | Estimate |
|---|---|
| Rayleigh number, Ra = gβδcH³/(νD) | ≈ 5×10¹¹ |
| Film thickness, δ ≈ H·Ra^(−1/4) | ≈ 0.7 mm |
| Film velocity, u ≈ (D/H)·Ra^(1/2) | ≈ 1.7 mm/s |
| Sustainable salt flux, D·δc/δ | ≈ 1.8×10⁻⁵ mol/m²/s |
| Equivalent current at charge efficiency ~0.6 | ≈ 3 A/m² |
| Salt stored per electrode pair (assuming 6–10 mg/g, typical of membrane-less carbon CDI at 1.0–1.2 V) | ≈ 6–10 g/m² |
| Charge time / discharge time | 1.5–3 h / 20–40 min |
| Ohmic drop across a 6 mm gap at 0.1 S/m | ≈ 0.18 V |

If the stroke efficiency φ = J/(ΓH) is 0.2–0.4 (to be measured), about 2–3 g/m² reaches the sump per cycle. For a 3 g/L feed and 0.45 g/L product, that is about 1 L of product per m² per cycle, or 2–3 L/m²/day at two to three solar cycles. Electricity use is about 2–8 kWh/m³. Productivity scales roughly as δc/(c_F − c_P)², so 1–2 g/L feeds yield several times more.

**Hydraulics and state machine.** A microcontroller, or equivalent discrete logic, steps through fixed states.
1. CHARGE.
2. SETTLE for 5 min.
3. GATE: if the top-header conductivity is below about 0.9 mS/cm (≈0.45 g/L NaCl, under 200 mg/L sodium), open the product valve for a metered time. Otherwise skip.
4. SHARE.
5. DUMP.
6. SETTLE.
7. BRINE: open the sump valve for a time proportional to the product released, which sets recovery at 70–85%.

Opening either valve lets feed enter at the diffuser by hydrostatic head. The denser feed below displaces lighter product upward in stable plug flow, at a slot velocity of 0.5 mm/s or less. Skipped product pulses are total-reflux cycles. The one-bit gate therefore raises the reflux ratio automatically when dry-season salinity climbs, with no setpoint tuning. Silt and oxidized iron settle through the open gaps into the sump and leave with the brine.

**Electrical.** Hydraulically isolated columns are wired in series, for example six columns for a "12 V" panel. The panel is connected directly as a current source, which charges capacitive electrodes without the resistive loss of a voltage source. A shunt clamp (a TL431-class regulator with a transistor) limits each column to 1.2 V. Two strings run in antiphase. Before a charged string is dumped, it is connected to the discharged string until their voltages equalize. This is charge recycling as in adiabatic logic, and it supplies about half the next charge, roughly halving panel ampere-hours per litre. The remainder dumps through a resistor or LED lamp. Polarity is swapped every few cycles as wear-levelling against anode oxidation.

**Design rules.**
- Keep the Péclet number u·g²/(D·H) at 30 or more, so films transit vertically faster than they diffuse laterally (about 70 for the figures above, with gap g = 6 mm).
- Keep column voltage at 1.2 V or less, so no gas bubbles stir the column.
- Insulate with 25–50 mm of foam, or bury the column, because a 1 K lateral temperature difference carries the buoyancy of about 0.4 g/L of salt.
- Use diffuser inlets, not jets.

**Optional embodiment.** The electrodes can be split into three or four vertical segments, clocked in a same-phase ripple (top-first on charge, bottom-first on discharge) with a separate clamp per salinity zone. Adjacent segments must never be driven in opposite phase, because counter-moving films would collide and mix. That risk is why the unsegmented column is the primary embodiment.

## Physics & Logical Feasibility
Every element is established physics. Electrosorption in carbon double layers is standard CDI. Solutal free convection at vertical electrodes, and the stable stratification it produces, is documented for copper electrolysis and lead-acid cells. The "filling-box" behaviour of buoyant boundary layers in closed containers is classical. No thermodynamic limit is approached: the minimum work for this separation is about 0.1 kWh/m³, against an estimated 2–8 kWh/m³ here.

Mass balance closes. With a 3 g/L feed, 0.45 g/L product and 75% recovery, the brine is about 10.6 g/L. Throughput is bounded by film mass transfer, at most about 23 g of salt per m² in six sun-hours, and the estimates respect that bound.

The critical assumptions are laminar films with limited entrainment, thermal quiescence and adequate stroke efficiency. The same slow, stable displacement that protects stratification limits output per unit area.

## Implementation Readiness & Key Constraints
All components exist: carbon cloth or coated carbon, graphite foil, acrylic or HDPE tanks, pinch valves, conductivity probes, microcontrollers and small photovoltaic panels.

- **Months 0–4:** a transparent single-gap column with dye or schlieren imaging and a conductivity-probe ladder, to measure δc, stroke length and φ against current density, gap and height.
- **Months 4–9:** a six-column series string with the state machine and charge sharing, run on synthetic then turbid feeds through diurnal cycles.
- **Months 9–18:** two household-scale field units, about 20 L/day.

Estimated spend is under $30,000, within the $50,000 ceiling.

Key dependencies are low-cost electrode sheet (the dominant cost), collector corrosion resistance at the anode, and proof that insulation suffices in tropical diurnal temperature swings. The product is not disinfected, so chlorination or a ceramic filter must follow.

## Utility & Purpose
Chronic sodium intake from brackish drinking water is associated with hypertension and pre-eclampsia in coastal deltas. Affected households need sodium below roughly 200 mg/L from sources that swing seasonally between 1 and 5 g/L and run turbid in the monsoon. This device targets that niche. It has no membrane to replace, no pump to fail and no passage narrower than 5 mm. A villager can lift out the plates and brush them. Its quality control is one comparison. Beneficiaries are households, schools, clinics and water vendors in the Ganges–Brahmaputra, Mekong, Nile, Indus and similar deltas, and inland communities with brackish groundwater.

## Potential Applications & Impact
Beyond household units, modules gang in series strings for village kiosks. They could also pre-desalt feed for small reverse-osmosis units, soften or partially demineralize irrigation water for salt-sensitive seedlings, and polish harvested rainwater blended with pond water. The same clocked, buoyancy-rectified column could concentrate dilute ionic species for recovery, such as nutrients or lithium brines, wherever electrosorption works and density scales with concentration.

The broader contribution is methodological: designing electrochemical separators around natural convection and stratification instead of suppressing them. That opens a class of pump-free, multistage separators, capacitive analogues of the Clusius–Dickel column, whose stage count is set by clock cycles and not by hardware. Open publication keeps the diode-and-clock principle, the one-bit reflux gate and the charge-sharing topology free for local manufacture.

## Market/Adoption Feasibility (If Applicable)
All cost figures are estimates. A 20 L/day household unit needs about 7–10 m² of electrode pairs at 3 g/L feed, which is $120–240 at $15–30/m². Adding a 50 W panel, electronics and a tank gives $200–350 in total. Over four years that is roughly $7–12/m³, which appears comparable to hauled or vended water only at the low end of electrode cost, and local vended-water prices must be checked. Costs fall sharply for 1–2 g/L sources. Enablers are cheap photovoltaics, regional activated-carbon production from coconut shell or jute, and assembly with hand tools. Barriers are bulky area per litre, the need for a downstream disinfection step, and user trust, which a simple conductivity indicator can help build.

## Risk & Counterarguments
- **Low stroke efficiency:** entrainment, plate roughness or thermal convection may cut φ below 0.2, inflating area and energy. This is the main technical risk and the first experiment.
- **Electrode degradation:** carbon anodes oxidize, and natural organic matter and iron foul the carbon. Polarity swapping and brushing mitigate this, but lifetime is unproven.
- **Simpler alternative:** a mixed-batch open-gap CDI cell with more valves may match cost. The column's edge is multistage purity, high recovery and inherent settling.
- **Contaminants:** co-contaminants such as arsenic and pathogens are not reliably removed.
- **Brine disposal:** brine at about 10 g/L must return to saline water bodies, not fields.
- **Regulation:** drinking-water devices need local certification.

## Open Questions & Future Research Directions
- How do δc and stroke length scale with current density, gap, plate height and stratification strength, and where do films become unstable?
- Can textured or slightly inclined plates guide films and raise φ?
- What discharge rate gives single-stroke brine delivery without entrainment?
- How do mixed Ca/Mg/HCO₃ waters change selectivity and scaling in the brine zone?
- Does same-phase ripple segmentation improve top-zone polishing?
- Can multi-string stepwise charge sharing approach adiabatic recovery?
- Can locally made biochar electrodes replace commercial carbon?
- How do long-term fouling and the microbial ecology of a quiescent column develop under a daily polarity-swapped field?

## Novelty Threshold Justification
**Medium Novelty.** The underlying phenomena are each known. The closest prior art is Oren and Soffer's electrochemical parametric pumping ([Springer, 1983](https://link.springer.com/article/10.1007/BF00617523)), which needs a separator and mechanically reversed flow. Next closest are membrane-based electrogravitational cells (recalled) and stratification studies in electrolysis ([Electrochimica Acta](https://www.sciencedirect.com/science/article/abs/pii/001346869285020L)). My three searches found no CDI system that uses buoyancy as the rectifying element, though three searches cannot rule one out. The new elements are the membrane-free, spacer-free column, phase-clocked so that rising and sinking films are separated in time, combined with the one-bit reflux gate, hydrostatic two-valve displacement and current-source charging with charge sharing between strings.

## References & Prior Art Checks
- Oren, Soffer, "Water desalting by means of electrochemical parametric pumping II," J. Appl. Electrochem. 13 (1983): https://link.springer.com/article/10.1007/BF00617523
- Porada et al., CDI review, Prog. Mater. Sci. (2013): https://sciencedirect.com/science/article/pii/S0079642513000340?via=ihub%3D
- "Unsteady natural convection and mass transfer in copper electrolysis," Electrochimica Acta: https://www.sciencedirect.com/science/article/abs/pii/001346869285020L
- Recalled, not verified by search: Frilette (1957), electrogravitational transport; Baines and Turner (1969), filling-box convection; Porada et al. (2012), "Water desalination with wires."

**Prior art searched:**
1. "electrogravitational desalination demineralization natural convection depleted layer rises enriched layer sinks capacitive carbon electrodes membraneless". No electrogravitational or buoyancy-CDI hit; used the [Crooks group review](https://rcrooks.cm.utexas.edu/research/resources/Publications/rmc252.pdf) for context.
2. "capacitive deionization buoyancy-driven natural convection density stratification vertical electrodes pumpless quiescent column fresh water top brine bottom". No direct hit; used the copper-electrolysis stratification paper and a [CDI review](https://pmc.ncbi.nlm.nih.gov/articles/PMC9143758/).
3. "Oren Soffer "electrochemical parametric pumping" water desalting carbon electrodes flow reversal column separation". Used the Springer 1983 paper and the 2013 CDI review.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/buoyancy-rectified-capacitive-salt-pump-column-for-spacerless-brackish-water-desalting)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-buoyancy-rectified-capacitive-salt-pump-column-for-spacerless-brackish-water-desalting)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-buoyancy-rectified-capacitive-salt-pump-column-for-spacerless-brackish-water-desalting)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Buoyancy-Rectified-Capacitive-Salt-Pump-Column-for-Spacerless-Brackish-Water-Desalting.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Implementation-Guide-Buoyancy-Rectified-Capacitive-Salt-Pump-Column-for-Spacerless-Brackish.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Industry-Impact-Report-Buoyancy-Rectified-Capacitive-Salt-Pump-Column-for-Spacerless-Bracki.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/ST_Iz2CHvBAKVZktwJmVTr3z_2Z8kgoXjoxA1yh1B9o)
- [View Implementation Guide on Arweave](https://arweave.net/utMAQ3Dl7TZj1U3ptclgTg6wauIIqJoTtJjB_ehoVMY)

**Suggested Citation:**
> Unpatentable.org (2026). *Buoyancy-Rectified Capacitive Salt Pump Column for Spacerless Brackish Water Desalting.* Defensive Publication Series.
> https://unpatentable.org/innovation/buoyancy-rectified-capacitive-salt-pump-column-for-spacerless-brackish-water-desalting

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Planetary Boundaries",
  "published": "2026-11-27",
  "arweave_main_tx": "ST_Iz2CHvBAKVZktwJmVTr3z_2Z8kgoXjoxA1yh1B9o",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "utMAQ3Dl7TZj1U3ptclgTg6wauIIqJoTtJjB_ehoVMY",
  "value_unlocked": "$31B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
