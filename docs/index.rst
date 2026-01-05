ACOLITE Documentation
=====================

ACOLITE is an atmospheric correction system developed by RBINS (Royal Belgian Institute of Natural Sciences) for aquatic applications of satellite remote sensing. It implements the **Dark Spectrum Fitting (DSF)** algorithm for converting Top of Atmosphere (TOA) reflectance to surface reflectance, optimized for coastal and inland water applications.

Key Features
------------

* **Image-based atmospheric correction** - The DSF algorithm requires no external atmospheric inputs
* **Multi-sensor support** - Process data from 50+ satellite sensors with automatic format detection
* **Water quality parameters** - Derive chlorophyll, turbidity, TSM, and other products
* **Flexible output** - NetCDF (primary), GeoTIFF, and PNG map outputs
* **Thermal processing** - TACT module for Landsat thermal band processing
* **Adjacency correction** - RAdCor physics-based correction for terrain effects

Supported Sensors
-----------------

ACOLITE supports a wide range of satellite sensors including:

* **Multispectral**: Landsat 5/7/8/9, Sentinel-2 A/B, Sentinel-3 OLCI, VIIRS, PlanetScope, WorldView, Pleiades
* **Hyperspectral**: PRISMA, DESIS, EnMAP, EMIT, HICO, CHRIS, Hyperion
* **Geostationary**: GOES ABI, Himawari AHI, SEVIRI, GOCI-2

See :doc:`sensors` for a complete list.

Contents
--------

.. toctree::
   :maxdepth: 2
   :caption: Getting Started

   installation
   quickstart

.. toctree::
   :maxdepth: 2
   :caption: User Guide

   user_guide
   settings
   sensors

.. toctree::
   :maxdepth: 2
   :caption: Reference

   api
   parameters

References
----------

The Dark Spectrum Fitting (DSF) algorithm is described in:

* Vanhellemont and Ruddick 2018, `Atmospheric correction of metre-scale optical satellite data for inland and coastal water applications <https://www.sciencedirect.com/science/article/pii/S0034425718303481>`_
* Vanhellemont 2019, `Adaptation of the dark spectrum fitting atmospheric correction for aquatic applications of the Landsat and Sentinel-2 archives <https://doi.org/10.1016/j.rse.2019.03.010>`_

Support
-------

* **Forum**: `ACOLITE Forum <https://odnature.naturalsciences.be/remsem/acolite-forum/>`_
* **GitHub**: `acolite/acolite <https://github.com/acolite/acolite>`_

License
-------

ACOLITE is provided by RBINS as an experimental tool, without explicit or implied warranty. Use of the program is at your own discretion and risk.

Indices and tables
==================

* :ref:`genindex`
* :ref:`modindex`
* :ref:`search`
