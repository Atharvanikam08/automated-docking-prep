# Automated Phytochemical ADMET & Binding-Pocket Profiler
A lightweight Python pre-processing pipeline for structure-based virtual screening. Given a natural compound name and a target PDB ID, this tool automates pharmacokinetic filtering and active-site coordinate extraction prior to molecular docking.
## Key Features
* **Automated SMILES Retrieval:** Queries the PubChem REST API dynamically.
* **ADMET & Drug-Likeness:** Evaluates Molecular Weight, LogP, H-bond donors/acceptors, and Lipinski’s Rule of Five via **RDKit**.
* **Active-Site Coordinate Extraction:** Parses 3D crystal structures via **Biopython** to compute the centroid $(x, y, z)$ of co-crystallized inhibitors for **AutoDock Vina** grid-box configuration.
## Sample Output (Eugenol vs. COX-2 `1CX2`)
* **SMILES:** `COC1=C(C=CC(=C1)CC=C)O`
* **MW:** 164.20 Da | **LogP:** 2.13 | **HBD:** 1 | **HBA:** 2 | **Lipinski Status:** PASS (0 violations)
* **Vina Grid Center:** `X: 42.465, Y: 33.575, Z: 43.164`
![Eugenol 2D Structure](eugenol_2d.png)
