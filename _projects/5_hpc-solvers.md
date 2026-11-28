---
layout: page
title: Parallel scientific solvers
description: PhysiCell / BioFVM, the TEJAS FDTD code, and in-house FE solvers
importance: 1
category: software
---

**Parallel cyclic reduction for PhysiCell / BioFVM** (Barcelona Supercomputing Center, 2020–2021). For my master's thesis I implemented a parallel cyclic-reduction solver for the tridiagonal systems in the BioFVM diffusion module of [PhysiCell](https://github.com/MathCancer/PhysiCell), in C++ with OpenMP and MPI. I benchmarked it on the MareNostrum cluster and contributed it to the open-source project.

**LUXUM / TEJAS** (IIT Kanpur, 2018–2019). I co-developed LUXUM, since released as TEJAS, an open-source parallel FDTD electromagnetic solver for microwave and optical applications. We validated it against commercial FDTD codes and I presented the annual project review at ISRO SAC STC.

**In-house finite element solvers** (UPC, 2021–present). These are MATLAB codes for coupled mechano-electro-chemical models of cell migration, with Python post-processing, plus an algebraic multigrid solver (Ruge–Stüben, Python) for elliptic PDE discretizations.

**Continuum CFD of nozzle flows** (IIT Bombay, 2017). I ran OpenFOAM simulations of nozzle flows for a hybrid CFD–DSMC framework that models the transition from continuum to rarefied flow.
