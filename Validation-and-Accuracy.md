# Validation and Accuracy

The Electron Scattering Simulator enforces rigorous numerical validation to guarantee that in-browser WebAssembly calculations reproduce official ELSEPA results without approximation or drift.

---

## 1. Automated Parity Test Suite (`wasm/parity.test.ts`)

The parity test suite performs a comprehensive three-way numerical comparison across:
1. **WebAssembly Build**: The browser physics engine (`public/elsepa/elsepa.{js,wasm}`).
2. **Native gfortran Compilation**: Native Linux/macOS binaries compiled with `gfortran -O2`.
3. **Canonical Reference Tables**: Pre-calculated reference tables stored in `validations/`.

### Test Benchmark Matrix (21 Cases)
The suite verifies 21 distinct physical configurations:
* **Target Diversity**: Light, medium, and heavy atomic elements (Hydrogen $Z=1$, Copper $Z=29$, Gold $Z=79$, Mercury $Z=80$) and molecules (Water $H_2O$).
* **Projectiles**: Electrons ($e^-$) and positrons ($e^+$).
* **Kinetic Energies**: Ranging from 100 eV up to 100 keV.
* **Physical Models**:
  * Exchange potentials: Furness-McCarthy, Riley-Truhlar, Thomas-Fermi, and static-only.
  * Correlation-polarization: Buckingham and local density approximation (LDA).
  * Inelastic absorption: LDA absorption potential with variable strength.
  * Bound state configurations: Neutral atoms, positive cations, and negative anions.
  * Environmental models: Free atoms and solid-state muffin-tin approximation.
  * Nuclear shapes: Point, Uniform, Fermi, and Helm uniform-uniform distributions.
  * Electron densities: Dirac-Fock numerical tables, DHFS, TFD, TFM, and custom user-supplied `.den` tables (`z_079.den`).
  * Standard Decks: Includes official Computer Physics Communications (CPC) reference input decks (`elscata.in`, `h2o.in`).

### Strict Numerical Tolerances
Every numerical quantity in every generated `dcs_*.dat` output is evaluated against exact tolerances:
* **Differential Cross Sections ($d\sigma/d\Omega$)**: Evaluated against a **relative tolerance of $10^{-5}$** ($0.001\%$), matching the full 6 significant digits output by ELSEPA's formatting routines.
* **Sherman Function ($S(\theta)$)**: Evaluated against an **absolute tolerance of $10^{-9}$**. An absolute threshold is required because the Sherman function crosses zero at multiple scattering angles, where relative percentage error becomes mathematically ill-conditioned.

---

## 2. Additional Specialized Test Suites

Beyond parity checking, dedicated test scripts in `wasm/` validate every layer of the application:

* **Output and Observables Verification (`wasm/outputs.test.ts`)**:
  * Asserts that the parser reads every quantity computed by ELSEPA: absorption cross sections ($\sigma_{\text{abs}}$), complex phase shifts from `dpwai.dat`, spin-rotation functions $T(\theta)$ and $U(\theta)$, central potential profiles from `scfield.dat`, and ELSEPA diagnostic warnings.
  * Verifies that every UI configuration parameter correctly maps to its corresponding ELSCATA keyword in the input deck.
* **Feature and Grid Unit Tests (`wasm/features.test.ts`)**:
  * Verifies custom energy grid generators: default 16-point grid, logarithmic range calculations (`logGrid`), endpoint invariance, and 4-significant-figure rounding.
  * Tests multi-separator string parsing (`parseEnergyList`), deduplication, sorting, and out-of-bound error handling.
  * Tests custom electron density parsing (`parseDensityFile`), comment stripping, Fortran `D` exponential notation handling, and trapezoidal charge normalization.
* **Density Editor Numerical Tests (`wasm/density.test.ts`)**:
  * Validates all electron density transformations: normalization, ionization, radial scaling, truncation, moving-window smoothing, density mixing, and live statistical moments ($\langle r \rangle, R_{50}, R_{90}$).
* **Nuclear Overrides and Ion Tests (`wasm/overrides.test.ts`)**:
  * Verifies build-time extensions for atomic weight override (`ATWGHT`), nuclear radius parameter (`NUCRAD`), skin thickness parameter (`NUCSKN`), polarization cutoff parameter (`VPOLB`), and negative ion support ($q < 0, \text{NELEC} > Z$).
* **Server Security and Behavior Tests (`wasm/server.test.ts`)**:
  * Verifies that native server execution never silently falls back to approximate models.
  * Asserts that invalid energy sweep arrays are rejected with HTTP 400.
  * Asserts that source-editing endpoints (`/api/fortran-source/*`, `/api/ts-source/*`) strictly return **HTTP 403 Forbidden** when `ENABLE_SOURCE_EDITING` is not `"true"`.
  * Verifies per-run temporary folder isolation for concurrent simulations.
* **Browser and Offline Integration Tests (`wasm/browser.test.ts`)**:
  * Automates a real headless Chromium instance via Chrome DevTools Protocol (CDP).
  * Validates in-browser WebAssembly execution in Web Workers without a server.
  * Simulates network disconnection and verifies that the Service Worker provides seamless offline simulation capabilities.
* **Performance Benchmark (`wasm/benchmark.ts`)**:
  * Measures execution speed across benchmark cases, comparing WebAssembly execution against native `gfortran` compilation and reporting timing ratios to GitHub Actions summaries.

---

## 3. Reference Tables Policy

* The reference files located in `validations/` are the canonical baseline for all parity testing.
* **Automated Generation Only**: Reference tables must never be manually modified or committed from local developer environments. They are generated exclusively by the automated `references` job in `.github/workflows/elsepa-parity.yml` via GitHub Actions `workflow_dispatch`.

---

## 4. Continuous Integration (CI) Enforcement

Every pull request and push to `main` is gated by automated CI workflows:

* **Fast Checks (`.github/workflows/ci.yml`)**:
  * TypeScript type checking (`tsc --noEmit`).
  * Production builds on Node.js 20 and Node.js 22.
  * Multi-stage Docker image compilation.
  * Path filtering: triggers the ~30-minute ELSEPA engine suite whenever engine, physics, data, or WebAssembly files are modified.
* **Engine Suite (`.github/workflows/elsepa-parity.yml`)**:
  * Installs `gfortran` on the Ubuntu runner.
  * Patches and compiles native ELSEPA executables.
  * Executes the full parity suite, unit tests, overrides suite, server suite, benchmark suite, and headless browser tests.
* **Unified Branch Protection Gate**:
  * GitHub repository branch protection requires the single consolidated check named **`CI result`**, which fails if any underlying build, Docker, or physics parity job fails or is cancelled.

---

## Reproducing Tests Locally

To run the validation suite on your local machine:

```bash
# 1. Feature, unit, and output tests (no Fortran compiler needed, runs on WebAssembly)
npx tsx wasm/features.test.ts
npx tsx wasm/density.test.ts
npx tsx wasm/overrides.test.ts
npx tsx wasm/outputs.test.ts

# 2. WebAssembly vs validations/ reference tables (no gfortran needed)
npx tsx wasm/parity.test.ts

# 3. Full three-way comparison (requires gfortran)
mkdir -p native
node wasm/patch-elsepa.mjs fortran native/patched
gfortran -O2 -Inative/patched -o native/elscata native/patched/elscata.f
gfortran -O2 -Inative/patched -o native/elscatm native/patched/elscatm.f

NATIVE_ELSCATA=$PWD/native/elscata NATIVE_ELSCATM=$PWD/native/elscatm npx tsx wasm/parity.test.ts

# 4. Server engine test (requires gfortran)
npx tsx wasm/server.test.ts
```
