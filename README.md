# Raspberry Pi CM4 carrier reconstruction

**Design delivered** &nbsp; · &nbsp; [Full case study](https://seif-aldeen.github.io/project.html?id=cm4-carrier)

## Which parts of a replacement carrier cannot move?

I used the connector positions, camera opening and eight mounting holes as references. The original hardware establishes the starting point. The KiCad render shows the reconstruction delivered for review.

[Original reference hardware, component side. The module is removed, exposing both board connectors.](https://seif-aldeen.github.io/assets/projects/cm4-carrier/original-front.webp) | [CM4 carrier · KiCad routing around the module connectors, mounting holes and enclosure cutout.](https://seif-aldeen.github.io/assets/projects/cm4-carrier/carrier-layout.webp) | [KiCad 3D view of the reconstructed four-layer CM4 carrier and terminal blocks.](https://seif-aldeen.github.io/assets/projects/cm4-carrier/carrier-top.webp)
:---: | :---: | :---:
[![Original reference hardware, component side. The module is removed, exposing both board connectors.](https://seif-aldeen.github.io/assets/projects/cm4-carrier/original-front.webp)](https://seif-aldeen.github.io/assets/projects/cm4-carrier/original-front.webp) | [![CM4 carrier · KiCad routing around the module connectors, mounting holes and enclosure cutout.](https://seif-aldeen.github.io/assets/projects/cm4-carrier/carrier-layout.webp)](https://seif-aldeen.github.io/assets/projects/cm4-carrier/carrier-layout.webp) | [![KiCad 3D view of the reconstructed four-layer CM4 carrier and terminal blocks.](https://seif-aldeen.github.io/assets/projects/cm4-carrier/carrier-top.webp)](https://seif-aldeen.github.io/assets/projects/cm4-carrier/carrier-top.webp)

Select **Compare the boards** in the case study to move between the reference photo, routing and 3D view.

## My contribution

I traced connections from reference material, checked uncertain pin assignments and reconciled the layout with the revised mechanical drawing.

## Engineering decisions

I treated the camera opening and mounting holes as fixed constraints. After the drawing changed, I moved the affected connectors and rerouted around the new mounting holes. I left physical clearance and cable orientation on the prototype checklist.

> Reference hardware → connection checks → circuit reconstruction  
> Revised mechanical drawing → four-layer layout → AISLER review

## Validation

KiCad reported zero ERC violations, zero DRC errors or warnings, and no unrouted connections. The design handoff is complete. The photographs show the original hardware. Physical fit and power-up of the new design remain unverified.

**Tools** &nbsp; KiCad, CM4, CSI-2, Ethernet, USB-C

[Portfolio](https://seif-aldeen.github.io/) · [More engineering projects](https://github.com/seif-aldeen)
