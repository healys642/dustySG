# MCMC_Massive_Star_Dust

Markov chain Monte Carlo built for basic dust typing and mass estimation from near-infrared photometry (originally for JWST and HST, but also includes the files needed for use with Spitzer data) of massive stars; works especially well for low effective-temperature supergiants. Estimates account for varying amounts of silicates and carbon, plus a blackbody to model the stellar body and fit the photometry. 


## Quick Start

The simplest way to use `dustySG` is:

```python
import dustySG 
```

<!-- <p align="center">
  <img src="docs/images/SN2017eaw_2_model_fit.png" width="800">
  <br>
  <em>Example output for a Supernova.</em>
</p> -->

## Installation

Install using pip:
```bash
pip install dustySG
```

Or install from source:
```bash
git clone https://github.com/healys642/MCMC_Massive_Star_Dust.git
cd dustysn
pip install -e .
```

## Requirements

* Python 3.7 or later
* Having the ``emcee``, ``corner``, and ``astropy`` packages installed
