---
layout: page
title: Which way does a cell go?
description: Why different cell types migrate to opposite electrodes in an electric field
importance: 1
category: research
related_publications: true
---

Cells placed in a direct-current electric field migrate directionally, a process called electrotaxis. Puzzlingly, some cell types move towards the cathode and others towards the anode.

I built a finite element model that couples three processes: electromigration of charged receptors in the cell membrane, the Rho GTPase signalling they trigger, and active-gel mechanics of the cytoskeleton. The model shows that the direction of migration is set by two things: the zeta potential of the receptors, which decides where they accumulate on the membrane, and the competition between the Cdc42 and PI3K pathways downstream of them {% cite kulkarni2025competing %}.

**Code.** The model is available as an interactive MATLAB application, so other laboratories can run it with their own membrane and signalling parameters: [Electrotaxis_1D on MATLAB Central](https://www.mathworks.com/matlabcentral/fileexchange/166511-electrotaxis_1d).

{% comment %}
To add a figure, put the image in assets/img/projects/ and replace this comment block with:
  {% include figure.liquid path="assets/img/projects/electrotaxis.png" class="img-fluid rounded z-depth-1" %}
{% endcomment %}
