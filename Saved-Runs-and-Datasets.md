# Saved Runs and Datasets

The simulator includes persistent storage, comparative analytics, batch simulation routines, and experimental dataset overlay tools to streamline data analysis.

---

## 1. Saved Runs Manager

The **Saved Runs Manager** (`src/components/SavedRunsManager.tsx`) manages simulation history stored locally within the browser:

### Persistence & Storage
* All simulation runs (both atomic and molecular) are stored in browser **`localStorage`** (`src/utils/localStorage.ts`).
* Stored records capture:
  * Full input parameter specification (`ElsepaInputParams` or `MolecularInputParams`).
  * Target configuration (atomic number $Z$, mass number $A$, ion charge $q$, molecular coordinates).
  * Calculated scattering observables (DCS, Sherman function, phase shifts, transport cross sections).
  * Verbatim ELSCATA/ELSCATM input decks.
  * Custom experimental notes, timestamps, and computation runtimes.

### Comparative Visual Analysis
* **Multi-Run Overlay**:
  * Users can select up to **6 simulation runs** simultaneously.
  * The overlay chart displays all selected curves on a unified axis with distinct color coding, allowing direct comparison across different elements, energies, or exchange-correlation models.
* **Percentage Difference Mode**:
  * When exactly **2 runs** are selected, the view can switch to **Percentage Difference**.
  * Evaluates and plots the relative discrepancy as a function of scattering angle $\theta$:
    $$\Delta(\%) = \frac{\text{DCS}_2(\theta) - \text{DCS}_1(\theta)}{\text{DCS}_1(\theta)} \times 100$$
  * Useful for quantifying relativistic effects, exchange model discrepancies, or solid-state muffin-tin alterations.
* **Variable Selection**:
  * Toggle between Differential Cross Section ($d\sigma/d\Omega$) and Sherman Function ($S(\theta)$) comparison.

### Workflow Integration
* **Clone to Workbench**: Restores all parameters from a historical run back into the active [[Atomic Workbench]] or [[Molecular Mode]], enabling rapid parameter variation without re-entering values.
* **Load to Active View**: Directly populates the Results Dashboard with the saved run's outputs.
* **Search & Filter**: Real-time filtering across stored records by element symbol, atomic number, energy, date, or text contained in experimental notes.
* **JSON Import & Export**:
  * **Export**: Downloads all saved simulation records as a single structured JSON archive.
  * **Import**: Restores saved runs from a previously exported JSON file.

### Automated Batch Simulations
The batch execution drawer executes automated sweeps over multiple targets without manual intervention:
* **Element Sweep**: Runs ELSCATA sequentially across a defined list of atomic numbers (e.g., $Z \in \{6, 26, 79, 92\}$) at a fixed kinetic energy.
* **Energy Sweep Series**: Runs ELSCATA sequentially across multiple energies (e.g., 1 keV, 10 keV, 100 keV, 1 MeV) for a single element.
* Staged progress indicators report active run status, automatically saving each result into the runs manager.

---

## 2. Experimental Dataset Overlay

The **Dataset Upload Panel** (`src/components/DatasetUploadPanel.tsx`) allows researchers to overlay real-world experimental scattering measurements directly onto theoretical ELSEPA calculations:

### File Requirements and Parsing
* **Supported Formats**: Plain text files with extensions `.dat`, `.csv`, or `.txt`.
* **File Size Limit**: Maximum **5 MB**.
* **Column Parsing** (`src/utils/datasetParser.ts`):
  * Automatically ignores comment lines (starting with `#`, `!`, or `*`) and blank lines.
  * Reads the first two numeric columns of each data line:
    * **Column 1**: Scattering angle $\theta$ in **degrees** ($0^\circ \le \theta \le 180^\circ$).
    * **Column 2**: Differential cross section (DCS) in either $\text{cm}^2/\text{sr}$ or $a_0^2/\text{sr}$.
  * Handles standard comma, space, and tab delimiters, as well as scientific and exponential notation.

### Curve Overlay in the Results Dashboard
* Uploaded datasets can be selected in the **Results Dashboard** overlay menu.
* Experimental measurements are rendered as distinct scatter points with hoverable inspection tooltips superimposed directly onto the continuous ELSEPA theoretical curve.
* Enables direct validation of theoretical cross sections against published laboratory measurements or beamline detectors.
