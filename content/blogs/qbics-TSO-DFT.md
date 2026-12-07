---
title: "Inverted Singlet-Triplet Energy Gap"
date: 2026-12-06T22:44:33+05:30
draft: false
author: "Zhongwei Lu"
tags:
  - QM software
  - Target State Optimized DFT
  - excited state
  - example
image: /images/qbics-tso-dft/Inverted-Singlet-Triplet-Emitter.png
description: "Exicted state with TSO-DFT implemented in Qbics"
toc: true
mathjax: true
---

## Exploring excited configurations with Target State Optimization (TSO) 

Target State Optimization is a self-consistent field method for exploring electronic excited configurations and localized diabatic states, applicable to both Hartree-Fock theory and Khon-Sham DFT. 

[TSO-DFT](https://doi.org/10.1021/acs.jctc.2c01317) 
- Partitions molecular orbitals into different subspaces according to the excitation or localization pattern for a target state
- Target state is variationally optimized as a ground state procedure
- Without the possibility of collapsing back to the ground state or other lower-energy configurations.

### Inverted Singlet–Triplet Emitters

The presented molecule is a potential candidate of [**Inverted Singlet–Triplet Emitters**](https://doi.org/10.1021/acs.jpclett.6c01031) in electrofluoresence.

Hund’s rule argues that for the same electron configuration, the term with the highest spin multiplicity is more stable, *e.g.* the triplet state is more stable than the singlet state. 

Inverted Singlet–Triplet Emitters have an inverted Single-Triplet energy gap, which is important for for triplet harvesting *via* reverse intersystem crossing (RISC).

\\(\Delta E = E_{S} - E_{T}\\) should be negative for this molecule.

### Ground state (S\\(_{0}\\)) for the optimized structure 

This molecule has 94 electrons and 226 orbitals.

```
HOMO-LUMO (47-48) gap: 3.402 eV
    #   Occupancies     Energies/Hartree
   ...        ...            ...
   46         2.000          -0.25883933
   47         2.000          -0.24053086
   48         0.000          -0.11551402
   49         0.000          -0.08866036
   ...        ...            ...
```

The singlet ground state energy is -603.16445325 Hartree


### Triplet ground state (T\\(_{1}\\))

The calculation of triplet state can lead often lead to high-energy solutions. Therefore, it is recommended that the triplet state calculation should use the ground state wave function as initial guess. 

> default triplet:                   -603.08185033 Hartree
>
> ground state guess triplet:        -603.08185179 Hartree

The input file
```bash
mol
   ...
end

scf
    charge  0
    spin2p1 3
end

scfguess
    type mwfn
    file ist-mol-gs.mwfn
end

basis
    def2-svp
end

task
    energy b3lyp
end
```

Orbital occupation
```
Alpha HOMO-LUMO (48-49) gap: 1.599 eV
Beta HOMO-LUMO (46-47) gap:  1.597 eV
              Alpha                Alpha          Beta                 Beta
    #   Occupancies     Energies/Hartree   Occupancies     Energies/Hartree
   ...
   47         1.000          -0.26207099         0.000          -0.19884490
   48         1.000          -0.15839716         0.000          -0.09885165
   49         0.000          -0.09964716         0.000          -0.07540599
   50         0.000          -0.08810411         0.000          -0.05927421
   ...
```

### Singlet excited state (S\\(_{1}\\))

In the singlet excited state, the 2 singly occupied orbitals are still 47 and 48, but they coupled to a singlet state. The input file is
```

mol
...
end

scf
    charge  0
    spin2p1 1
    type U
    no_scf tso
end

scfguess
    type mwfn
    file ist-mol-gs.mwfn
    orb 94 1 1-46 48-226 : 1-225
    orb  0 1          47 : 226
end

basis
    def2-svp
end

task
    energy b3lyp
end

```

The electron configuration
```
Alpha HOMO-LUMO (47-48) gap: 2.247 eV
Beta HOMO-LUMO (47-48) gap:  4.519 eV
              Alpha                Alpha          Beta                 Beta
    #   Occupancies     Energies/Hartree   Occupancies     Energies/Hartree
   ...
   47         1.000          -0.16226379         1.000          -0.26056310
   48         0.000          -0.07967072         0.000          -0.09447778
   49         0.000          -0.07706471         0.000          -0.09097381
   50         0.000           0.01926755         0.000          -0.06717632
   ...
```

Orbitals are partitioned into 2 subspaces as shown below.

![alt text](/images/qbics-tso-dft/tso-graph.png)

One is the orbitals removing alpha 47 and beta 170 (the highest one, to ensure the number of alpha and beta orbitals are the same), and this subspace has 68 electrons with the expected spin multiplicity 1. The other subspace is alpha 47 and beta 226, which has 0 electrons. Using this partition, the Aufbau occupation leads to a 47 &rarr; 48 singlet excited state.

> ground state guess triplet:        -603.08185179 Hartree
> 
> singlet excited state:             -603.08607759 Hartree


$$\Delta E = E_{S} - E_{T} = -0.0042258 Hartree = -0.115 eV$$

This result matches the literature result (red number).

![alt text](/images/qbics-tso-dft/energy-stGAP-osciStrength.png)

