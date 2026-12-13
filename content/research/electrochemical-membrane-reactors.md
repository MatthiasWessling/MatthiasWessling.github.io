+++
title = 'Electrochemical membrane reactors: a development fishbone'
date = '2026-11-12'
draft = false
summary = 'Ishikawa map of what must be co-developed for an electrochemical membrane reactor—membranes, electrodes, catalysts, coupled transport, electrolytes, cell architecture, observe/model, process integration and scale-up—with entry and expert layers grounded in group theses and papers.'
abstract = 'Ishikawa map of what must be co-developed for an electrochemical membrane reactor—membranes, electrodes, catalysts, coupled transport, electrolytes, cell architecture, observe/model, process integration and scale-up—with entry and expert layers grounded in group theses and papers.'
authors = ['Matthias Wessling']
publication = 'Research overview'
publication_year = '2026'
paper_url = ''
featured = true
image = '/images/blog/emr-fishbone.svg'
image_alt = 'Fishbone diagram of electrochemical membrane reactor development topics with cell architecture at the centre'
tags = ['electrochemical membrane reactors', 'CO2 reduction', 'gas diffusion electrodes', 'ion-exchange membranes', 'bipolar membranes', 'electrolytes', 'FCDI', 'paired electrolysis', 'biomass valorization', 'scale-up', 'fishbone']
+++

An *electrochemical membrane reactor* (EMR) couples a Faradaic reaction to selective ionic or molecular transport across a membrane (or membrane–electrode assembly) inside a continuous cell. The membrane is not a passive separator: it sets ionic pathways, pH gradients, product crossover, and often the accessible current density. The electrolyte is equally constitutive: composition, buffering, and multiphase state fix local reactant activity and which ions carry current. Developing such a reactor therefore fails if only one component is optimized. This note organizes the group’s work as an Ishikawa (fishbone) map. Related deep dives: *[ion-exchange membrane transport](/research/ion-exchange-membrane-transport/)*, *[gas diffusion electrode fundamentals](/research/gde-fundamentals/)*, *[spatio-temporal phenomena](/research/spatio-temporal-phenomena/)*, *[PEDOT:PSS](/research/pedot/)*.

**Status.** Taxonomy locked. Entry and Expert layers written for all nine bones. FCDI/ED and VRFB/DMFC retained as general-learning lenses; electrolytes are first-class; TEA and control/safety are not separate bones.

## How to read this note

| Layer | Audience | Content |
|---|---|---|
| **Entry** | New PhD / visitor | What the bone is, why it matters, challenges, named anchors |
| **Expert** | Group / reviewers | Mechanisms, theses, key DOIs, open gates |

## Fishbone overview

Spine (desired effect): **a durable, selective, scalable electrochemical membrane reactor**.

**F (cell architecture)** is the central integrator: it makes A–E manufacturable and G–I testable at scale.

<figure class="emr-fishbone">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1100 520" role="img" aria-labelledby="title desc">
  <title id="title">Electrochemical membrane reactor development fishbone</title>
  <desc id="desc">Ishikawa diagram with nine development bones feeding a central cell-architecture integrator and an EMR spine.</desc>
  <style>
    .spine { stroke:#1a1a1a; stroke-width:3; fill:none; }
    .bone { stroke:#1a1a1a; stroke-width:2; fill:none; }
    .rib { stroke:#444; stroke-width:1.2; fill:none; }
    .head { fill:#1a1a1a; }
    .label { font-family: "Iowan Old Style", "Palatino Linotype", Palatino, "Book Antiqua", Georgia, serif; fill:#1a1a1a; }
    .small { font-size:13px; }
    .tiny { font-size:11px; fill:#333; }
    .center { font-size:14px; font-weight:700; }
    .headtext { font-size:16px; font-weight:700; fill:#fff; }
    .sub { font-size:11px; fill:#555; }
    a { cursor:pointer; }
    a:hover .chip { fill:#f0f0f0; }
    .chip { fill:#fff; stroke:#1a1a1a; stroke-width:1.2; }
    .chip-f { fill:#1a1a1a; }
    .chip-f-text { fill:#fff; }
  </style>

  <!-- spine -->
  <line class="spine" x1="60" y1="260" x2="880" y2="260"/>
  <polygon class="head" points="880,230 980,260 880,290"/>
  <text class="label headtext" x="900" y="266">EMR</text>
  <text class="label sub" x="60" y="250">development causes</text>

  <!-- central F marker on spine -->
  <a href="#bone-f-cell-architecture--manufacturing">
    <rect class="chip-f" x="470" y="242" width="168" height="36" rx="4"/>
    <text class="label center chip-f-text" x="478" y="265">F Cell architecture</text>
  </a>

  <!-- upper bones -->
  <line class="bone" x1="180" y1="260" x2="180" y2="70"/>
  <line class="bone" x1="340" y1="260" x2="340" y2="70"/>
  <line class="bone" x1="700" y1="260" x2="700" y2="70"/>
  <line class="bone" x1="820" y1="260" x2="820" y2="110"/>

  <!-- lower bones -->
  <line class="bone" x1="180" y1="260" x2="180" y2="450"/>
  <line class="bone" x1="340" y1="260" x2="340" y2="450"/>
  <line class="bone" x1="700" y1="260" x2="700" y2="450"/>
  <line class="bone" x1="820" y1="260" x2="820" y2="410"/>

  <!-- angled ribs toward spine for classical fishbone look -->
  <line class="rib" x1="120" y1="120" x2="180" y2="180"/>
  <line class="rib" x1="280" y1="120" x2="340" y2="180"/>
  <line class="rib" x1="640" y1="120" x2="700" y2="180"/>
  <line class="rib" x1="760" y1="140" x2="820" y2="190"/>
  <line class="rib" x1="120" y1="400" x2="180" y2="340"/>
  <line class="rib" x1="280" y1="400" x2="340" y2="340"/>
  <line class="rib" x1="640" y1="400" x2="700" y2="340"/>
  <line class="rib" x1="760" y1="380" x2="820" y2="330"/>

  <!-- labels upper -->
  <a href="#bone-a-membranes--bipolar-junctions">
    <rect class="chip" x="70" y="48" width="220" height="34" rx="4"/>
    <text class="label small" x="82" y="70">A Membranes &amp; BPM</text>
  </a>
  <a href="#bone-b-electrodes--gas-diffusion-architectures">
    <rect class="chip" x="230" y="48" width="220" height="34" rx="4"/>
    <text class="label small" x="242" y="70">B Electrodes / GDEs</text>
  </a>
  <a href="#bone-c-catalysts--reaction-selectivity">
    <rect class="chip" x="590" y="48" width="220" height="34" rx="4"/>
    <text class="label small" x="602" y="70">C Catalysts / selectivity</text>
  </a>
  <a href="#bone-g-observe--model">
    <rect class="chip" x="730" y="88" width="200" height="34" rx="4"/>
    <text class="label small" x="742" y="110">G Observe &amp; model</text>
  </a>

  <!-- labels lower -->
  <a href="#bone-d-coupled-transport-multiphase--ionic">
    <rect class="chip" x="70" y="438" width="220" height="34" rx="4"/>
    <text class="label small" x="82" y="460">D Coupled transport</text>
  </a>
  <a href="#bone-e-electrolytes">
    <rect class="chip" x="230" y="438" width="220" height="34" rx="4"/>
    <text class="label small" x="242" y="460">E Electrolytes</text>
  </a>
  <a href="#bone-h-process-integration--paired-reactions">
    <rect class="chip" x="590" y="438" width="220" height="34" rx="4"/>
    <text class="label small" x="602" y="460">H Process integration</text>
  </a>
  <a href="#bone-i-scale-up-durability--systems">
    <rect class="chip" x="730" y="398" width="200" height="34" rx="4"/>
    <text class="label small" x="742" y="420">I Scale-up / systems</text>
  </a>

  <text class="label tiny" x="470" y="300">central integrator</text>
</svg>

  <figcaption>Click a bone label to jump to its section. F sits on the spine as the central integrator.</figcaption>
</figure>

| Bone | Theme | Role |
|---|---|---|
| [A](#bone-a-membranes--bipolar-junctions) | Membranes & bipolar junctions | Selectivity, water splitting, crossover, BPM junctions |
| [B](#bone-b-electrodes--gas-diffusion-architectures) | Electrodes & GDE architectures | TPB, porous collectors, tubular/flow electrodes |
| [C](#bone-c-catalysts--reaction-selectivity) | Catalysts & reaction selectivity | Faradaic efficiency, competing HER/OER, product slate |
| [D](#bone-d-coupled-transport-multiphase--ionic) | Coupled transport (multiphase + ionic) | Wetting/flooding *and* polarization/electroconvection |
| [E](#bone-e-electrolytes) | Electrolytes | Speciation, buffering, organic/multiphase media, anolyte–catholyte asymmetry |
| [F](#bone-f-cell-architecture--manufacturing) | Cell architecture & manufacturing | **Central integrator** — MEA, flow fields, modular cells, AM |
| [G](#bone-g-observe--model) | Observe & model | Operando diagnostics closed with multiscale models |
| [H](#bone-h-process-integration--paired-reactions) | Process integration & paired reactions | Anode–cathode pairing, chain coupling |
| [I](#bone-i-scale-up-durability--systems) | Scale-up, durability & systems | Area, lifetime, impurities, continuous salt/product loops |

**Scope.** Included for general learnings: CO₂RR EMRs, BPM electrolyzers, NRR/ammonia, biomass EMR, electrochemical H₂ compression, FCDI/ED, VRFB/DMFC. Materials-only link: neuromorphic/tissue PEDOT work. Out of spine: non-Faradaic gas-separation membrane reactors.

---

## Bone A — Membranes & bipolar junctions {#bone-a-membranes--bipolar-junctions}

### Entry

**Background.** The membrane defines which ions carry current, how much water and product cross, and whether local pH can be engineered (especially in bipolar membranes). Without a fit-for-purpose membrane, electrode and electrolyte advances do not translate into a reactor.

**Challenges.** Co-ion leakage; water management at BPM junctions; carbonate/alkaline stability; interfacial resistance; PFAS-free alternatives; matching conductivity to electrode kinetics and electrolyte ionic strength.

**Prior work (group).** LbL interface engineering (Abdu); BPM chronopotentiometry and catalysis (Wilhelm, Abdu, Femmer); selectivity as mobility × partition (Luo); porous IEMs for VRFB (Luo); BPM–ED modules (Balster); BPM CO₂ scale-up (Wrobel); DMFC membranes (Yildirim). Deep dive: *[IEM transport](/research/ion-exchange-membrane-transport/)*.

### Expert

The Twente→Aachen membrane arc supplies the EMR’s ionic foundation. Krol’s monopolar/bipolar chronopotentiometry mapped ohmic, limiting, and overlimiting regimes and tied water dissociation to the polarized interface ([1999](https://doi.org/10.1016/S0376-7388(99)00133-7), [1999](https://doi.org/10.1016/S0376-7388(99)00134-9)). Wilhelm’s BPM electrodialysis work and chronopotentiometric comparisons ([2001](https://doi.org/10.1016/S0022-0728(01)00348-5), [2002](https://doi.org/10.1016/S0376-7388(01)00696-2)) made water supply to the bipolar junction and salt leakage measurable design variables; high-current water-diffusion limitation was already identified as a BPM rate limit ([1998](https://doi.org/10.1016/S1383-5866(98)00058-6)). Asymmetric BPMs and interface layers improve product purity ([2002](https://doi.org/10.1021/ie010524n)).

Abdu’s *[Interface engineering of ion exchange membranes](https://publications.rwth-aachen.de/record/710113)* and LbL work showed that surface multilayers tune monovalent/multivalent selectivity and water splitting ([2014](https://doi.org/10.1021/am4048317)) and that catalytic multilayers can be placed at the BPM junction ([2013](https://doi.org/10.1021/am403019y)). Luo’s selectivity review and mobility×partition analysis ([2018](https://doi.org/10.1016/j.memsci.2018.03.051), [2020](https://doi.org/10.1016/j.memsci.2019.117645)) reframed counter-ion selectivity as constitutive membrane state rather than a single empirical number; porous IEMs for VRFB ([Luo thesis](https://publications.rwth-aachen.de/record/707249)) show how morphology trades conductivity against crossover—general learning for reactive EMRs. Continuum BPM water-splitting models resolve how fixed-charge and catalyst spatial distributions set junction kinetics ([2020](https://doi.org/10.1016/j.memsci.2020.118010)).

For CO₂ EMRs, Heßelmann et al. argued membranes must enter *holistic* process optimization, not only cell FE ([2023](https://doi.org/10.1002/adsu.202300077)). Wrobel’s thesis *[Scaling up CO₂ electrolysis with bipolar membranes](https://publications.rwth-aachen.de/record/1028636)* concludes industrial BPM–CO₂ electrolysis is achievable only with joint electrode, membrane, and simulation work. Pure-water-fed forward-bias BPM CO₂ electrolyzers ([2024](https://doi.org/10.1021/acsami.4c02799)) push the electrolyte–membrane coupling further (Bone E).

**Open gates.** BPM junction catalysis at industrially relevant current without salt leakage; carbonate-tolerant AEMs with quantified crossover–FE trade-offs; membrane descriptors that feed stack TEA without treating membrane resistance as a constant.

---

## Bone B — Electrodes & gas diffusion architectures {#bone-b-electrodes--gas-diffusion-architectures}

### Entry

**Background.** High-rate gas-fed EMRs need electrodes that co-supply gas, ions, and electrons. GDEs, tubular GDEs, mixer electrodes, and flow (slurry) electrodes are different answers to the same three-phase problem. VRFB slurry and FCDI flow electrodes teach percolation and contact resistance that transfer to reactive EMRs.

**Challenges.** Stable TPB; flooding vs dry-out; slurry percolation; graded porosity manufacturing; tubular vs planar scale-up.

**Prior work (group).** Brosch, Wiesner, Weber, Mohseni, Limper, Linnartz/Rommerskirchen/Percin, Wang (PEDOT). Deep dive: *[GDE fundamentals](/research/gde-fundamentals/)*.

### Expert

Vennekötter’s *[CO₂ Reduction in Electrochemical Membrane Reactors](https://publications.rwth-aachen.de/record/793058)* and the accompanying papers established that **electrode and reactor design**, not only catalyst identity, set the product spectrum ([2019](https://doi.org/10.1016/j.cej.2019.01.045)). Kriescher’s early CO₂RR used MEAs for gaseous reactants, locking the membrane–electrode unit as the default EMR motif. Microtubular CNT GDEs ([2014](https://doi.org/10.1016/j.elecom.2014.06.006)) and falling-film CO₂RR designs ([2023](https://doi.org/10.1016/j.elecom.2023.107487)) explore alternative gas–liquid geometries.

Brosch’s thesis shows the primary ecCO₂RR locus is the TPB, yet the active area is larger than a thin-line idealization ([Chem 2025](https://doi.org/10.1016/j.chempr.2025.102582)). Micromodel GDEs track operando wetting ([2022](https://doi.org/10.1002/smll.202204012)); electrowetting under polarization floods the catalyst layer and oscillates local pH ([2024](https://doi.org/10.1002/smll.202310427)). Wiesner’s two-phase morphological simulations and PTFE-coverage analysis ([2024](https://doi.org/10.1021/acsami.4c04641)) replace average-contact-angle thinking with mixed-wettability descriptors. Weber’s tubular SLM GDEs show that flow-by vs flow-through lumen modes shift product distribution (including methane)—architecture rewriting selectivity at fixed chemistry ([thesis](https://publications.rwth-aachen.de/record/990543); continuous tubular GDE reactor [2024](https://doi.org/10.1016/j.cej.2024.150031)).

Additive manufacturing of porous/mixer electrodes (Limper; [2021](https://doi.org/10.1016/j.elecom.2021.107176); Stiefel 3D-printed electrodes [2017](https://doi.org/10.1002/celc.201700662)) writes mass-transport pathways into the current collector. Flow electrodes (Rommerskirchen FCDI; Linnartz membrane-interface transport; Percin VRFB slurries; Padligur HMF oxidation with flow electrodes [2024](https://doi.org/10.1016/j.cej.2024.158374)) generalize “electrode” to a mobile percolating phase—general learning for continuous EMR operation.

**Open gates.** Concurrent wetting-state control under industrial current; durable patterned wettability; slurry rheology–conductivity operating windows transferable from FCDI/VRFB to reactive synthesis.

---

## Bone C — Catalysts & reaction selectivity {#bone-c-catalysts--reaction-selectivity}

### Entry

**Background.** Catalyst identity sets the intended Faradaic path; observed selectivity is co-determined by local pH, reactant activity, wetting, and electrolyte speciation (Bones D–E).

**Challenges.** Competing HER/OER; NRR false positives and low rates; C₁/C₂ branching; anode alternatives to OER; durability under carbonate/impurities.

**Prior work (group).** Kriescher, Vennekötter, Großeheide (CO₂RR); Kugler, Wei, Mürtz (N/ammonia); Kaubitzsch (organic carbonates); Stiefel, Di Marino, Bawareth (lignin); Bäßler (methanol oxidation).

### Expert

Group practice treats catalyst claims as inseparable from electrode microenvironment. Vennekötter’s “beyond the catalyst” framing ([2019](https://doi.org/10.1016/j.cej.2019.01.045)) is the methodological stance: product slate responds to electrode/reactor/electrolyte. Wei applied catalyst-modified GDEs in an EMR to overcome N₂ solubility limits ([thesis](https://publications.rwth-aachen.de/record/824880); three-phase NRR [2021](https://doi.org/10.1021/acsami.1c03698)). Kugler’s process-level Aspen assessment asked whether electrochemical NH₃ can compete with Haber–Bosch once air separation and downstream separation are included. Mürtz’s thesis stresses methodological hygiene for nitrogen chemistry and develops nitrate-reduction and urea electrosynthesis routes ([Joule 2024](https://doi.org/10.1016/j.joule.2024.04.004)) where rates and analytics are less ambiguous than classical NRR.

For biomass, Stiefel’s controlled lignin depolymerization in an EMR ([2015](https://doi.org/10.1016/j.elecom.2015.09.028)) and integrated mild electrochemical lignin conversion ([2016](https://doi.org/10.1039/c6gc00878j)) couple catalyst/electrode choice to membrane molecular-weight cut-off (Bawareth modeling [2019](https://doi.org/10.1021/acssuschemeng.8b04670)). Bäßler’s selective methanol oxidation supplies anodic alternatives to OER for paired electrolysis ([thesis](https://publications.rwth-aachen.de/record/1012205)).

**Open gates.** Anode catalysts that match cathodic CO₂RR rates under shared or asymmetric electrolytes; ammonia/nitrogen pathways that survive full-chain filters; standardized blank and crossover protocols for every new catalyst claim.

---

## Bone D — Coupled transport: multiphase & ionic {#bone-d-coupled-transport-multiphase--ionic}

### Entry

**Background.** Mass, charge, and phases move together. Gas–liquid–solid occupancy sets where reaction can occur; concentration polarization, electroconvection, and water dissociation set how ions reach that locus. FCDI/ED overlimiting physics shares mechanisms with reactive cells.

**Challenges.** Flooding/weeping; oscillating local pH; emulsion mass transfer; overlimiting spacer–field coupling; multi-ion mixtures; slurry percolation; micromodel→stack translation.

**Prior work (group).** Brosch/Wiesner/Wrobel/Padligur (multiphase); Krol/Dlugołecki/Roghmans/Stockmeier/Linnartz/Evdochenko/Femmer (ionic). Sibling notes: GDE, IEM, spatio-temporal.

### Expert

**Multiphase branch.** Operando micromodels show displacement patterns (fingering, corner flow, incomplete filling) controlled by mixed wettability ([2022](https://doi.org/10.1002/smll.202204012); SPH comparison [2025](https://doi.org/10.1016/j.ces.2025.121465)). Electrowetting under current makes the TPB a dynamical state ([2024](https://doi.org/10.1002/smll.202310427)). Wrobel quantified GDE weeping in BPM–CO₂RR at high current ([2023](https://doi.org/10.1016/j.cej.2023.145335))—flooding as a continuous, measurable flux, not a binary failure. Padligur’s multiphase HMF→FDCA work ([thesis](https://publications.rwth-aachen.de/record/1009045); biphasic oxidation [2023](https://doi.org/10.1021/acssuschemeng.3c01403)) extends the same logic to liquid–liquid EMR environments.

**Ionic branch.** Dlugołecki decomposed membrane, diffusion-boundary-layer, and double-layer resistances at low salt ([2010](https://doi.org/10.1016/j.memsci.2009.11.069))—essential whenever dilute feeds or RED-like gradients appear. Patterned/microgel interfaces accelerate or reshape electroconvection ([2014](https://doi.org/10.1038/srep04294); Roghmans [2019](https://doi.org/10.1002/admi.201801309)). Stockmeier measured 3D electroconvective velocity fields experimentally ([2021](https://doi.org/10.1016/j.memsci.2021.119846); [thesis](https://publications.rwth-aachen.de/record/856875)). Linnartz showed flow-electrode charge transport is fostered by particle percolation networks at membrane interfaces ([thesis](https://publications.rwth-aachen.de/record/850752)); optical–electric monitoring of percolation events ([2024](https://doi.org/10.1016/j.cej.2024.148749)) makes that network visible. Evdochenko/Femmer continuum models of charged multilayers and NF/IEMs close ionic transport without assuming bulk electroneutrality a priori.

**Coupling.** Concurrent-wetting continuum models for CO₂ GDEs ([2025](https://doi.org/10.1016/j.electacta.2025.146699)) are the explicit bridge: capillary state sets gas–liquid area, which sets local ionic/reactant fields and rates. Spacer mixing vs electric-field shadowing in overlimiting ED ([2026](https://doi.org/10.1016/j.memsci.2026.125644)) is the module-scale analogue.

**Open gates.** Capillary descriptors that feed reactive Nernst–Planck models; multi-ion chronopotentiometry under reactive EMR duty; contact-resistance laws for flow-electrode–membrane interfaces under continuous synthesis (not only desalination).

---

## Bone E — Electrolytes {#bone-e-electrolytes}

### Entry

**Background.** The electrolyte carries ionic current, sets bulk and local pH, stores dissolved reactants/products, and—when multiphase—hosts emulsions or flow-electrode suspensions. Changing supporting salt, buffer capacity, or solvent often moves selectivity more than a catalyst swap. With BPMs, anolyte and catholyte are a two-compartment design problem.

**Challenges.** Carbonate equilibria and CO₂ speciation; conductivity vs separation/crossover; buffer masking of local pH; organic/DES media; emulsion electrolytes; impurities/scaling; slurry “electrolytes”; matching anolyte/catholyte to membrane water management.

**Prior work (group).** Vennekötter electrolyte stability; Heßelmann microenvironment/pulsing; Di Marino DES lignin; Padligur multiphase; Kaubitzsch carbonates; FCDI/VRFB suspensions; pure-water BPM feeds.

### Expert

Vennekötter’s *[The electrolyte matters: Stable systems for high rate electrochemical CO₂ reduction](https://doi.org/10.1016/j.jcou.2019.04.007)* (2019) is the programmatic statement: electrolyte composition governs achievable rate and stability at least as strongly as catalyst choice. Microenvironment models that account for finite ion size near the electrode (Heßelmann thesis) make speciation and excluded-volume effects part of the reactor specification. Pulsed CO₂ electrolysis reorganizes the boundary-layer electrolyte state—reactant replenishment and carbonate dynamics on the pulse timescale ([2024](https://doi.org/10.1002/anie.202406924)). Pure-water-fed forward-bias BPM CO₂ electrolyzers ([2024](https://doi.org/10.1021/acsami.4c02799)) show how far anolyte/catholyte simplification can be pushed when the membrane junction supplies ionic products.

Di Marino’s thesis centres electrolyte as the enabling medium for lignin electrochemistry: deep eutectic solvents enable depolymerization ([2016](https://doi.org/10.1039/c6gc01353h)) while imposing electrode corrosion constraints ([2018](https://doi.org/10.1016/j.elecom.2018.04.011)); carboxylic-acid product distributions depend on that medium ([2019](https://doi.org/10.1002/celc.201801676)). Padligur’s biphasic and flow-electrode HMF oxidations treat the “electrolyte” as possibly two-phase or particle-laden ([2023](https://doi.org/10.1021/acssuschemeng.3c01403), [2024](https://doi.org/10.1016/j.cej.2024.158374)). Kaubitzsch’s organic-carbonate electrosynthesis maps solvent/electrolyte windows for non-aqueous EMR chemistry ([thesis](https://publications.rwth-aachen.de/record/943047)).

FCDI and VRFB contribute general learnings: continuous salt loops, slurry conductivity, and membrane–electrolyte contact under high ionic strength (Rommerskirchen; Percin; Luo porous IEMs). These are not side topics—they are electrolyte-engineering problems with mature experimental handles.

**Open gates.** Quantified BPM anolyte–catholyte recipes at high current without carbonate runaway; transferable descriptors from FCDI salt systems to reactive EMRs; organic/multiphase electrolyte stability windows vs membrane lifetime; reporting standards that list full electrolyte speciation alongside FE.

---

## Bone F — Cell architecture & manufacturing {#bone-f-cell-architecture--manufacturing}

### Entry

**Background.** Architecture converts materials and electrolytes into accessible area, residence time, and manufacturable stacks. This bone is the **central integrator** of the fishbone.

**Challenges.** Ohmic losses and maldistribution; manifolding of gas/liquid/electrolyte; sealing and membrane stress; reproducible MEA contact; modular platforms for fair component comparison.

**Prior work (group).** Vennekötter; Tim Femmer; Weber; Baitalow; FXC modular cells; Zängler EHC; flexible MEA modules (EP3877341).

### Expert

Cell architecture integrates Bones A–E. Vennekötter’s EMR thesis gave scale-up guidance while locating the remaining bottleneck in electrode/catalyst multiphase design—architecture without specified electrolyte and wetting control does not close CO₂RR. Kriescher’s MEA usage for gaseous reactants fixed the membrane–electrode unit as the default motif versus a tank cell with a distant separator. Early MEA hydrocarbon synthesis from CO₂(g) and water ([2014](https://doi.org/10.1016/j.elecom.2014.11.014)) sits on the same architectural line.

**Manufacturing as a design variable.** Weber’s SLM tubular GDEs make pore network and gas-access mode (flow-by vs flow-through) manufacturing choices that shift selectivity ([thesis](https://publications.rwth-aachen.de/record/990543)). Limper’s multi-level porosity mixer electrodes and related AM electrode work write passive mixing into metal current collectors. Tim Femmer’s DLP rapid prototyping lowered iteration cost for membrane devices and channel geometries ([thesis](https://publications.rwth-aachen.de/record/540792)). Stiefel’s additive manufacturing of electrochemical reactors/electrodes connects lignin EMR chemistry to printable hardware.

**Operational flexibility and platforms.** Baitalow’s switchable oxygen-depolarized cathodes couple architecture (GDE wetting/sealing) to safe mode switching; electrolyte breakthrough correlates with potential rise ([thesis](https://publications.rwth-aachen.de/record/995130)). Zängler’s tubular EHC and impurity-mitigation studies ([2024](https://doi.org/10.1016/j.ijhydene.2024.03.355), [2025](https://doi.org/10.1016/j.ijhydene.2025.150980)) treat reactor design under distribution-system constraints. Flexible MEA modules for FCDI/electrosynthesis and modular FXC cells institutionalize architectural learning: swap membrane, electrode, or electrolyte under fixed hydrodynamics.

**Open gates.** Design rules linking hydraulic diameter, membrane area, electrolyte recirculation, and current density without weeping runaway; standard modular interfaces for fair A–E comparisons; tubular vs planar manufacturing-yield break-even; MEA compression/contact-resistance protocols as reported experimental factors.

---

## Bone G — Observe & model {#bone-g-observe--model}

### Entry

**Background.** Diagnostics make internal state measurable; models are design tools only when they close on that state. Observation and modeling are therefore one bone.

**Challenges.** Optical access vs technical materials; pulse-resolved dynamics; concurrent wetting in continuum models; SNPP transport; BPM kinetics; stack-scale CFD cost; avoiding physics hallucination in surrogates.

**Prior work (group).** Brosch, Stockmeier, Wrobel, Großeheide (observe); Heßelmann, Wiesner, Femmer, Evdochenko, Bawareth, Wrobel (model).

### Expert

**Observe.** Micromodel wetting, FLIM electrowetting, and CO mapping at the TPB (Brosch line) convert GDE folklore into spatial data. Stockmeier’s 3D electroconvection velocimetry does the same for overlimiting ED. Wrobel’s weeping rates and Großeheide’s finding that **start-up duration** strongly affects CO FE ([thesis](https://publications.rwth-aachen.de/record/959695)) show that protocol is part of the observable state. MRI reconstruction of ion fields in opaque ED stacks extends diagnostics beyond optical cells (see *[spatio-temporal](/research/spatio-temporal-phenomena/)*).

**Model.** Heßelmann’s micro-to-meter CO₂RR programme—from size-modified near-electrode transport, through Ag GDE guidance ([2023](https://doi.org/10.1002/elsa.202100160)), pulsed boundary layers ([2024](https://doi.org/10.1002/anie.202406924)), membrane-aware process optimization ([2023](https://doi.org/10.1002/adsu.202300077)), to concurrent wetting states ([2025](https://doi.org/10.1016/j.electacta.2025.146699))—is the modelling spine of the EMR fishbone. Wiesner supplies morphological two-phase surrogates; BPM and lignin EMR models (Wrobel; Bawareth [2019](https://doi.org/10.1021/acssuschemeng.8b04670)) extend to junction kinetics and membrane MWCO. Femmer/Evdochenko provide the ionic continuum toolkit without premature electroneutrality.

**Closing the loop.** A model claim earns Expert status only when it names the observable it predicts (wetting metric, local pH, weeping, FE, voltage). Surrogates that skip that close are engineering conveniences, not scientific closure.

**Open gates.** Stack-compatible wetting sensors; digital twins that ingest PTFE coverage and electrolyte speciation; uncertainty budgets on FE; standardized start-up and weeping reporting.

---

## Bone H — Process integration & paired reactions {#bone-h-process-integration--paired-reactions}

### Entry

**Background.** The anode is half the energy bill. Pairing reductions with value-added oxidations, and inserting EMR steps into biomass or salt-recovery chains, often beats incremental cathode FE gains. Electrolyte compatibility across compartments is frequently binding.

**Challenges.** Rate and electrolyte matching; product separation; upstream impurity carry-over; membrane lifetime under dual organics.

**Prior work (group).** Vehrenberg, Bäßler, Harhues, Padligur, Stiefel, Di Marino, Keller.

### Expert

Vehrenberg’s value-added anodes (e.g. GOR, CER) for paired eCO₂R ([thesis](https://publications.rwth-aachen.de/record/995136)) quantify direct benefits (anodic products, lower cell voltage) versus OER. Bäßler’s methanol→formaldehyde pairing with CO₂RR in flow cells operationalizes selective anodic chemistry ([thesis](https://publications.rwth-aachen.de/record/1012205)). Harhues shows electrochemical steps can eradicate intermediate purification when integrated with chemocatalytic or microbial upstream stages for FDCA and 2-butanone ([thesis](https://publications.rwth-aachen.de/record/988599); acetoin→2-butanone [2022](https://doi.org/10.1021/acssuschemeng.2c01971)). Stiefel/Di Marino/Bawareth lignin EMRs already embody integration: extraction solvent, electrochemical depolymerization, and membrane separation as one process. Keller’s Fenton-in-biorefinery work couples electrochemical oxidation to cellulose/lignin trains.

**Open gates.** Measured pairing voltages under shared vs asymmetric electrolytes; membrane lifetimes under dual organic loads; chain-level energy metrics that do not hide anolyte make-up costs.

---

## Bone I — Scale-up, durability & systems {#bone-i-scale-up-durability--systems}

### Entry

**Background.** Area, continuous salt/product handling, impurity tolerance, and lifetime decide whether an EMR leaves the bench. FCDI/ED and VRFB supply general learnings on membrane-area cost, electrolyte loops, and stack ohmics.

**Challenges.** Maldistribution; carbonate scaling; ageing; continuous FCDI/ED salt management; H₂-infrastructure impurities for EHC; FCDI vs ED capital trade-offs.

**Prior work (group).** Wrobel, Rommerskirchen, Linnartz, Köller, Wienkamp, Zängler, Großeheide, Dlugołecki, Balster, Luo/Percin/Hosseiny.

### Expert

Wrobel’s BPM–CO₂ scale-up thesis is the reactive-EMR flagship: industrial feasibility claimed only with electrode engineering, membrane optimization, *and* simulation. Großeheide’s micro-to-macro CO₂RR stability work makes start-up and FE drift first-class scale-up variables. Köller’s FCDI scale-up to real desalination/salt-recycling duty, with the explicit finding that FCDI needs more membrane area than ED ([thesis](https://publications.rwth-aachen.de/record/1005953); pilot-scale FCDI [2023](https://doi.org/10.1016/j.desal.2023.117096)), is a general learning about membrane-area economics for any continuous ionic EMR. Wienkamp combines PEM-NF and FCDI for lithium from complex multi-salt-organic waters—systems thinking across separations. Zängler pushes EHC into impurity-laden distribution contexts. Balster’s monopolar/bipolar ED module development and Dlugołecki’s RED mass-transport work remain the classical module-scale references.

**Open gates.** Lifetime datasets under defined impurity and electrolyte protocols; stack models coupled to Bones F–G; published membrane-area and contact-resistance breakdowns whenever FCDI-like architectures are proposed for synthesis.

---

## Application lenses (same bones, different heads)

| Application | Emphasized bones | Flagship theses |
|---|---|---|
| CO₂ EMR / BPM electrolyzers | B, D, E, A, F, G, I | Vennekötter, Brosch, Wrobel, Heßelmann, Großeheide, Weber |
| NRR / ammonia / nitrate | C, B, E, F | Kugler, Wei, Mürtz |
| Biomass / lignin / FDCA | H, D, E, C, A | Stiefel, Padligur, Harhues, Di Marino, Bäßler |
| FCDI / ion recovery *(general learnings)* | D, E, A, F, I | Rommerskirchen, Linnartz, Köller, Wienkamp |
| H₂ compression | F, A, E, I, G | Zängler |
| Redox flow / DMFC *(general learnings)* | A, B, E, D | Luo, Percin, Hosseiny, Yildirim |

---

## Locked taxonomy

1. FCDI/ED kept for general learnings (D, E, F, I).  
2. VRFB/DMFC kept as application lenses.  
3. Merged multiphase+ionic → D; diagnostics+modeling → G.  
4. F is the central Expert/integrator bone.  
5. Electrolytes added as E; TEA and control/safety not separate bones.
