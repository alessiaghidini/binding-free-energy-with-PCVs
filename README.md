# Path-based binding free energy with PCVs

Analysis notebook for:

> A. Ghidini, B. Roux, A. Cavalli. **Best Practices in Path-Based Binding Free Energy Calculations.** *Submitted* (2026).

The notebook computes the absolute binding free energy of the trypsin–benzamidine complex with the path collective variable (PCV) framework of Ghidini, Cavalli, Roux, *J. Phys. Chem. B* 2025, 129, 6805–6816. It covers every contribution, from the PMF along the path to the final ΔG°<sub>b</sub>. It compares four enhanced sampling methods (US, WTMetaD, eABF, SMD) and three conventions (PCV-ep, PCV-int-site, PCV-int-states).

> **Note:** the simulation data are **not** included in this repository. The notebook is shown with all outputs, figures and tables precomputed, so you can follow every step. Input files are available from the corresponding authors on request (see [Data availability](#data-availability)).

## Method

The equilibrium binding constant is decomposed as

$$
K_{\rm eq} = \frac{1}{\langle \rho_{\rm cm}(\mathbf{r}_\infty) \rangle_{H_{\rm bulk}}}\; e^{-\beta\left[\Delta G_{\rm pcv} + G^\perp_{\rm bulk} - G^\perp_{\rm site}\right]},
\qquad
\Delta G^\circ_b = -k_BT \ln\left(K_{\rm eq}\, C^\circ\right)
$$

and the three conventions differ only in how the bound and unbound states are represented along the path coordinate $s$:

| Convention | Bound state | Unbound state |
|---|---|---|
| PCV-ep | $s_0$ | $s_1$ |
| PCV-int-site | site region of $s$ | $s_1$ |
| PCV-int-states | site region of $s$ | bulk region of $s$ |

## Notebook structure

| Notebook section | Paper step | Quantity |
|---|---|---|
| Step 1 | Step 1 | Reference path, PCVs $s$ and $\zeta$, orthogonal restraint $u^\perp$, site/bulk regions |
| Step 2 | Step 2a | PMF along $s$ and $\Delta G_{\rm pcv}$ for each method and convention |
| Step 3 | Step 2b | Densities of $s$ in the bound and unbound states |
| Step 4 | Step 3 | Ligand COM density at $\mathbf{r}_\infty$ |
| Step 5 | Step 4 | Free energy cost of $u^\perp$ in the site and in the bulk |
| Step 6 | Step 5 | $K_{\rm eq}$ and $\Delta G^\circ_b$ for all conventions and methods |

Each MD contribution is reported with its block-averaged SEM, 95% confidence interval and convergence time. The uncertainties of the PMF term are those of Table 2 of the paper.

## Requirements

- Python ≥ 3.9
- numpy, scipy, pandas, matplotlib, jupyter

```bash
pip install numpy scipy pandas matplotlib jupyter
```

## Usage

1. Request the input files (see below) and place them as listed in the **Parameters** cell of the notebook (`data_files`, `pmf_s_files`, `pmf_zeta_files`).
2. Open `binding-free-energy-with-pcv.ipynb` and run **Kernel → Restart & Run All**.

All analysis choices (integration regions, bin widths, number of blocks, convergence tolerance) are set in the **Parameters** cell. Figures are written to `plots/`.

Units: simulation files in kJ/mol, nm, ps (GROMACS/PLUMED); analysis in kcal/mol, Å, ns. T = 300 K.

## Data availability

The input files are available from the corresponding authors on reasonable request:

- COLVAR files from unbiased MD (ligand in the site and in the bulk, with and without $u^\perp$)
- PMFs along $s$ from US, WTMetaD, eABF and SMD
- PMFs along $\zeta$ in the bulk from US, WTMetaD and eABF

Simulation setup and parameters are described in the paper and its Supporting Information.

## Citation

If you use this notebook, please cite:

```bibtex
@article{ghidini2026bestpractices,
  title   = {Best Practices in Path-Based Binding Free Energy Calculations},
  author  = {Ghidini, Alessia and Roux, Beno{\^\i}t and Cavalli, Andrea},
  journal = {Submitted},
  year    = {2026}
}

@article{ghidini2025pcv,
  title   = {Binding Free Energy Calculations Based on the Path Collective Variable along a String Pathway},
  author  = {Ghidini, Alessia and Cavalli, Andrea and Roux, Beno{\^\i}t},
  journal = {The Journal of Physical Chemistry B},
  volume  = {129},
  pages   = {6805--6816},
  year    = {2025}
}
```

## Contact

- Benoît Roux — roux@uchicago.edu
- Andrea Cavalli — andrea.cavalli@epfl.ch

## License

[MIT](LICENSE)
