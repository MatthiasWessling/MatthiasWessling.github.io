+++
title = 'What a conductivity measurement misses in PEDOT:PSS'
date = '2026-12-13'
draft = false
summary = 'Minerva Symposium (Forschungszentrum Jülich, 14 Dec 2026): why did less conductive particles remove more salt? Four studies on how PEDOT:PSS architecture shapes electrode performance and cell growth.'
abstract = 'We can spin an aqueous dispersion of PEDOT:PSS into a hollow cathode, form it into porous particles or draw it into aligned microfibres. Each route gives us a different way to control the properties that matter in use. In four studies, we followed how electrical contacts, pore size and fibre geometry influence desalination, peroxide production and the way cells grow.'
authors = ['Matthias Wessling']
publication = 'Research overview'
presentation = 'Minerva Symposium, Forschungszentrum Jülich, 14 December 2026'
publication_year = '2026'
paper_url = ''
featured = true
image = '/images/blog/ink-pedot-particle-contacts.png'
image_alt = 'Conceptual ink drawing of three porous particles touching in a flowing liquid, with a cutaway showing the pores inside one particle.'
tags = ['PEDOT:PSS', 'conductive polymers', 'flow electrodes', 'hollow fibres', 'microfluidics', 'cell culture']
+++

Suppose I gave you two batches of conducting particles and asked you to choose one for a desalination experiment. You could dry a particle from each batch, place it between two contacts and measure its electrical conductivity. In one of our experiments, that test would have led you to choose the batch that removed less salt.

The reason becomes clearer when you picture the electrode in operation. We pump the particles through a narrow channel. Each particle touches its neighbours for a while, loses contact and meets others. Charge can pass through a chain of particles only while they are in electrical contact. The single-particle measurement misses those contacts.

## When the electrode flows

In [our work on flow-electrode capacitive deionisation](https://doi.org/10.1002/adfm.202303606), Sebastian Bernhard Rauer, Siqi Wang and colleagues incorporated carbon nanotubes into porous particles of PEDOT:PSS, a conducting polymer complex that we process from water.

The dry particles conducted best at a nanotube content of 5–10% by weight. At 40%, their conductivity had fallen by about half. Yet in the flowing electrode, the particles with 40% nanotubes removed salt faster than those with 10%. Across the series, from particles without nanotubes to those containing 40%, the salt removal rate rose from 1.5 to 3.7 mg cm⁻² h⁻¹. We kept the solids content of the suspension at 1.5% by weight.

One explanation is that the nanotubes improve electrical contact between particles. They also change the pore structure and how readily the suspension flows. To distinguish these effects, we need to follow the particles as an assembly under flow.

## A flat sheet or a hollow fibre?

We can ask a related question while keeping the composition fixed. In [a study of hydrogen peroxide production](https://doi.org/10.1002/celc.202100237), Qing Cui, Daniel Josef Bell and colleagues compared a flat sheet and a hollow fibre made from the same PEDOT:PSS composite containing 40% carbon nanotubes.

At the same electrode potential, the sheet produced 4 micrograms of hydrogen peroxide per minute per square centimetre. The hollow fibre produced 11. At the same time, the fraction of the current that went into making peroxide fell from 71% to about 54%. If the available electrode area is limited, the fibre has an advantage. If we want to use the current as efficiently as possible, the sheet wins this comparison.

## Where do the cells grow?

For cell culture we can leave out the nanotubes and change the pores themselves. In [our study of porous microcarriers](https://doi.org/10.1002/admt.202100836), Sebastian Bernhard Rauer, Daniel Josef Bell, Puja Jain and colleagues dispersed tiny droplets of 1-octanol in aqueous PEDOT:PSS. As the polymer solidified around them, the droplets defined the spaces that would remain after washing.

By day nine, mouse fibroblasts had covered both types of carrier we tested. Looking at the surface alone, we might have concluded that the cells behaved much the same way. Optical sections told a different story. Cells penetrated farther into particles with larger pores. On the more crystalline particles with smaller pores, individual cells had spread over about 3.4 times as much area on day two. Acid treatment changed stiffness and crystallinity along with pore size, so the experiment leaves open how much each property contributed.

In [work on microfibres for nerve guidance conduits](https://doi.org/10.1002/admt.202401996), Matthias Geiger, Judith Frank and colleagues gave the cells a direction to follow. By adjusting two flow rates in a microfluidic spinner, they produced conducting fibres between 1.2 and 3 micrometres in diameter. Fibroblasts aligned along individual fibres and bundles. Whether this architecture can guide regenerating nerve fibres is a separate biological question.

## Choosing the measurement

**Architecture controls properties.** The practical consequence for me is that the way we make a material should influence the way we test it. If we design a network of temporary contacts, we need to measure it while it moves. If we make a porous carrier for cells, we need to look inside it.

I would still measure the conductivity of those two batches of particles. Before choosing between them, I would ask what happens to the electrical resistance when we start the pump.

For the wider context, see [our overview of PEDOT:PSS in electrodes, biointerfaces and neuromorphic devices](/research/pedot/).
