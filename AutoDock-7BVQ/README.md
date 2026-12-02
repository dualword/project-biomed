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
<img src="screenshot2.png" height="100" width="100" alt="redocked" title="redocked"/>&nbsp;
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

## 💻 Negative control ligands

| Num| Ligand | Affinity (kcal/mol) |
| :--- | :---: | :---: |
|1| **Atropine** | -7.2 |
|2| **Ici-118,551** | -8.6 |

<p align="center">
<img src="docked-atropine.png" height="100" width="100" alt="Docked Atropine" title="Docked Atropine"/>&nbsp;
<img src="docked-ici-118,551.png" height="100" width="100" alt="Docked Ici-118,551" title="Docked Ici-118,551"/>
</p>

## 💻 Cross-docking of the selective β₁-blocker **landiolol**

```text
Affinity: -8.14315 (kcal/mol)
```

<p align="center">
<img src="docked-landiolol1.png" height="100" width="100" alt="Docked Landiolol" title="Docked Landiolol"/>&nbsp;
<img src="docked-landiolol2.png" height="100" width="100" alt="Docked Landiolol" title="Docked Landiolol"/>&nbsp;
<img src="docked-landiolol3.png" height="100" width="100" alt="Overlay of Crystal Carazolol vs Docked Landiolol" title="Overlay of Crystal Carazolol vs Docked Landiolol"/>&nbsp;
<img src="landiolol-dualchemx.png" height="100" width="100" alt="Landiolol in DualChemX" title="Landiolol in DualChemX"/>
</p>
