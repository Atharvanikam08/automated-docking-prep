# Automated Phytochemical ADMET & Binding-Pocket Profiler

A lightweight Python pre-processing and 3D structural visualization pipeline for structure-based virtual screening. Given a natural compound name and a target PDB ID, this tool automates pharmacokinetic filtering, 3D conformer energy minimization, and active-site coordinate extraction prior to molecular docking.

## Key Features
- **Automated SMILES Retrieval:** Queries the PubChem REST API dynamically.
- **ADMET & Drug-Likeness:** Evaluates Molecular Weight, LogP, H-bond donors/acceptors, and Lipinski’s Rule of Five via **RDKit**.
- **3D Ligand Conformer Generation:** Generates and optimizes 3D molecular geometries using the ETKDGv3 algorithm and **MMFF94** force-field energy minimization.
- **Active-Site Coordinate Extraction:** Parses 3D crystal structures via **Biopython** to compute the centroid $(x, y, z)$ of co-crystallized inhibitors for **AutoDock Vina** grid-box configuration.
- **2D & 3D Molecular Visualization:** Renders static 2D/3D plots via **RDKit** and **Matplotlib**, plus interactive 3D protein-ligand binding pocket and docking grid-box views via **py3Dmol** (in Google Colab).

## Quickstart
~~~bash
pip install rdkit biopython requests matplotlib py3Dmol
~~~
Run `docking_prep.ipynb` directly via the **Open in Colab** badge inside the notebook for full interactive 3D rotation.

## Sample Output (Eugenol vs. COX-2 `1CX2`)
- **SMILES:** `COC1=C(C=CC(=C1)CC=C)O`
- **MW:** 164.20 Da | **LogP:** 2.13 | **HBD:** 1 | **HBA:** 2 | **Lipinski Status:** PASS (0 violations)
- **Vina Grid Center:** `X: 42.465, Y: 33.575, Z: 43.164`

## Structural Visualizations

### 2D Chemical Structure (Eugenol)
![Eugenol 2D Structure](eugenol_2d.png)

### 3D MMFF94 Energy-Minimized Conformer (Eugenol)
![Eugenol 3D Conformer](eugenol_3d.png)

### 3D Binding Pocket & AutoDock Vina Grid Box (COX-2 `1CX2`)
![COX-2 3D Binding Pocket](cox2_binding_pocket_3d.png)
