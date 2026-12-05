# Quasiparticle Band Structure, Excitonic Absorption, and Spin-Orbit Coupling in Monolayer 2H-MoS₂ from First Principles

**Author:** Md. Mohiuddin — Department of Physics, University of Dhaka  
**Project Report:** [`report/MoS2_GW_BSE_Project_Report.pdf`](report/MoS2_GW_BSE_Project_Report.pdf) *(added upon compilation)*  
**Contents:** First-principles input files, output logs/eigenvalues, crystal structures (`.cif`, `.xsf`), and full convergence and production plots (`.png` / `.pdf`) — **no processing or workflow scripts are included**.

---

## Acknowledgment

> This study originated from ongoing scientific discussions and back-and-forth email correspondence with **Prof. Li Yang** (Albert Gordon Hill Professor of Physics, Department of Physics, Washington University in St. Louis; `yangli@wustl.edu` / `lyang@physics.wustl.edu`), sharing intermediate DFT, $G_0W_0$, and BSE results and incorporating his physical feedback on non-uniform subsampling (NNS), quasiparticle convergence, excitonic $1/N_k$ extrapolation, and spin–orbit splitting in 2D transition-metal dichalcogenides.

---

## Key Quantitative Results Summary

- **Relaxed PBE structure** (`80/320 Ry`, `12×12×1`, `c = 20 Å`): $a = 3.1851\ \text{Å}$, $h_{\text{S}} = 1.5629\ \text{Å}$, Mo–S bond $2.4117\ \text{Å}$.
- **PBE no-SOC → SOC**: $E_g^{\text{dir}}(K\!\to\! K) = 1.6757 \to 1.5979\ \text{eV}$; $\Delta_{\text{SO}}^{\text{VB}}(K) = 148.10\ \text{meV}$, $\Delta_{\text{SO}}^{\text{CB}}(K) = 3.00\ \text{meV}$.
- **Hybrid functionals (no SOC)**: HSE06 ($\alpha=0.25, \omega=0.106\ a_0^{-1}$) gives $2.1460\ \text{eV}$; PBE0 gives $2.7727\ \text{eV}$; exact-exchange scan follows $E_g(K) \approx 1.69 + 1.71\,\alpha\ \text{eV}$.
- **Scalar-relativistic $G_0W_0$@PBE (2D slab Coulomb truncation + NNS)**: $E_g(K\!\to\! K) = 2.5262\ \text{eV}$ ($+0.8505\ \text{eV}$ gap opening); $\text{VB}(\Gamma)-\text{VB}(K) = -0.1152\ \text{eV}$; $\text{CB}(\Lambda)-\text{CB}(K) = +0.2032\ \text{eV}$; $\text{IP}_{\text{GW}} = 6.9072\ \text{eV}$, $\text{EA}_{\text{GW}} = 4.3810\ \text{eV}$; Keldysh screening length $\rho_0 \approx 40.76\ \text{Å}$.
- **Spinor $G_0W_0$+SOC@PBE**: $E_g(K\!\to\! K) = 2.4471\ \text{eV}$; $\text{VB}(\Gamma)-\text{VB}(K_{\text{top}}) = -0.1853\ \text{eV}$; $\text{CB}(\Lambda)-\text{CB}(K_{\text{bot}}) = +0.1653\ \text{eV}$; $\Delta_{\text{SO}}^{\text{VB}}(K) = 154.14\ \text{meV}$; $\Delta_{\text{SO}}^{\text{CB}}(K) = 9.96\ \text{meV}$.
- **No-SOC GW+BSE**: $36\times 36$ NNS ($4\times 4$ coarse) gives $E_1 = 1.8010\ \text{eV}$, $E_b = 0.7252\ \text{eV}$, $1s$ $r_{\text{rms}} = 10.60\ \text{Å}$; 4-point $1/N_k\!\to\!0$ extrapolation ($k=24,36,48,60$ NNS) gives $E_b(\infty) = 0.5971\ \text{eV}$, $E_1(\infty) = 1.9291\ \text{eV}$.
- **Full-Spinor GW+BSE+SOC**: $36\times 36$ NNS gives bright $A = 1.7110\ \text{eV}$ ($E_b = 0.7361\ \text{eV}$, dark–bright $\Delta_{d\text{-}b} = 14.96\ \text{meV}$, $r_{\text{rms}} = 10.44\ \text{Å}$) and bright $B = 1.8608\ \text{eV}$ ($\Delta_{AB} = 150.0\ \text{meV}$); 3-point $1/N_k\!\to\!0$ extrapolation ($k=24,36,48$ NNS) gives $E_b(\infty) = 0.5990\ \text{eV}$, $E_A(\infty) = 1.8507\ \text{eV}$, $E_B(\infty) = 2.0007\ \text{eV}$.

---

## Repository Structure (Data & Figures Only)

| Directory | Contents |
|---|---|
| `structure/` | Initial & PBE-relaxed crystal structures (`MoS2_init.{cif,xsf}`, `MoS2_relaxed.{cif,xsf}`) |
| `01_dft/` | Quantum ESPRESSO DFT inputs/outputs: kinetic cutoff, $k$-mesh, vacuum & cell-relaxation tests, PDOS, orbital fatbands, strained $a_{\text{exp}}$ vs PBE, HSE06/PBE0 $\alpha$ & $\omega$ sweeps, and FR-PBE SOC bands |
| `02_gw/` | BerkeleyGW scalar-relativistic inputs/outputs: `epsilon`/`sigma` convergence (`15/25/35 Ry`, `200–1602` bands), uniform vs NNS & $c=20/25\ \text{Å}$ tests, and `19→55` $k$-point $G_0W_0$ production band structure |
| `03_bse/` | BerkeleyGW no-SOC `kernel`/`absorption`/`plotxct` inputs/outputs: uniform vs NNS absorption, $24\times 24$ to $60\times 60$ fine-grid $1/N_k$ extrapolation, Keldysh comparison, and $1s$ real-space exciton amplitude |
| `04_gw_soc/` | Full-spinor BerkeleyGW $G_0W_0$+SOC inputs/outputs (`19→31` $k$-point band structure & SOC spin splittings) |
| `05_bse_soc/` | Full-spinor BerkeleyGW BSE+SOC inputs/outputs: $A/B$ exciton absorption, dark–bright fine-structure eigenvalues, $24\times 24$ to $48\times 48$ NNS $1/N_k$ scaling, and $A$-exciton real-space wavefunction |
| `figures/` | All 19 convergence and production figures (`fig01`–`fig19`, `.png` and `.pdf`) |
| `report/` | Compiled PRB-style technical project report (`MoS2_GW_BSE_Project_Report.pdf`) |

---

## Complete Figure Index (`figures/`)

| Figure | File | Description |
|---|---|---|
| Fig. 01 | `fig01_conv_ecut.{png,pdf}` | DFT wavefunction & charge-density cutoff convergence (`50–100 Ry`) |
| Fig. 02 | `fig02_conv_kpts.{png,pdf}` | DFT in-plane $k$-mesh convergence (`6×6` to `24×24`) |
| Fig. 03 | `fig03_conv_vacuum.{png,pdf}` | DFT vacuum spacing convergence (`c = 12–30 Å`) |
| Fig. 04 | `fig04_bands_pdos_relaxed.{png,pdf}` | Relaxed PBE band structure and projected density of states |
| Fig. 05 | `fig05_fatbands_relaxed.{png,pdf}` | Orbital-resolved Mo $4d$ / S $3p$ fatbands along $\Gamma\text{–}M\text{–}K\text{–}\Gamma$ |
| Fig. 06 | `fig06_bands_exp_vs_pbe.{png,pdf}` | Experimental lattice ($a=3.160\ \text{Å}$) vs relaxed PBE ($a=3.1851\ \text{Å}$) bands |
| Fig. 07 | `fig07_hse06_vs_pbe.{png,pdf}` | HSE06 vs PBE band structure comparison |
| Fig. 08 | `fig08_gap_vs_alpha.{png,pdf}` | Hybrid band gaps and $K\text{–}\Lambda$ valley crossover vs exact-exchange fraction $\alpha$ |
| Fig. 09 | `fig09_gap_vs_omega.{png,pdf}` | HSE direct/indirect gaps vs range-separation parameter $\omega$ |
| Fig. 10 | `fig10_bands_soc.{png,pdf}` | Fully relativistic PBE+SOC vs scalar PBE bands and $K$-valley splittings |
| Fig. 11 | `fig11_gw_conv_eps_nbnd.{png,pdf}` | $G_0W_0$ dielectric cutoff $\varepsilon_{\text{cut}}$ and empty-band $N_{\text{bnd}}$ convergence |
| Fig. 12 | `fig12_gw_bands_nosoc.{png,pdf}` | Scalar-relativistic $G_0W_0$@PBE vs DFT band structure |
| Fig. 13 | `fig13_bse_absorption_nosoc.{png,pdf}` | No-SOC GW+BSE vs GW-RPA optical absorption and uniform vs NNS shift |
| Fig. 14 | `fig14_bse_kconv_nosoc.{png,pdf}` | No-SOC BSE fine $k$-grid ($1/N_k\to 0$) convergence of $E_1$ and $E_b$ |
| Fig. 15 | `fig15_exciton_1s_nosoc.{png,pdf}` | No-SOC $1s$ exciton real-space electron probability density ($r_{\text{rms}} = 10.60\ \text{Å}$) |
| Fig. 16 | `fig16_gw_bands_soc.{png,pdf}` | Full-spinor $G_0W_0$+SOC@PBE vs DFT+SOC band structure |
| Fig. 17 | `fig17_bse_absorption_soc.{png,pdf}` | Full-spinor GW+BSE+SOC $A$ and $B$ excitonic absorption spectrum |
| Fig. 18 | `fig18_bse_kconv_soc.{png,pdf}` | Spinor BSE+SOC $1/N_k\to 0$ extrapolation for $E_A$, $E_B$, and $E_b$ |
| Fig. 19 | `fig19_exciton_A_soc.{png,pdf}` | Full-spinor $A$-exciton real-space wavefunction density ($r_{\text{rms}} = 10.44\ \text{Å}$) |
