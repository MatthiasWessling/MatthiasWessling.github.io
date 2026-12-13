+++
title = 'Whispering with modules: coupling across membrane scales'
date = '2026-12-05'
draft = false
summary = '20th Aachen Membrane Kolloquium (3 Dec 2026): a research journey from stochastic pore fouling to communicating pores, fibres and modules, tracing how experiments and models reveal flow redistribution across scales.'
abstract = 'Membrane fouling is often summarized as a rise in resistance. This research overview follows a broader question: how do local deposits alter flow in neighbouring pores, fibres and modules, and how can those interactions be observed and modelled? Work by students and collaborators connects stochastic pore models, microfluidic experiments, module design and imaging, and reduced-order hollow-fibre simulations.'
authors = ['Matthias Wessling']
publication = 'Research overview'
presentation = '20th Aachen Membrane Kolloquium, 3 December 2026'
publication_year = '2026'
paper_url = ''
featured = true
image = '/images/blog/ink-whispering-with-modules.png'
image_alt = 'Monochrome ink illustration linking fouled membrane pores, a hollow-fibre bundle and connected membrane modules, showing flow redistribution across scales'
tags = ['membrane fouling', 'membrane modules', 'microfluidics', 'flow distribution', 'hollow fibres', 'multiscale modelling']
+++

A membrane module is often treated as a housing for membranes, with a feed, a retentate and a permeate. Yet the module contains many flow paths that affect one another. When a particle blocks a pore, neighbouring pores experience a changed flow field. When a fibre becomes constricted, flow is redistributed through the bundle and its headers. Fouling in one module can alter the conditions in units connected to it.

The title **“Whispering with modules”** describes how we approach these coupled systems: ask questions at the scale where their effects can be observed, then connect the answers across scales. The work presented here is collective, carried by the papers, experiments and models of many students and collaborators.

## From stochastic pores to observed events

My early work treated fouling as a spatial process. In [“Two-dimensional stochastic modeling of membrane fouling”](https://doi.org/10.1016/S1383-5866(01)00138-1) (2001), particles were allowed to deposit on an explicit membrane geometry. The model linked the growing deposit morphology to pore narrowing, flux decline and retention. It also exposed a limit of bulk measurements: similar filtration curves can emerge from different deposit structures.

Microfluidic filtration made it possible to observe particle-scale events directly. In [“Microfluidic Colloid Filtration”](https://doi.org/10.1038/srep22376) (2016), transparent model systems allowed us to examine how particles enter, attach to and move through porous structures. Work on microgels then added particle softness and deformation. [“Direct Observation of Deformation in Microgel Filtration”](https://doi.org/10.1038/s41598-019-55516-w) (2019) followed individual soft particles and their collective arrangement under permeation.

Computational fluid dynamics coupled to the discrete element method (CFD–DEM) extended the observations to particle–fluid and particle–particle interactions that are difficult to resolve experimentally. [“What are the microscopic events of colloidal membrane fouling?”](https://doi.org/10.1016/j.memsci.2018.02.023) (2018) examined adsorption, gliding and resuspension in pore-like geometries. Related work on [microscopic events during membrane backwashing](https://doi.org/10.1016/j.memsci.2020.117886) (2020) showed why cleaning cannot simply be treated as fouling in reverse: flow acts on clusters, bridges and partly attached deposits, whose structure affects detachment.

Further studies asked how surface chemistry, pore roughness and particle shape influence filtration and cleaning. They include [work on hydrophilicity and electrostatic interactions](https://doi.org/10.1016/j.memsci.2023.121640) (2023), [communicating pores under crossflow](https://doi.org/10.1016/j.memsci.2023.121977) (2023), [temporal resistance fluctuations during initial filtration](https://doi.org/10.1016/j.memsci.2024.122988) (2024), and [the influence of internal surface roughness in deep-bed filtration](https://doi.org/10.1016/j.memsci.2024.123371) (2025). The specific mechanisms differ, but each study treats the deposit as a changing structure that interacts with its local flow.

## Making systems we can measure

To study these processes, we also had to build new experimental objects. Microfluidic chips provided accessible pore geometries. Soft colloids and microgels allowed us to vary particle mechanics. Lithographic methods made it possible to fabricate microtubes and particles with controlled shapes, while 3D printing opened a route to new feed-channel and module geometries.

This “make, measure, model” approach also shaped module design. Computational fluid dynamics helped us develop feed-channel structures intended to promote mixing at the membrane. We fabricated prototypes and used flow MRI to observe velocities inside a mini-module. The measurements connected the designed geometry with flow patterns and permeate behaviour.

Examples include [two-photon vertical-flow lithography for microtube synthesis](https://doi.org/10.1002/smll.201901356) (2019), [a mini-module with built-in spacers for ultrafiltration](https://doi.org/10.1016/j.memsci.2021.119602) (2021), and [the fabrication and permeation of microscopic any-shape particles](https://doi.org/10.1002/smll.202107508) (2022). These systems provide controlled ways to test how geometry affects transport and how observed flow structures relate to model predictions.

## From communicating pores to interacting fibres

A module brings many membrane pathways together. This makes fouling a network problem: local resistance changes redistribute flow, and that redistribution changes the conditions for further deposition. In hollow-fibre modules, a plugged or narrowed fibre can redirect flow through shared headers and into other fibres.

Our reduced-order fibre models represent fouling locally. Cake growth increases wall resistance and reduces lumen radius; stochastic partial-constriction events introduce differences between fibres. The model applies the operating constraint explicitly. At fixed total throughput, added resistance raises the required pressure and changes the flow split across the bundle. Module pressure and fibre-level flow distributions therefore provide complementary diagnostics.

The same reasoning extends to module banks. Parallel units share pressure or flow; sequential units inherit the retentate or permeate conditions established upstream. The model hierarchy maps methods to the scale at which they are useful: pore-level physics informs stochastic reduced models, fibre statistics inform bundle hydraulics, and module arrangements inform process-level performance. Each bridge needs validation against evidence at its own scale.

## Listening across scales

“Whispering” is a metaphor for making otherwise hidden interactions legible. Microscopy reveals particle motion at a pore; flow imaging shows how a module geometry redirects fluid; pressure and flow measurements reveal changes across a bundle. Models connect these observations while preserving the distinctions between local events and system-level response.

The question is not only how quickly resistance grows. It is also where that resistance develops, which neighbouring flow paths respond, and how their response changes operation at the next scale. The papers gathered in this journey show how those questions have developed—from parallel pores that communicate, to fibres that share a header, to modules whose arrangement shapes the behaviour of a process.
