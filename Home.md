# Summa-Actors
1. [What Is Summa-Actors?](#what-is-summa-actors)
2. [What Is The Actor Model?](#what-is-the-actor-model)
3. [Getting Started](#getting-started)
4. [What Changed In SUMMA?](#what-changed-in-summa)
5. [Publications](#publications)
6. [Conference Participation History](#conference-participation-history)
7. [Frequently Asked Questions](#frequently-asked-questions)

## What Is Summa-Actors?
Summa-Actors is an extension to the SUMMA hydrological model that adds increased parallelization and fault-tolerance. Below is a table of contents for helping you navigate using the SUMMA-Actors.

### Versions
There are two version of the SUMMA code. Version 3.X.X is the legacy version of the code that does not include the addition of the Sundials solver. Version 4.X.X is the most up to date version that includes all the Sundials additions. The version you need dictates where to get the SUMMA code to include in your build directory.

## What Is The Actor Model?

[[https://github.com/uofs-simlab/Summa-Actors/blob/caf_v1_changes/utils/docs/actor-model.pdf]]

## Getting Started
### Installation Instructions
Instructions for installing on macOS and Linux are available [here](https://github.com/uofs-simlab/Summa-Actors/wiki/Installation-Instructions).

## What Changed In SUMMA?
Most of the changes that enabled Summa-Actors exist outside the original SUMMA application. However, there are a few files that required changes that are yet to be implemented in the official SUMMA Repository.

1. summa_setup.f90
  - The changes made here are the initialization of the gru_struc. This was required to build the gru_struc in parallel. 

## Publications
- [Improving resource utilization and fault tolerance in large simulations via actors](https://link.springer.com/article/10.1007/s10586-024-04318-5)
- [High-Throughput Scientific Computation with Heterogeneous Clusters: A Kitchen-Sink Approach using the Actor Model](https://epubs.siam.org/doi/abs/10.1137/1.9781611977967.7)

## Conference Participation History
### CIROH Developers Conference 2024
If you are here because of Ciroh DevCon 2024 please visit the following page for specific details of getting Summa-Actors running on the Ciroh Cloud infrastructure:
[CIROH Developers Conference Guide](https://github.com/uofs-simlab/Summa-Actors/wiki/CIROH-Developers-Conference-2024)


## Frequently Asked Questions
1. How do I submit jobs to a supercomputer
 - See: For information on using supercomputers see: https://github.com/uofs-simlab/Summa-Actors/wiki/Supercomputer-Use


