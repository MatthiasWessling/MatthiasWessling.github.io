+++
title = 'Whispering with modules: a journey through membrane research'
date = '2026-12-05'
draft = true
summary = 'How a research journey from communicating membrane pores to interacting fibres and modules has been shaped by the work of many students and collaborators.'
featured = false
tags = ['membrane fouling', 'membrane modules', 'microfluidics', 'hollow fibres']
categories = []
+++

A membrane module is often treated as a housing for membranes, with a feed, a retentate and a permeate. Yet a module is also a place where many local processes communicate. A particle captured at one pore changes the flow around its neighbours. A blocked fibre shifts flow to other fibres. Fouling in one module can alter the operating conditions of the units connected to it.

In **“Whispering with modules”**, I trace how our group has tried to hear these interactions. The talk moves through work by many students and colleagues: from stochastic models and microfluidic experiments to module design, flow imaging and hollow-fibre modelling. A recurring method runs through this work: make a structure, measure what happens inside it, and build models that help us interpret what we observe.

## The first whispers come from pores

My work on membrane fouling began with a stochastic model of particles arriving at and obstructing a membrane surface. The model represented fouling as a spatial process, and it left an important question open: what happens when neighbouring pores do not act independently?

Microfluidic filtration made that question experimentally accessible. Transparent model systems let us observe particle motion, cake formation and cleaning directly. We designed soft colloids and microgels to examine how deformation changes filtration. These studies showed how the deposit itself can move and reorganize: particles can pass through a cake, soft cakes can compact in avalanche-like events, and the initial stages of filtration can contain temporal fluctuations in resistance.

The work then examined how pore roughness, surface hydrophilicity and electrostatic interactions influence particle capture and backwashing. Crossflow experiments and simulations extended the view from one pore to many pores, where deposits communicate through a shared flow field.

Among the papers in this part of the journey are [“Microfluidic Colloid Filtration”](https://doi.org/10.1038/srep22376) (2016), [“What are the microscopic events of colloidal membrane fouling?”](https://doi.org/10.1016/j.memsci.2018.03.044) (2018), [“Direct Observation of Deformation in Microgel Filtration”](https://doi.org/10.1038/s41598-019-55366-8) (2019), [“On the Balance of Hydrophilicity and Electrostatic Interactions during Particle Filtration and Backwash at Microfiltration Pores”](https://doi.org/10.1016/j.memsci.2023.121640) (2023), and [“Temporal Resistance Fluctuations during the Initial Filtration Period of Colloidal Matter Filtration”](https://doi.org/10.1016/j.memsci.2024.122988) (2024). The earlier stochastic perspective began with my [two-dimensional model of membrane fouling](https://doi.org/10.1016/S1383-5866(00)00128-4) (2001).

## Make, measure, model

Seeing local events required us to make new experimental systems. Microfluidic chips allowed us to watch filtration through individual pores. Soft colloids and engineered particles let us vary particle mechanics and shape. Lithographic methods made it possible to create particles and flow structures with controlled geometries.

The same approach led from small-scale observation to module design. We used computational fluid dynamics to develop feed-channel structures, made prototypes by 3D printing, and used flow MRI to examine mixing inside a membrane module. The aim was to relate geometry to the distribution of shear, concentration and permeate flux, and then test those predictions experimentally.

This work appears in studies such as [“Two-Photon Vertical-Flow Lithography for Microtube Synthesis”](https://doi.org/10.1002/smll.201900306) (2019), [“A Mini-Module with Built-in Spacers for High-Throughput Ultrafiltration”](https://doi.org/10.1016/j.memsci.2021.119602) (2021), and [“Fabrication, Flow Assembly, and Permeation of Microscopic Any-Shape Particles”](https://doi.org/10.1002/smll.202107508) (2022). Each system gave us another way to ask a focused question and to compare its answer with a model.

## From communicating pores to interacting fibres

A membrane module contains many parallel flow paths. This makes local fouling a network problem: resistance changes redistribute flow, and redistributed flow changes the conditions under which fouling continues. In hollow-fibre modules, a plugged or constricted fibre can redirect flow through the headers and into neighbouring fibres.

Our recent modelling work makes these couplings explicit. Cake growth increases wall resistance and reduces the lumen radius; stochastic partial-constriction events introduce fibre-to-fibre variation. Under fixed total throughput, rising resistance increases the required pressure and changes how flow is shared across the bundle. Module pressure and individual fibre flows therefore describe different parts of the response.

The broader goal is a scale-consistent hierarchy: pore-level events inform reduced stochastic models; fibre-level behaviour informs bundle and module predictions; and module arrangements inform plant operation. Parallel units share pressure or flow, while units in sequence inherit the retentate or permeate conditions established upstream. Each scale needs evidence and validation suited to its own physics.

## Listening across scales

“Whispering” is a metaphor for this way of working. We ask a membrane system questions at the scale where its answer can be observed: through microscopy at a pore, flow imaging in a module, or pressure and flow measurements across a bundle. Models connect these answers while keeping scale-specific detail and process-level behaviour in view.

The journey is collective. It is carried by the students and collaborators whose papers, experiments and models appear throughout the talk. Their work has helped turn membrane modules from black boxes into systems whose internal communication can be measured, interpreted and, eventually, designed.
