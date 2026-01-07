# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

ACOLITE is an atmospheric correction system developed by RBINS (Royal Belgian Institute of Natural Sciences) for aquatic applications of satellite remote sensing. It implements the **Dark Spectrum Fitting (DSF)** algorithm for converting Top of Atmosphere (TOA) reflectance to surface reflectance, optimized for coastal and inland water applications.

The package supports 50+ satellite sensors including Landsat (5/7/8/9), Sentinel-2/MSI, Sentinel-3/OLCI, VIIRS, PlanetScope, WorldView, and various hyperspectral sensors (PRISMA, DESIS, EnMAP, EMIT, etc.).

## Installation & Running

ACOLITE uses conda for environment management (no pip install):

```bash
# Clone repository (use --depth 1 to avoid pulling old LUT history)
git clone --depth 1 https://github.com/acolite/acolite
cd acolite

# Create conda environment
conda create -n acolite -c conda-forge python=3
conda activate acolite
conda install -c conda-forge numpy matplotlib scipy gdal libgdal-jp2openjpeg \
    libgdal-netcdf pyproj scikit-image pyhdf pyresample netcdf4 h5py requests \
    pygrib cartopy zarr

# Run ACOLITE (GUI mode)
python launch_acolite.py

# Run ACOLITE (CLI mode)
python launch_acolite.py --cli --settings settings.txt --inputfile input.zip --output /output

# Retrieve LUTs for specific sensors
python launch_acolite.py --retrieve_luts --sensor Sentinel2,Landsat8
```

## Dependencies

Core dependencies (from conda-forge):
- `numpy`, `scipy` - numerical computing
- `gdal`, `libgdal-jp2openjpeg`, `libgdal-netcdf` - geospatial I/O (GDAL >= 3.9)
- `netcdf4`, `h5py`, `pyhdf` - file format support
- `pyresample`, `cartopy`, `pyproj` - reprojection and mapping
- `scikit-image`, `matplotlib` - image processing and visualization
- `requests`, `pygrib` - data retrieval

Optional:
- `fsspec`, `aiohttp` - for zarr data access
- `libRadtran v2.0.5` - for TACT thermal processing

## Architecture

```
acolite/
├── acolite/              # Main package directory
│   ├── ac/               # Atmospheric correction (gas transmittance, Rayleigh, AOT)
│   ├── acolite/          # Core pipeline (acolite_l1r.py, acolite_l2r.py, acolite_l2w.py)
│   ├── adjacency/        # RAdCor adjacency correction
│   ├── aerlut/           # Aerosol LUT handling
│   ├── api/              # Data source APIs (CDSE, EarthData, GEE, STAC)
│   ├── dem/              # Digital Elevation Model (Copernicus DEM, SRTM)
│   ├── gem/              # Generic data container class
│   ├── glint/            # Sun glint estimation (Cox-Munk)
│   ├── masking/          # Land/water and shadow masking
│   ├── output/           # Output formats (NetCDF, GeoTIFF, PNG)
│   ├── parameters/       # Water quality parameters (Chl, TSM, turbidity)
│   ├── rtm/              # Radiative Transfer Model (libRadtran integration)
│   ├── shared/           # Utility functions (~87 files)
│   ├── tact/             # Thermal Atmospheric Correction Tool
│   │
│   └── [sensor modules]  # Sensor-specific processing (54 sensors)
│       ├── landsat/      # Landsat 5/7/8/9
│       ├── sentinel2/    # Sentinel-2 MSI A/B
│       ├── sentinel3/    # Sentinel-3 OLCI A/B
│       ├── viirs/        # VIIRS
│       ├── planet/       # PlanetScope
│       ├── prisma/       # PRISMA hyperspectral
│       └── ...           # Many more sensors
│
├── config/               # Configuration files
│   ├── defaults.txt      # Default settings (hierarchical priority)
│   └── defaults/         # Sensor-specific defaults
│
├── data/                 # Data directory (LUTs auto-downloaded)
│   ├── LUT/              # Look-Up Tables
│   ├── Shared/RSR/       # Relative Spectral Response
│   └── ...
│
└── launch_acolite.py     # Entry point (GUI/CLI launcher)
```

### Processing Pipeline

1. **L1R Processing** (`acolite_l1r.py`): Converts raw satellite data to Level-1R TOA reflectance (`rhot_*` datasets)
2. **L2R Processing** (`acolite_l2r.py`): Applies DSF atmospheric correction to produce surface reflectance (`rhos_*`, `rrs_*` datasets)
3. **L2W Processing** (`acolite_l2w.py`): Derives water quality parameters (chlorophyll, turbidity, TSM)

## Configuration

Settings follow hierarchical priority:
1. `config/defaults.txt` (lowest)
2. Sensor-specific defaults in `config/defaults/`
3. User settings file
4. Command-line overrides (highest)

Create a settings file with only the parameters you want to change:

```
## Example settings.txt
output=/path/to/output
l2w_parameters=chl_oc3,t_nechad
rgb_rhot=True
rgb_rhos=True
```

Key settings categories:
- Input/output paths and formats
- Cropping/subsetting (`limit`, `polygon`, `station_lon/lat`)
- Atmospheric correction method (`dsf_aot_estimate`, `dsf_fixed_lut`)
- Output products (`l2w_parameters`, `l2r_export_geotiff`)
- Sensor-specific options (e.g., `s2_target_res`, `viirs_option`)

## Testing

ACOLITE has sensor-specific test files (not a unified test suite):

```bash
# Test S2 SAFE format detection
python -c "from acolite.sentinel2 import safe_test; safe_test.run()"

# Test input file detection
python -c "from acolite.acolite import inputfile_test; inputfile_test.run()"
```

## Key Features

- **Image-based atmospheric correction** - DSF algorithm needs no external inputs
- **Multi-sensor support** - 50+ satellites with automatic bundle detection
- **LUT management** - Auto-download from [acolite_luts](https://github.com/acolite/acolite_luts) repository
- **Ancillary data** - Auto-retrieval from NASA OBPG (requires EarthData account for some data)
- **TACT** - Thermal atmospheric correction for Landsat thermal bands
- **RAdCor** - Physics-based adjacency correction
- **DEM integration** - Automatic Copernicus DEM download and shadow masking

## External Data Requirements

For ancillary data (ozone, wind, pressure) and DEM data:
- EarthData account required: https://urs.earthdata.nasa.gov/users/new
- Configure credentials in `~/.netrc` or `config/credentials.txt`

## References

- Vanhellemont & Ruddick 2018 - DSF algorithm
- Vanhellemont 2019, 2020 - Landsat/Sentinel-2 adaptations
- Castagna & Vanhellemont 2025 - RAdCor adjacency correction
- ACOLITE Forum: https://odnature.naturalsciences.be/remsem/acolite-forum/
