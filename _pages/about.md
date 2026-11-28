---
layout: about
title: about
permalink: /
subtitle: PhD candidate in Applied Mathematics · <a href='https://www.upc.edu/en'>Universitat Politècnica de Catalunya</a>, Barcelona

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false
  more_info: >
    <p>LaCàN group, UPC</p>
    <p>Barcelona, Spain</p>

selected_papers: true # lists papers marked selected={true} in _bibliography/papers.bib
social: true # social icons from _data/socials.yml

announcements:
  enabled: true # news items from the _news folder
  scrollable: true
  limit: 5

latest_posts:
  enabled: false # set to true once the blog has posts
  scrollable: true
  limit: 3
---

I'm a PhD candidate in Applied Mathematics at UPC in Barcelona, working with [Pablo Sáez](https://apren.upc.edu/es/professorat/1206731) in the LaCàN group. I build finite element models of how single cells decide which way to move when mechanical, chemical and electrical cues compete.

Most of my thesis is about **electrotaxis**, the directed migration of cells in an applied electric field. Different cell types migrate towards opposite electrodes; my models trace this to the zeta potential of membrane receptors and to competition between the Cdc42 and PI3K signalling pathways. I have also studied what happens when electrical and mechanical cues point in different directions, and I'm currently working on a Kirchhoff–Nernst–Planck solver that resolves ion transport inside the cell, across the membrane and in the surrounding medium, coupled to calcium dynamics.

My work sits between numerical methods and experiments: I develop the formulations and solvers (MATLAB, C++, Python; OpenMP and MPI) and calibrate them against measurements from collaborating laboratories. Before the PhD I worked on parallel solvers, a cyclic-reduction diffusion solver for PhysiCell at the Barcelona Supercomputing Center and an FDTD electromagnetics code at IIT Kanpur.

I'm interested in postdoctoral positions that extend these methods towards predictive, tissue-scale models of mechanobiology and biomedical applications.
