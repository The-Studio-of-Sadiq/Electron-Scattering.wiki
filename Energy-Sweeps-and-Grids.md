# Energy Sweeps and Grids

The **Energy Spectrum Sweep Viewer** (`src/components/EnergySweepViewer.tsx`) computes and plots integrated scattering cross sections across a spectrum of incident projectile energies.

By calculating cross sections over wide energy ranges, researchers can analyze the transition between low-energy screening/polarization dynamics and relativistic high-energy Rutherford/Mott scattering regimes.

---

## Grid Configuration Modes

The sweep viewer provides three energy grid distribution modes:

### 1. Default Standard Grid
* **Description**: A canonical 16-point logarithmically distributed series covering 5 orders of magnitude from 10 eV to 1 MeV.
* **Energy Values**:
  $$10, 20, 50, 100, 200, 500\text{ eV}, \quad 1, 2, 5, 10, 20, 50, 100, 200, 500\text{ keV}, \quad 1\text{ MeV}$$
* Provides an immediate broad-spectrum overview without manual configuration.

### 2. Logarithmic Range Mode (`logGrid`)
* **Parameters**:
  * **Minimum Energy ($E_{\min}$)**: Lower bound in eV ($E_{\min} \ge 10\text{ eV}$).
  * **Maximum Energy ($E_{\max}$)**: Upper bound in eV ($E_{\max} \le 10^9\text{ eV}$, $E_{\max} > E_{\min}$).
  * **Number of Points ($N$)**: Total count of grid points ($1 \le N \le 100$).
* **Mathematical Definition**:
  For point index $i \in \{0, \dots, N-1\}$:
  $$E_i = \exp\left[ \ln(E_{\min}) + i \cdot \frac{\ln(E_{\max}) - \ln(E_{\min})}{N - 1} \right]$$
* **Rounding & Precision**: Every generated intermediate point is rounded to **4 significant figures** to ensure clean numerical representations, while guaranteeing exact matching at endpoints $E_0 = E_{\min}$ and $E_{N-1} = E_{\max}$.

### 3. Custom Energy List (`parseEnergyList`)
* **Flexible Delimiters**: Accepts arbitrary numerical lists separated by whitespace, commas, semicolons, or newlines.
* **Notation Support**:
  * Standard integer and decimal notation: `100`, `250.5`.
  * Scientific exponential notation: `1e3`, `2.5E4`, `5e6`.
  * Fortran double-precision exponent notation: `1.0D3`, `5.0d4`.
* **Sanitization**: Automatically parses, deduplicates, and sorts input values in strictly ascending numerical order.

---

## Live Validation Rules and Limits

Both client-side logic (`src/physics/energyGrid.ts`) and the server endpoint (`POST /api/energy-sweep`) enforce identical validation constraints:

1. **Energy Boundaries**:
   * **Minimum Energy**: E ≥ 10 eV (the application limit; ELSEPA 2021 itself stops below 5 eV).
   * **Maximum Energy**: $E \le 10^9\text{ eV}$ ($1\text{ GeV}$).
2. **Point Count Limits**:
   * Minimum points: at least **1** valid energy point ($N \ge 1$).
   * Maximum points: at most **100** points ($N \le 100$) per sweep request to prevent resource exhaustion.
3. **Array Validity**:
   * All entries must evaluate to finite positive numbers.
   * Duplicate energy entries are merged.
4. **Server Rejection**:
   * If any validation rule fails on native execution, the backend rejects the request immediately with **HTTP 400 Bad Request** accompanied by a structured JSON error detailing the failing condition.

---

## Execution and Charting

* **Grid Preview**: The UI displays a live preview showing the formatted energy points count and an abbreviated list of values before starting the calculation.
* **Execution**: Executes ELSCATA across each energy point using the target configuration defined in the [[Atomic Workbench]] (including custom electron densities or nuclear overrides).
* **Interactive Log-Log Visualization**:
  * **Total Elastic Cross Section ($\sigma_{\text{el}}$)**: Integrated over the full sphere ($0^\circ \le \theta \le 180^\circ$).
  * **First Transport Cross Section ($\sigma_1$)**: Momentum-transfer cross section:
    $$\sigma_1 = 2\pi \int_0^\pi \frac{d\sigma}{d\Omega}(\theta) (1 - \cos\theta) \sin\theta \, d\theta$$
  * **Second Transport Cross Section ($\sigma_2$)**: Viscosity cross section:
    $$\sigma_2 = 3\pi \int_0^\pi \frac{d\sigma}{d\Omega}(\theta) \sin^3\theta \, d\theta$$
  * Features tooltip hover inspection, metric toggles, and responsive resizing.
