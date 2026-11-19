# Molecular Mode

The **Molecular Mode** workbench (`src/components/MolecularWorkbench.tsx`) performs relativistic elastic scattering calculations for molecular targets using ELSEPA's **ELSCATM** program.

---

## Theoretical Framework: Independent Atom Model (IAM)

ELSCATM calculates molecular scattering cross sections within the **Independent Atom Model (IAM)** (additivity rule with interference). 

For a randomly oriented molecule comprising $N$ constituent atoms located at fixed Cartesian coordinates $\mathbf{r}_i$, ELSCATM first solves the atomic Dirac equations for each unique atomic species to extract direct scattering amplitudes $f_i(\theta)$ and spin-flip amplitudes $g_i(\theta)$.

The orientation-averaged molecular differential cross section is then evaluated as the coherent sum of atomic amplitudes:

$$\left(\frac{d\sigma}{d\Omega}\right)_{\text{mol}}(\theta) = \sum_{i=1}^N \left(\frac{d\sigma}{d\Omega}\right)_i(\theta) + \sum_{i=1}^N \sum_{j \neq i}^N \left[ f_i(\theta) f_j^*(\theta) + g_i(\theta) g_j^*(\theta) \right] \frac{\sin(q R_{ij})}{q R_{ij}}$$

where:
* $\left(\frac{d\sigma}{d\Omega}\right)_i(\theta) = |f_i(\theta)|^2 + |g_i(\theta)|^2$ is the independent atomic differential cross section of atom $i$.
* $R_{ij} = |\mathbf{r}_i - \mathbf{r}_j|$ is the internuclear distance between atoms $i$ and $j$.
* $q = 2k \sin(\theta/2)$ is the magnitude of the momentum transfer vector, with wave number $k = p/\hbar$.
* The interference term $\frac{\sin(q R_{ij})}{q R_{ij}}$ accounts for coherent phase differences between waves scattered by different atomic centers.

### Model Approximations and Assumptions
* **Interference**: Coherent intra-molecular interference is explicitly evaluated across all atom pairs.
* **Incoherent Scattering**: ELSCATM also calculates the incoherent cross section, representing the simple additive sum of atomic cross sections without interference:
  $$\left(\frac{d\sigma}{d\Omega}\right)_{\text{incoh}}(\theta) = \sum_{i=1}^N \left(\frac{d\sigma}{d\Omega}\right)_i(\theta)$$
* **Chemical Bonding**: The IAM assumes spherical, isolated atomic electron densities centered at nuclear sites; deformation of valence electron clouds due to chemical bonding is neglected.
* **Thermal Vibrations**: No Debye-Waller factors or rovibrational averaging are included; internuclear distances are treated as rigid equilibrium geometries.

---

## Molecular Geometry and Presets

The interface provides ready-to-use geometries for standard molecules and a flexible 3D coordinate editor:

### Built-in Preset Geometries
* **Water ($H_2O$)**: 3 atoms, $C_{2v}$ symmetry, polarizability $\alpha = 1.457 \times 10^{-24}\text{ cm}^3$.
* **Carbon Dioxide ($CO_2$)**: 3 atoms, linear $D_{\infty h}$, $\alpha = 2.91 \times 10^{-24}\text{ cm}^3$.
* **Methane ($CH_4$)**: 5 atoms, tetrahedral $T_d$, $\alpha = 2.59 \times 10^{-24}\text{ cm}^3$.
* **Nitrogen Gas ($N_2$)**: 2 atoms, diatomic $D_{\infty h}$, $\alpha = 1.74 \times 10^{-24}\text{ cm}^3$.
* **Benzene ($C_6H_6$)**: 12 atoms, planar aromatic ring $D_{6h}$, $\alpha = 1.00 \times 10^{-23}\text{ cm}^3$.
* **Uranium Hexafluoride ($UF_6$)**: 7 atoms, octahedral $O_h$, $\alpha = 8.00 \times 10^{-24}\text{ cm}^3$.

### Interactive Molecule Builder
* **Add Atom**: Inserts a new atomic site into the coordinate table.
* **Remove Atom**: Deletes an atomic site (a minimum of one atom is required).
* **Atomic Number ($Z$)**: Sets the element for each site ($1 \le Z \le 103$).
* **Coordinates ($x, y, z$)**: Cartesian positions specified in **Angstroms** ($\text{\AA}$).
* **Molecular Polarizability**: Average dipole polarizability in $\text{cm}^3$ (or $\text{\AA}^3$).

---

## Configurable Physical Models

* **Projectile**: Electron ($e^-$) or Positron ($e^+$).
* **Kinetic Energy ($E$)**: Incident beam energy in eV, keV, or MeV ($E \ge 10\text{ eV}$).
* **Exchange Potential ($e^-$ only)**:
  * None (`MEXCH 0`)
  * Furness-McCarthy (`MEXCH 1`)
  * Riley-Truhlar (`MEXCH 3`)
* **Correlation-Polarization**:
  * None (`MCPOL 0`)
  * Buckingham (`MCPOL 1`)
* **Inelastic Absorption**:
  * None (`MABS 0`)
  * LDA-I absorption potential (`MABS 1`) with user-configurable **Absorption Strength** and **Excitation Energy** (in eV).

---

## Simulation Outputs and Visualization

Results are displayed in interactive charts and metrics cards:

1. **Molecular Cross Section Curves**:
   * **Coherent Differential Cross Section**: Plots $(d\sigma/d\Omega)_{\text{coh}}$ including intra-molecular interference fringes.
   * **Incoherent Differential Cross Section**: Overlays $(d\sigma/d\Omega)_{\text{incoh}}$ (pure additivity baseline).
   * Supports both logarithmic and linear cross-section axes.
2. **Integrated Cross Section Summary**:
   * Total Elastic Cross Section ($\sigma_{\text{el}}$)
   * First Transport Cross Section ($\sigma_1$)
   * Second Transport Cross Section ($\sigma_2$)
   * Absorption Cross Section ($\sigma_{\text{abs}}$)
3. **Data Export**:
   * **Export CSV**: Downloads the complete angular cross-section distribution for both coherent and incoherent channels.
   * **Save Run**: Stores the molecular simulation and its complete 3D atomic geometry in [[Saved Runs and Datasets]].
