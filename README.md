# PhenoGuard / Aseel Date-Seed Dressing Platform

**Computational design of a low-cost, dry first-aid dressing for remote areas of Sindh, Pakistan, built from local agricultural waste (Aseel date seeds).**

> **Status:** Computational stage (docking + prioritisation). Laboratory validation planned.  
> **Not a medical product.** External-use concept only. No claim of healing, treatment, or clinical efficacy is made.

---

## Project Summary

| Item | Detail |
|------|--------|
| **Problem** | High burden of infected diabetic foot ulcers and delayed burn care in Sindh; limited access to affordable antimicrobial dressings |
| **Solution concept** | Dry multi-layer first-aid pad using Aseel date-seed phenolics (lead: catechin) + sodium alginate + local fibre, wrapped in simple gauze |
| **Target pathogen** | *Staphylococcus aureus* (GyrB, PDB 4URO) |
| **Key result so far** | Catechin prioritised by structure-based docking (−7.5 kcal/mol range in original screen; validated protocol RMSD 0.59 Å for novobiocin) |
| **Local resources** | Aseel date seeds (Khairpur region), wheat-husk / date-seed fibre, food-grade sodium alginate |
| **Intended users** | Lady Health Workers, basic health units, early cover during transfer to hospital |

---

## Repository Structure

| Folder | Contents |
|--------|----------|
| `data/` | Ligand list, PubChem 3D structures (CIDs), literature table |
| `docking/` | Colab notebook, interactive 3D viewer, results CSV, poses |
| `validation/` | Redocking notes |
| `screening/` | PAINS / SwissADME / BLASTp placeholders |
| `figures/` | Pose images and diagrams |
| `proposal/` | Space for proposal documents and cost model |
| `references.md` | Full citation list |

---

## Key Computational Results

- **Target:** *S. aureus* DNA gyrase subunit B (PDB 4URO), novobiocin site  
- **Method:** AutoDock Vina (exhaustiveness 32)  
- **Validation:** Novobiocin redocking RMSD ≈ 0.59 Å  
- **Lead candidate:** Catechin (good predicted fit + high natural abundance in Aseel seeds)  
- **Supporting compound:** Gallic acid  
- **Conservation:** Binding-site residues conserved in *S. epidermidis* (BLASTp)

Interactive 3D viewer: [`docking/viewer/gyrb_docking_viewer.html`](docking/viewer/gyrb_docking_viewer.html)  
(Open locally in a browser; requires internet for 3Dmol.js)

---

## How to Reproduce

1. Open `docking/notebook/catechin_gallic_pH_docking.ipynb` in Google Colab.
2. Upload prepared receptor (`.pdbqt`) or raw 4URO PDB.
3. Set grid centre/size to match original docking.
4. Run cells in order.

Ligand structures and CIDs are in `data/ligands/`.

---

## Limitations (important for reviewers)

- Docking scores are **predictions**, not measured antibacterial activity.
- Catechin/gallic acid carry PAINS alerts → experimental confirmation required.
- No laboratory MIC, cytotoxicity, or stability data yet.
- Seed availability estimates are for all date varieties; recoverable Aseel share is unknown.
- This is an early-stage research concept, not a finished medical device.

---

## How to Cite This Work

If you use this repository or the computational results, please cite:

> [Your Name]. (2026). *PhenoGuard: Computational prioritisation of Aseel date-seed phenolics against S. aureus GyrB for a low-cost first-aid dressing platform* [Computer software / Research repository]. https://github.com/[your-username]/aseel-dressing-platform

Also cite the primary literature listed in `references.md`, especially Majid et al. (2023) for Aseel phenolic content.

---

## License

MIT License – see [LICENSE](LICENSE).  
You are free to use, modify, and build upon this work with attribution.

---

## Author & Contact

- **Author:** [Your Full Name]  
- **Institution:** [Your University], Sindh, Pakistan  
- **Supervisor / Mentor:** [Name if applicable]  
- **Purpose:** Undergraduate / postgraduate research project and scholarship applications (Sindh Youth Innovation, national & international scholarships)

---

*Built with local materials in mind. Designed for impact in resource-limited settings.*
