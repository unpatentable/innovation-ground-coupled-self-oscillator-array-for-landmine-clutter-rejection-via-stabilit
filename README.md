# Ground-Coupled Self-Oscillator Array for Landmine Clutter Rejection via Stability-Margin Consensus

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Humanitarian Demining](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=humanitarian-demining)

---

### Why We Invented This Technology
Landmines and explosive remnants killed or injured 6,279 people in 2024 (about 90% civilians, close to half of them children), and tens of millions of people live beside land they cannot safely farm. Clearance is slow because metal-detector-only deminers can face up to 1,000 false alarms per real mine, while dual-sensor detectors (metal detector plus ground-penetrating radar) that cut false alarms by over 90% come from a handful of suppliers with proprietary, defence-derived designs. Honest sizing: patents and closed signal-processing are only one cause of the scarcity, alongside a tiny market (about $10 million a year) and military-grade pricing. If nothing changes, clearance in countries such as Ukraine, Myanmar, Syria and Afghanistan stays decades long, with thousands of casualties a year.

### The Innovation
## Abstract
An add-on confirmation head for existing humanitarian metal detectors replaces ground-penetrating radar (GPR) with a hexagonal array of low-cost electroacoustic cells. Each cell closes a gain–time-lag (n–τ) feedback loop through the ground itself. Borrowing combustion-instability practice from propulsion, the device measures how close the ground is to self-oscillation. A buried pressure-fuzed mine must contain a compliant, resonant lid, which lowers the instability threshold and pulls neighbouring cells into a common frequency and phase; solid scrap does not. Cells reach the verdict by neighbour-only consensus with fail-safe asymmetry: any locked cluster means "excavate as mine", while clutter dismissal requires unanimity among healthy cells. Estimated bill of materials is under $1,000.

## Background & Prior Work
Dual-sensor detectors (Minehound VMR3, AN/PSS-14, Tohoku University's ALIS) pair a metal detector with GPR. Their price relative to a standard detector was not checked here; "several times higher" is the brief's own unconfirmed estimate. Acoustic-to-seismic detection is an established alternative: buried mines resonate under acoustic drive, with significant resonances of a VS-2.2 mine reported at 80–650 Hz and a softening nonlinearity (Donskoy; Sabatier and Xiang; Korman). Norville and Scott, and Sutin et al., added time-reversal array focusing.

All of this work is open-loop: a source drives, a laser Doppler vibrometer scans, and software compares spectra. To my recollection it was never fielded for humanitarian use, mainly because of vibrometer cost and scan time. Self-excited (autoresonant) loops are established for MEMS and structural resonators, but my searches found no application to buried objects. This concept closes the loop through the soil and reads a stability boundary instead of a spectrum.

## Competitive Landscape & Strategic Edge
Dual-sensor vendors compete on GPR imaging and fusion algorithms, which need wideband RF hardware and defence-derived signal processing. Three blind spots follow:

- **Imaging is unnecessary.** Clutter rejection at an already-pinpointed alarm needs only a yes/no answer on one physical property, not an image.
- **Acoustic research chased the wrong goals.** It pursued standoff distance and scanning speed, which are military priorities irrelevant to a deminer kneeling at a single alarm.
- **Functional compliance is unexploited.** A pressure fuze requires a compliant element; scrap has none.

The strategic edge is commodity audio, radar and microcontroller parts, no ultra-wideband emissions, and retention of detectors that teams already own and are accredited to use.

## Core Concept
**Architecture.** The head is used only after the deminer's existing detector has pinpointed an alarm, so current drills are retained. Nineteen cells sit on a 35 mm hexagonal pitch (aperture about 175 mm). The head is carried on an arm from a bipod standing in the cleared lane and hovers 3–8 mm above vegetation-cut ground behind an open-cell foam skirt. Cells hang on elastomer isolators (10–20 Hz suspension resonance) so the ground is the only in-band mechanical path between them. Each cell contains:

- a 28–32 mm audio driver with ±1 mm excursion;
- a non-contact displacement sensor, either a 24–60 GHz Doppler radar IC with I/Q outputs or a laser-diode self-mixing interferometer (design target: 5 nm noise or better in 1 Hz bandwidth);
- a MEMS accelerometer, whose double-integrated output is subtracted to remove the cell's own reaction motion;
- a microcontroller sampling at 8 kHz.

**Ground-closed n–τ loop.** Each cell drives its actuator with u_i(t) = sat[n·(B∗x_i)(t − τ_i)], where:

- x_i is the measured ground displacement;
- B is a 120–1000 Hz band-pass, equalised to give flat loop gain on reference soil;
- n is the gain and τ_i the time lag.

This is the electronic counterpart of Crocco's n–τ flame model, with the ground in place of the combustion chamber. Let Y(ω) be the ground's force-to-displacement matrix between cells and G_a the actuator gain. The array becomes unstable when the largest eigenvalue of n·G_a·Y(ω)·diag(e^(−jωτ_i)) reaches 1.

Bare soil and solid scrap present a smooth, spring-like Y with weak, delayed inter-cell terms, so the threshold gain n* is high. A mine lid loaded by overburden soil is a mass–spring resonator. M cells above it share large, in-phase transfer terms and the matrix is nearly rank-one. The threshold n* then falls roughly as 1/M times the on/off-resonance contrast. The unstable eigenvector is the lid's piston mode, so the array physically performs a power iteration that concentrates drive on the target without central computation.

**Sub-threshold "bomb test" measurement.** As in rocket-engine stability rating, the system is pulsed, not allowed to run away:

1. Daily, null-calibrate on a rigid slab to record parasitic airborne coupling, then verify on a compliant surrogate in the test lane already used for detector checks.
2. Place the head on adjacent alarm-free ground and record n*_ref(τ).
3. Centre the head on the pinpointed alarm.
4. Step τ through 24 values from 0 to 8 ms, with per-cell detuning of ±5%, at three gains below the predicted threshold. At each step all cells emit a 5 ms seed burst.
5. Each cell fits the decay rate α_i(n) of its own ring-down and extrapolates linearly to α = 0 to obtain n*_i. If ring-down never exceeds three cycles, n*_i is logged as above range.
6. Throughout, a displacement governor clamps measured ground motion at 1 µm and drive pressure at 150 Pa.

One placement takes about 11 s (24 × 3 × 0.15 s).

**Distributed consensus verdict.** Each cell holds (f_i, θ_i, n*_i, health flag) and talks only to its six neighbours over a CAN or I²C chain. Two neighbours agree when their frequencies match within 2% and phases within 45°. Label gossip forms connected clusters in at most five rounds (array diameter is four hops). Cluster coherence is r = |Σa_i·e^(jθ_i)|/Σa_i and margin ratio is R = n*_ref/n*_target. Starting thresholds, to be tuned in trials:

- **MINE-LIKE:** any cluster of two or more adjacent cells with r ≥ 0.7 and R ≥ 2, or any single cell with R ≥ 3.
- **LAYER MODE:** all cells lock with R ≈ 1 at both placements; no verdict.
- **CLUTTER CANDIDATE:** all of the following hold:
  - no cluster forms;
  - at least 16 of 19 cells are healthy, including those over the pinpoint;
  - every healthy cell reports R < 1.3 at all τ;
  - reference displacement exceeded the sensitivity floor;
  - the metal-detector response is in the low-metal class.
- **NO VERDICT:** anything else; excavate normally.

The rule is deliberately asymmetric. A faulty or dissenting cell can force excavation but can never produce a dismissal. High-metal alarms (fragmentation mines, unexploded ordnance) are excluded from dismissal because those items need no compliant element.

**Team layer and optional embodiments.** Units on one task site exchange daily reference-margin statistics and adopt the median as the site threshold, logged with IMSMA task records for quality-assurance sampling. Two optional embodiments:

- **Hysteresis readout.** Brief capped limit cycles (0.5 s or less) measure hysteresis between ignition and extinction gain, exploiting the softening nonlinearity reported for soil–mine systems. This is unvalidated and may need amplitudes above the cap.
- **Non-magnetic actuators.** Piezo or synthetic-jet actuators replace drivers where magnetic-influence fuzes make driver magnets unacceptable.

## Physics & Logical Feasibility
All figures below are estimates from standard formulas, not measurements.

- **Drive force.** Near-field pressure of a small piston is p ≈ ρωa·v. For a = 15 mm and 1 mm excursion at 300 Hz (v ≈ 1.9 m/s), p ≈ 64 Pa, or about 0.045 N over 7 cm².
- **Ground response.** Disc-on-half-space stiffness is k ≈ 4Ga/(1−ν). Loose soil (G ≈ 1.5×10⁷ Pa, ν ≈ 0.3) gives k ≈ 1.3×10⁶ N/m and about 35 nm displacement. Stiff soil (G ≈ 10⁸ Pa) gives about 5 nm, at the sensor floor, so it correctly yields "no verdict".
- **Reaction motion.** A 150 g cell moves F/(mω²) ≈ 84 nm, comparable to the signal, so accelerometer subtraction is mandatory; 84 nm at 300 Hz is 0.3 m/s², easily resolved.
- **Sensor demand.** At 60 GHz, 5 nm corresponds to 4πδ/λ ≈ 1.3×10⁻⁵ rad. This is demanding and is the main prerequisite to verify.
- **Safety.** Total array force is below 1 N and motion is capped at 1 µm. Pressure fuzes operate at tens of newtons or more with millimetre-scale travel (from recall).

## Implementation Readiness & Key Constraints
All parts are commodity items today. The roadmap has three phases:

1. **Months 0–12:** a single cell in a soil box with inert surrogates, to verify sensor noise floor, reaction subtraction and decay-rate extrapolation.
2. **Months 12–24:** the 19-cell head on test lanes with inert mine types across soils and moisture states, using CWA 14747-style detector test methodology.
3. **Months 24–48:** shadow-mode field trials in which every alarm is still excavated and verdicts are only logged. This builds the ground-truth dataset a national mine action authority needs for accreditation under IMAS.

Estimated development cost is $3–8 million, far under the ceiling. The main challenges are displacement sensing on rough or wet soil, wind and handling noise, parasitic airborne coupling between cells, and stiff, frozen or reconsolidated soils.

## Utility & Purpose
Manual deminers excavate every metal signal, and most are scrap; each investigation takes minutes of careful work (estimate). A cheap confirmation step that safely classifies a share of low-metal alarms as clutter raises square metres cleared per deminer-day. That returns farmland sooner and shortens exposure for communities living beside contamination, which causes over 6,000 casualties a year according to the brief. Beneficiaries are national mine action centres and NGO operators who cannot afford dual-sensor fleets. Before any dismissal authority is granted, "mine-like" verdicts already help supervisors choose excavation caution and prioritise tasks.

## Potential Applications & Impact
Beyond alarm confirmation, the same head can support:

- quality-assurance sampling of cleared land;
- screening of low-metal alarms in battle-area clearance;
- checking training lanes for the burial condition of targets.

The measurement principle, reading a buried structure's stability margin through a ground-closed feedback loop, transfers to locating voids under pavements, delaminations in concrete decks, shallow plastic utilities and archaeological cavities.

For research, an open hardware platform that outputs threshold-gain maps would let universities in affected countries build soil-specific datasets without laser vibrometers. Longer term, publishing the mechanism openly prevents an inexpensive acoustic confirmation layer from being enclosed by the same proprietary dynamics that keep GPR dual sensors scarce.

## Market/Adoption Feasibility (If Applicable)
Estimated parts cost is about $25 per cell and $500–800 per head (my estimate, not quoted prices), assembled from audio drivers, consumer radar ICs, MEMS accelerometers and microcontrollers that regional workshops can source. Adoption builds on existing practice: the owned detector stays primary, daily test-lane checks already exist, and records attach to IMSMA. Barriers are accreditation by national authorities, operator liability, donor conservatism and training time. Shadow-mode deployment lowers these barriers because it changes no clearance decision while evidence accumulates. Open firmware and published thresholds allow independent audit.

## Risk & Counterarguments
A false dismissal can kill, and no field data exist for this device; every threshold above is a starting value.

- **Depth.** Resonance contrast falls with burial depth, so anti-personnel mines deeper than roughly one lid diameter may not lower the threshold.
- **Soil.** Reconsolidated or very stiff soil suppresses contrast, and soil inhomogeneity is a documented source of false indicators.
- **Non-compliant mines.** Soil-filled, damaged or non-compliant mine designs may not respond.
- **Compliant clutter.** Bottles, cans and burrows will be flagged mine-like, limiting the rejection rate; the brief's 90% figure is not claimed here.
- **Sensor performance.** The noise target may not be met outdoors.

Dismissal must remain prohibited until national accreditation.

## Open Questions & Future Research Directions
- How does the margin ratio vary with mine type, depth, soil class and moisture, and what dismissal depth can be certified?
- Does extrapolated threshold gain outperform a conventional swept-sine admittance matrix measured with the same hardware at equal measurement time?
- Can ignition–extinction hysteresis be read below the 1 µm cap?
- Which displacement sensor (24 GHz, 60 GHz or self-mixing) best tolerates rough, wet or sparsely vegetated surfaces?
- Can metal-detector polarizability estimates be co-registered with the locked-cluster centroid to tighten the low-metal gate?
- Would larger-pitch arrays serve anti-tank mines?

## Novelty Threshold Justification
**Medium Novelty.** The components are known: open-loop acoustic-seismic mine detection, time-reversal array focusing, and autoresonant loops for MEMS and structures. The closest patent found, [US 8,797,828](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8797828), adjusts exciter modulation from vibration-sensor data but is not a self-oscillating loop. Three elements are new relative to these:

- the ground's admittance closes a per-cell n–τ loop, and the extrapolated instability threshold is the measurand;
- synchronisation of independently clocked cells through the buried lid is the discriminator;
- an asymmetric neighbour-consensus rule is gated by metal class.

Three searches found no anticipation, which does not prove absence.

## References & Prior Art Checks
Found by search:

- Sabatier and Xiang group, [Acoustic Technology for Landmine Detection (DTIC)](https://apps.dtic.mil/sti/tr/pdf/ADA421235.pdf)
- Donskoy, [Resonance and Nonlinear Seismo-Acoustic Land Mine Detection](https://cdn.intechopen.com/pdfs/809/InTech-Resonance_and_nonlinear_seismo_acoustic_land_mine_detection.pdf)
- [Nonlinear acoustic techniques for landmine detection (JASA)](https://pubs.aip.org/asa/jasa/article-abstract/116/6/3354/545196/Nonlinear-acoustic-techniques-for-landmine)
- Sutin et al., [Wideband nonlinear time reversal seismo-acoustic method](https://www.researchgate.net/publication/24264759_Wideband_nonlinear_time_reversal_seismo-acoustic_method_for_landmine_detection)
- Norville and Scott, in [SPIE Vol. 5794](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/5794.toc)
- [False Indicators to Acoustic-to-Seismic Buried Landmine Detection](https://www.researchgate.net/publication/235149977_False_Indicators_to_Acoustic-To-Seismic_Buried_Landmine_Detection)
- [Phase control of self-sustained vibration](https://www.researchgate.net/publication/243365762_Phase_control_of_self-sustained_vibration)
- [Resonance frequency tracking schemes](https://arxiv.org/pdf/2304.11889)

From recall, not searched: Crocco n–τ model; Kuramoto synchronisation; Prada and Fink iterative time reversal; IMAS 09.10; CWA 14747; Minehound VMR3, AN/PSS-14, ALIS.

**Prior art searched:**
1. Query: `buried landmine detection self-excited oscillation positive feedback loop soil vibration resonance tracking acoustic seismic`. Used the DTIC report, the Donskoy chapter, the JASA abstract and US 8,797,828; no self-excited scheme was found.
2. Query: `landmine acoustic detection array time-reversal focusing OR "coupled oscillators" OR synchronization soil-mine resonance vibrometer array`. Used SPIE Vol. 5794 (Norville and Scott), Sutin et al. and the false-indicators paper; no synchronisation-based detection was found.
3. Query: `"autoresonance" OR "self-oscillation" OR "self-excited" OR "phase-locked loop" buried mine OR "buried object" detection ground vibration feedback gain threshold stability`. Used the autoresonance and resonance-tracking papers; in the landmine results, phase-locked loops appear only as vibrometer demodulators.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/ground-coupled-self-oscillator-array-for-landmine-clutter-rejection-via-stability-margin-consensus)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-ground-coupled-self-oscillator-array-for-landmine-clutter-rejection-via-stability-margin-consensus)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-ground-coupled-self-oscillator-array-for-landmine-clutter-rejection-via-stability-margin-consensus)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Ground-Coupled-Self-Oscillator-Array-for-Landmine-Clutter-Rejection-via-Stability-Margin-Consensus.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Ground-Coupled-Self-Oscillator-Array-for-Landmine-Clutter-Rejection-vi.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Ground-Coupled-Self-Oscillator-Array-for-Landmine-Clutter-Rejection-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/0nXVAB55JVDHl3ahibxBnLv26LqtgcGA85smr5T1LFE)
- [View Implementation Guide on Arweave](https://arweave.net/3CZ8gnbZ7AONZAn-jc5GW-35TFaD2B8DkyNSXHHbuwE)

**Suggested Citation:**
> Unpatentable.org (2026). *Ground-Coupled Self-Oscillator Array for Landmine Clutter Rejection via Stability-Margin Consensus.* Defensive Publication Series.
> https://unpatentable.org/innovation/ground-coupled-self-oscillator-array-for-landmine-clutter-rejection-via-stability-margin-consensus

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Humanitarian Demining",
  "published": "2026-12-02",
  "arweave_main_tx": "0nXVAB55JVDHl3ahibxBnLv26LqtgcGA85smr5T1LFE",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "3CZ8gnbZ7AONZAn-jc5GW-35TFaD2B8DkyNSXHHbuwE",
  "value_unlocked": "$46B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
