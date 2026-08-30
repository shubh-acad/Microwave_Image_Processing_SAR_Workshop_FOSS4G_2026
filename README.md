# Microwave Image Processing: Exploring realms of Earth through spaceborne Radars using Python

A hands-on, Python-based tutorial on **Synthetic Aperture Radar (SAR) image
processing**, using free **Sentinel-1** data. Every session is practical: you open real
SAR imagery, calibrate it, filter speckle, and run applications - writing the processing
from scratch with NumPy so everything is built from scratch.

The environment is managed with **[Pixi](https://pixi.sh)** - one command installs a
fully reproducible environment (GDAL, rasterio, JupyterLab and the whole SAR stack), the
same on Windows, macOS, and Linux. 

---

## What you'll learn

| # | Session | Contents |
|---|---------|----------|
| 1 | **Introduction to Microwave Remote Sensing** | Foundations, SAR geometry, image formation (SLC vs GRD), opening data with GDAL, NumPy on SAR arrays, the visualization / stretch problem |
| 2 | **Sentinel-1 Data & Speckle Filtering** | Sentinel-1 modes/products, multilooking, and speckle filtering (boxcar + Lee from scratch) with ENL metrics |
| 3 | **Radiometric Calibration** | DN → σ⁰ from scratch, reading the calibration LUT, interpolating and applying it |
| 4 | **Applications** |**Ship detection** (CA-CFAR) and **vegetation** --> **false-colour composite**, and **flood mapping**|

Processing chain throughout: **open → calibrate (DN → σ⁰) → speckle filter →
application**, always in **linear power**, converting to **dB only for display**.

---

## Repository structure

```
Microwave image processing/
├── README.md
├── pixi.toml            <- environment definition (Pixi)
├── pixi.lock            <- exact locked versions (commit this)
├── .gitignore
├── datasets/            <- SAR sample data 
└── notebooks/           <- the tutorial notebooks (.ipynb)
```

---

## Setup with Pixi (recommended)

### 1. Install Pixi (once per machine)

**macOS / Linux**
```bash
curl -fsSL https://pixi.sh/install.sh | bash
```
**Windows (PowerShell)**
```powershell
iwr -useb https://pixi.sh/install.ps1 | iex
```
or <br />

Download pixi from installer at https://pixi.prefix.dev/latest/installation/ <br />
Restart your terminal afterwards so `pixi` is on your PATH.

### 2. Get the repository

```bash
git clone https://github.com/shubh-acad/Microwave_Image_Processing_SAR_Workshop_FOSS4G_2026.git
cd "Microwave_Image_Processing_SAR_Workshop_FOSS4G_2026"
```

### 3. Launch — one command

```bash
pixi run lab
```

That's it. On first run Pixi reads `pixi.lock`, installs the exact environment into a
local `.pixi/` folder, and launches **JupyterLab** using that environment. No activation,
no kernel registration, no base-environment pollution.

Other handy commands:

```bash
pixi install        # just build the environment (without launching Lab)
pixi shell          # drop into an activated shell (like `conda activate`)
pixi run spyder     # launch Spyder (has a Variable Explorer, useful for demos)
```

### Choosing the kernel in JupyterLab

Because Lab is launched **through Pixi**, the default **"Python 3 (ipykernel)"** kernel
*is* this environment - just select it (or accept the default) and run. 

If you also have a conda environment with a similar name, **do not** pick that one; the Pixi kernel is the
default Python 3 kernel here. To confirm you're in the right place, run in any cell:

```python
import sys; print(sys.executable)     # the path should contain ".pixi/"
```

---

## Data

The `datasets/` folder is **intentionally excluded from git** - SAR scenes are large and
would bloat the repository. Download the sample data separately and place it in
`datasets/`:

- **Sample data pack:** 
[Datasets](https://drive.google.com/drive/folders/18I5p4Mp4yt7UOtgQ9w7Jh9a9nW8swHR5?usp=sharing)


After downloading, your `datasets/` folder should contain the provided sample scenes
referenced by the notebooks in .zip format.

Extract the folders and keep them inside datasets folder.

---

## What's inside the environment

Defined in `pixi.toml`, pinned in `pixi.lock`:

- **Geospatial / SAR:** `gdal`, `rasterio`, `geopandas`, `scikit-image`
- **Scientific stack:** `numpy`, `scipy`, `pandas`, `xarray`, `rioxarray`, `matplotlib`
- **Notebook tooling:** `jupyterlab`, `ipykernel`, `ipywidgets`, `ipympl`, `spyder`,
  plus the JupyterLab variable inspector and `gdown` (pip)

---

## References

**Speckle filtering**
- Lee, J.-S. (1980). "Digital image enhancement and noise filtering by use of local
  statistics." *IEEE TPAMI*, PAMI-2(2), 165–168.

**Polarimetry / decomposition**
- Cloude, S.R. & Pottier, E. (1997). "An entropy based classification scheme for land
  applications of polarimetric SAR." *IEEE TGRS*, 35(1), 68–78.


**Vegetation index (RVI)**
- Kim, Y. & van Zyl, J.J. (2009). *IEEE TGRS*, 47(8), 2519–2527.
- Mandal, D. et al. (2020). "Dual polarimetric radar vegetation index…" *Remote Sensing
  of Environment*, 247, 111954.

---

