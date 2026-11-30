# Molecular Docking Validation & Cross-Docking to the Human β₁-Adrenergic Receptor (PDB: 7BVQ).

## 💻 Redocking of the co-crystallized inverse agonist **carazolol** (`CAU`)

```text
0%   10   20   30   40   50   60   70   80   90   100%
|----|----|----|----|----|----|----|----|----|----|
***************************************************

mode |   affinity | dist from best mode
     | (kcal/mol) | rmsd l.b.| rmsd u.b.
-----+------------+----------+----------
1       -9.9       0.000      0.000 

RMSD = 0.623
```
<p align="center">
<img src="ligand.webp" height="100" width="100" alt="360° Spinning Overlay of Crystal vs Redocked Carazolol" title="360° Spinning Overlay of Crystal vs Redocked Carazolol" >&nbsp;
<img src="screenshot1.png" height="100" width="100" alt="original" title="original"/>&nbsp;
<img src="screenshot2.png" height="100" width="100" alt="redocked" title="redocked"/>
<img src="carazolol-dualchemx.png" height="100" width="100" alt="Carazolol in DualChemX" title="Carazolol in DualChemX"/>
</p>

## 💻 Cross-docking of other β-blockers

| Num| Ligand | Affinity (kcal/mol) | $\Delta\Delta G$ (kcal/mol) | 
| :--- | :---: | :---: |:---: |
|1| **Carvedilol** | -10.7 | -0.2 |
|2| **Carazolol** | -10.5 | 0.0 |
|3| **Cyanopindolol** | -9.3 | +1.2 |

<p align="center">
<img src="screenshot3.png" height="100" width="100" alt="β-blockers" title="β-blockers"/>
</p>

