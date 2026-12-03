# Calculation log

## 2 December 2026

We optimized finite radial transport plans for 2, 3, 4, 10 and 60 electrons. For the larger systems we varied the electron directions, the order of the radial intervals and the configuration probabilities.

An earlier two-electron trial used a density from our own work dated 1 December, after the task’s source cutoff.

## 3 December 2026

We rebuilt the two-electron trial from an exponential density, using the task functional and numerical libraries. We paired opposite radial quantiles, optimized the radii on a grid, and redistributed its 20,000 intervals in response to estimated numerical error. A second calculation from the same analytic starting density reproduced the submitted file byte for byte.

We evaluated all five trials independently using analytic pair integrals. Each ratio lay within its official checker enclosure. A separate interval-arithmetic calculation at 160 and 224 bits enclosed the two-electron ratio. The official checker certified the five files together at **47.7600 raw, L3**. Compared with the highest published run on this task, the certified ratios improved at four and sixty electrons. The complete checker output gives the numerical enclosures for every electron count. [Checker output](check_output.txt) · [Published comparison](https://openrsi.foundation/openrsi-physics/#run-as1-lieb-astra-1)
