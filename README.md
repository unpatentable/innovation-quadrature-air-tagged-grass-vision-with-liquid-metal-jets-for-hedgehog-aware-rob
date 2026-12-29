# Quadrature Air-Tagged Grass Vision with Liquid-Metal Jets for Hedgehog-Aware Robotic Mowers

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Computer Vision](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=computer-vision)

---

### Why We Invented This Technology
European hedgehogs, a declining species, forage at night and tend to freeze or curl up when threatened, so robotic mowers can run into them and cut them. Rescue centres report growing caseloads. A German study by Berger documented roughly 370 cut hedgehogs over about 16 months, with close to half dying (figures from memory, not confirmed in this search). That is a minimum, because many injured animals hide and are never found; the total across Europe is unknown. Survivors may need weeks of care from largely volunteer-run centres, and if nothing changes a threatened animal keeps losing individuals to a routine garden chore. People also gain through fewer injured animals to find and less strain on rescues. The best current answer is to mow only in daylight, which is free and helps, but it depends on every owner complying and does not protect hedgehogs that are out or resting in grass by day. Some newer mowers have cameras, but I found no independent test showing they reliably recognise a small, still hedgehog in low light, and they do nothing for the many camera-less machines already in gardens. In [2021 carcass tests of 18 mowers](https://doi.org/10.3390/ani11051191), no machine detected juveniles under 200 g, and heavier animals were detected only by contact. [Later tests of 19 models](https://www.researchgate.net/publication/376893648_Testing_the_Impact_of_Robotic_Lawn_Mowers_on_European_Hedgehogs_Erinaceus_europaeus_and_Designing_a_Safety_Test) recorded just one no-contact detection, and none of those mowers used camera vision.

### The Innovation
## Abstract
Camera systems for robotic mowers try to recognise a hedgehog. This invention reverses the task: grass must prove that it is grass. A clip-on module puffs air at the lawn ahead in three lanes, using silicone diaphragms with embedded liquid-metal coils. Neighbouring lanes pulse a quarter-cycle apart. A low-cost infrared camera checks that each patch sways at the puff frequency and with its own lane's phase. Stiff-spined, motionless animals do not answer and appear as a still island. A spring-loaded foot then triggers the mower's own collision reflex, so no electronic access is needed. The hedgehog's freezing becomes the detection signal. Published openly, the design could be added to many mowers already in gardens. It has not yet been built or tested.

## Background & Prior Work
A [2021 cadaver study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8143328/) of 18 mowers found none detected hedgehogs before contact, and juveniles under 200 g went undetected. [Husqvarna](https://www.husqvarna.com/sg/learn-and-discover/press-room/qa-about-robotic-mower-safety/) and [others](https://www.heise.de/en/news/Robotic-mowers-Thermal-sensors-for-hedgehogs-arms-for-edge-cut-11445660.html) now offer AI or thermal sensing, mainly in new machines. The closest mechanism is [Nguyen et al., 2012](https://www.researchgate.net/publication/261129910_A_novel_approach_for_a_double-check_of_passable_vegetation_detection_in_autonomous_ground_vehicles): a vehicle blows on vegetation and treats whatever moves as passable. Blow-and-watch is therefore not new. Quadrature lane tagging, coil-referenced demodulation and the borrowed collision reflex are the differences.

**Incumbent and margin:** the main technical alternative is buying a new AI-vision mower; this retrofit should cost about one-eighth as much in parts.
**Basis:** about $1,000 for an entry-level AI mower (recalled) ÷ $125 estimated parts = 8. Daytime-only mowing is free and should continue; this module covers lapses.

## Competitive Landscape & Strategic Edge
Husqvarna, Segway Navimow, Anthbot and Sunseeker are competing on better recognition: larger training sets, LiDAR and thermal cameras. These features sell new mowers and leave the installed base largely unprotected. The searches found one add-on lead, a front thermal camera for Sunseeker's own S7, and nothing shown to fit other brands. The shared blind spot is treating a motionless animal as a hard target. Recognition must cope with every posture, age and lighting condition, and an unfamiliar view may be missed silently. Here, an unfamiliar object is simply something that fails to sway correctly. Dirt on the lens or a dead jet also removes the answer, so common faults lead to a stop rather than a missed animal.

## Core Concept
**Principle.** Grass blades and hedgehog spines differ greatly in bending stiffness. Treat each as a cantilever with tip deflection δ = qL⁴/(8EI), where q is drag per unit length. Assume a grass blade 3 mm wide and 0.2 mm thick, with 25 mm free length and E ≈ 300 MPa: EI ≈ 6×10⁻⁷ N·m². For a spine 1 mm in diameter and 22 mm long, with E ≈ 4 GPa, EI ≈ 2×10⁻⁴ N·m². In a 1.4 m/s airflow, the grass tip moves about 0.43 mm and the spine about 0.0002 mm, roughly a 2,000-fold contrast. The blade's natural frequency is about 28 Hz, so it follows an 8 Hz puff. These are calculated estimates; spines can also pivot at the skin, which needs measurement. Curling up presents more spines and strengthens the signal.

**Liquid-metal jets.** Three sealed cavities sit side by side at 120 mm pitch. Each is closed by a pre-stretched silicone diaphragm, 113 mm in diameter and 2 mm thick. An eight-turn spiral channel, 1 × 1 mm in section and about 1.5 m long, is filled with Galinstan and sits over a ring of N42 magnets (radial field about 0.15 T, to be confirmed by simulation). Coil resistance is about 0.44 Ω. A 3 A peak current gives about 0.67 N, enough for the estimated 0.62 N air load when pre-stretch tunes the diaphragm near 48 Hz with Q ≤ 3. A 6.5 mm peak-to-peak stroke drives air through a 120 × 4 mm slot at about 10 m/s peak, giving an estimated 1.3–1.5 m/s at the grass. The embedded coil keeps the diaphragm soft and sealed, has no metal wire to fatigue, and leaves no narrow voice-coil gap for grit to jam. It also senses: its back-EMF, roughly 0.15 V, reports when the diaphragm actually moved. That measured motion, not the drive command, is the camera's timing reference.

**Quadrature tagging.** The 48 Hz carrier is switched on for three strokes and off for three, making an 8 Hz tag. The outer lanes run at 0° and the centre lane at 90°. This borrows frequency tagging from cognitive neuroscience, where a stimulus flickering at a known rate lets its brain response be picked out of noise. Quadrature is deliberate. Opposite phases would cancel at lane boundaries and create false still strips; quadrature keeps about 71% of the amplitude there, with an intermediate phase of 45°. Mower shake has one phase across the whole image, so it cannot match both lane phases. Wind gusts are not synchronised to either.

**Imaging and decision.** A global-shutter monochrome camera (OV9281 class, 640 × 400, 120 frames/s) views a strip 22–34 cm ahead of the bumper at about 0.7 mm/pixel. Strobed 850 nm LEDs surround the lens closely, so moving grass shadows fall mostly out of view; an offset lamp could make a still animal appear to sway. Processing runs as follows:
1. Cancel mower motion with a ground-plane homography from tracked features and an inertial sensor.
2. Divide the 36 × 12 cm strip into 2 cm ground-fixed cells and track each cell's displacement d(t), removing slow drift.
3. Compute Z = (2/N) Σ d(t)·exp{−i[ωt + φ_lane − φ_row(t)]}, where ω = 2π × 8 rad/s. Here ωt comes from the coil's back-EMF, and φ_row is the air-travel lag for the row the cell currently occupies. It is learned on open grass and updated every frame, because the lag changes as the mower approaches.
4. Accept a cell as grass only if |Z| ≥ 0.10 mm, |Z| ≥ 4σ, and its phase error is within ±35°. Estimate σ from off-tag frequencies.
5. Trigger if a connected silent region reaches 3 × 3 cells (6 × 6 cm), or if fewer than 60% of all cells answer. A juvenile footprint of about 12 × 8 cm covers roughly 24 cells.

At 0.35 m/s each cell is visible for 0.34 s: 41 frames or 2.7 tag cycles. Assuming 0.1-pixel tracking noise per frame, σ is about 0.016 mm, against an expected grass signal of about 0.27 mm. Stones, toys and bare patches also trigger avoidance, which is acceptable. Walking animals fail too, because their movement does not match the tag.

**Borrowed reflex.** The module clips to the mower's floating shell. A cleated foot, held up by a powered electromagnet, drops on a spring to a point about 5 cm ahead of the bumper, on ground already cleared. As the mower advances, the braced foot pushes the shell backwards relative to the chassis. The existing collision sensor sees a bump, and the mower reverses and turns. A small gearmotor re-cocks the foot once the inertial sensor confirms reversal. Loss of module power also drops the foot. Allowing 0.25 s for the drop and 0.20 s for the mower's response, travel at 0.35 m/s is 16 cm, leaving about 6 cm before the bumper reaches the animal. The recommended maximum speed is 0.45 m/s, where the margin falls to about 2 cm.

**Variants.** Disclosed alternatives include 5–12 Hz tags, phase offsets of 60–120°, pseudo-random phase codes, two to six lanes, EGaIn in warm climates, and other coded air sources with a measured airflow reference. Mowers with an accessible stop interface can use it instead of the foot. An ambitious option omits the foot and nudges the shell magnet with an electromagnet; it risks masking a genuine collision and is not recommended without certification.

## Physics & Logical Feasibility
Air momentum, bending and electromagnetic force are all conventional. Coil heating is about 2 W per jet while on, or 3 W for all three at 50% duty. Drive losses, processing, lighting and the holding magnet bring the total to about 7 W, so a 36 Wh battery lasts roughly five hours. The expected grass signal is about 2.7 times the acceptance threshold. Thick, sheltered or water-matted blades may fall below it, and these cause unnecessary turns rather than unsafe approval.

Critical assumptions are the achieved airflow at 27–37 cm slant range, tracking noise in real grass, and enough back or flank visible above the lawn. The method suits maintained lawns of about 3–6 cm. The mower must have a displacement-type collision sensor that responds to the foot. Galinstan is chosen because EGaIn melts near 15.5 °C and could solidify on cool nights.

## Implementation Readiness & Key Constraints
All components exist; the integration is untested. Work should proceed through these gates:
1. **Jet bench:** map airflow and back-EMF, targeting at least 1.3 m/s across the strip.
2. **Grass bench:** measure sway in dry, dewy and rain-wet turf.
3. **Static targets:** test adult and juvenile dummies with realistic spine stiffness, plus ethically sourced cadavers.
4. **Moving trials:** test the blade-disabled mower at 0.25–0.45 m/s.
5. **Independent trial:** publish misses, false stops and stopping distances for each mower model.

This fits a two-year programme if gates 1 and 2 pass early, since no new material is needed. The hardest dependencies are foot compatibility across shell designs, stabilisation on bumpy ground, and module mass, which must not bias the collision sensor. Gallium alloys attack aluminium, so the coils need secondary containment away from aluminium parts.

## Utility & Purpose
The module addresses a specific failure: an animal that stays still, close to the ground, in darkness, while an older mower approaches. It aims to turn the mower away before contact, without requiring its owner to buy another machine. Direct beneficiaries are hedgehogs, especially independent juveniles, along with wildlife rescue centres and mower owners. Toads and other small animals may be too small to form a 6 cm silent region, so no protection is claimed for them. Immediate uses include gardens where mowing runs past dusk, shared housing grounds and municipal lawns. The module complements daytime scheduling and pre-mowing checks, and should never be used to justify night mowing.

## Potential Applications & Impact
Beyond hedgehogs, the same test could reveal stones, hoses and dropped tools hidden from colour-based detectors. With stronger jets and re-derived thresholds, researchers could explore finding ground nests or fawns ahead of slow agricultural machinery, crop lodging, or fruit behind foliage. Each use needs separate validation.

As an enabling technology, quadrature air tagging gives computer vision a controlled mechanical question to ask of a scene. The answer reflects stiffness, which ordinary images do not directly show. The approach needs no animal training images, so rare postures and ages do not require new datasets. Its wider significance is a safety pattern for small robots: require positive evidence that the path is safe, rather than assuming safety when no hazard is recognised.

## Market/Adoption Feasibility (If Applicable)
Estimated small-batch parts cost is $125: camera $25, computer $18, LEDs $6, 29 g liquid metal $18, silicone and magnets $14, drivers $5, battery and charger $12, foot mechanism $12, and housing $15. Assembly, certification and retail margin are extra, so a finished product would cost more; community-built kits could stay close to parts cost. Diaphragms can be cast in printed moulds and replaced individually. Adoption could begin with rescue organisations and mower dealers testing a short list of common models. The main barriers are warranty concerns, recharging, and differences between mower shells. A published compatibility table would matter more than universal claims.

## Risk & Counterarguments
The most dangerous error is a false grass answer over an animal. Overhanging grass, moving belly fur, residual shadows or poor stabilisation could cause it. On-the-spot turns and reversing also expose ground outside the strip, so protection is incomplete. Frequent false stops could leave patches uncut and tempt owners to remove the module. A simple fan could replace the liquid-metal jets, but would lack their sealed diaphragm and built-in motion reference. Attachments may affect warranty, product liability and conformity with robotic mower safety standards; they must not obstruct guards, stop controls or lift sensing. Camera images should be processed locally and discarded. No "hedgehog-safe" label should be used before independent testing.

## Open Questions & Future Research Directions
How strongly do living hedgehogs' spines and flank fur respond to gentle 8 Hz puffs, and do the puffs cause distress? Observation under veterinary and ethical oversight should answer this before deployment. Further work should measure sway across grass species, dew loads and cutting heights, then compare quadrature tags with pseudo-random codes. Side-facing jets could cover turning arcs. Combining the silent-island test with a low-cost thermal array might reduce false stops, provided that thermal data can never overrule a silent result. Diaphragm life, coil leakage and end-of-life gallium recovery also need testing. A shared dataset of tagged grass responses would help others reproduce the method.

## Novelty Threshold Justification
**Medium Novelty.** [Nguyen et al.](https://www.researchgate.net/publication/261129910_A_novel_approach_for_a_double-check_of_passable_vegetation_detection_in_autonomous_ground_vehicles) already disclose blowing on vegetation and observing motion, so that principle is not claimed. Camera-based mower classification is also known, for example in [US9137943B2](https://patents.google.com/patent/US9137943B2/en), as are liquid-metal soft actuators. New relative to the art found is the combination of adjacent air lanes in phase quadrature, lane-specific phase acceptance with range-lag correction, and an embedded liquid-metal coil that both drives the puff and supplies its measured timing reference. The method then treats a compact non-answering region as a possible animal and invokes the mower's existing collision reflex. The search was limited, so this is not a legal novelty opinion.

## References & Prior Art Checks
- [Nguyen et al., ITSC 2012](https://dblp.org/rec/conf/itsc/NguyenKTSK12); [related thesis](https://www.researchgate.net/publication/265160356_Vegetation_Detection_and_Terrain_Classification_for_Autonomous_Navigation).
- [2021 hedgehog–mower study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8143328/).
- Recalled: Mao et al., "Soft electromagnetic actuators," *Science Advances*, 2020; Glezer and Amitay, "Synthetic Jets," 2002; Norcia et al., steady-state visual evoked potential review, 2015.

Search results were read as excerpts, not full documents.

**Prior art searched:**
1. "air jet blower agitates grass vegetation motion camera optical flow distinguish stationary animal or obstacle from grass robotic mower patent": used US9137943B2.
2. "robotic lawnmower hedgehog detection night camera AI test results juvenile hedgehog before contact retrofit add-on price 2026": used the 2021 study, Husqvarna and heise.
3. "Nguyen Kuhnert "double-check of passable vegetation detection" autonomous ground vehicles blowing air compressor wind vegetation motion optical flow": used the ITSC paper and thesis.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/quadrature-air-tagged-grass-vision-with-liquid-metal-jets-for-hedgehog-aware-robotic-mowers)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-quadrature-air-tagged-grass-vision-with-liquid-metal-jets-for-hedgehog-aware-robotic-mowers)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-quadrature-air-tagged-grass-vision-with-liquid-metal-jets-for-hedgehog-aware-robotic-mowers)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Quadrature-Air-Tagged-Grass-Vision-with-Liquid-Metal-Jets-for-Hedgehog-Aware-Robotic-Mowers.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Quadrature-Air-Tagged-Grass-Vision-with-Liquid-Metal-Jets-for-Hedgehog.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Quadrature-Air-Tagged-Grass-Vision-with-Liquid-Metal-Jets-for-Hedgeh.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/3JaKiYWr8RyBF04MhZpSCpxlr8cpakIp17CmsJVOuko)
- [View Implementation Guide on Arweave](https://arweave.net/xpFFOkPEY9GsrukG7Ewcw6ikVhxgbFoXFSKD40Me3I8)

**Suggested Citation:**
> Unpatentable.org (2026). *Quadrature Air-Tagged Grass Vision with Liquid-Metal Jets for Hedgehog-Aware Robotic Mowers.* Defensive Publication Series.
> https://unpatentable.org/innovation/quadrature-air-tagged-grass-vision-with-liquid-metal-jets-for-hedgehog-aware-robotic-mowers

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Computer Vision",
  "published": "2026-12-29",
  "arweave_main_tx": "3JaKiYWr8RyBF04MhZpSCpxlr8cpakIp17CmsJVOuko",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "xpFFOkPEY9GsrukG7Ewcw6ikVhxgbFoXFSKD40Me3I8",
  "value_unlocked": "$0.4B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
