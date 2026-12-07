# dustySG

Markov chain Monte Carlo built for basic dust typing and mass estimation from near-infrared photometry (originally for JWST and HST, but also includes the files needed for use with Spitzer data) of massive stars; works especially well for low effective-temperature supergiants. Estimates account for varying amounts of silicates and carbon, plus a blackbody to model the stellar body and fit the photometry. 

Code for this work was inspired by that done by Sebastian Gomez with dustysn, though built for quick typing of SGs and includes a baseline fit for the stellar body and then additional adjustments to account for an onion-like dust composition reflective of the internal stellar dynamics and its variable mass loss history. 

While similar code exists, it is generally built for spectra or higher-certainty characteristic matching and, as a result, requires comprehensive coverage of the object and significant computational resources. This code is built for speed and to take advantage of the current and future landscape of space-based IR data, e.g., Roman and Rubin. 

This work was built with the aid of STScI's transient group and the SNEWS collaboration, and to aid AAVSO's mission to focus on SGs within the Milky Way and prepare for the next galactic supernovae. The code has been expanded for broader use and to provide easy access to resources for astronomers with a wide range of skills and expertise. 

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
git clone https://github.com/healys642/dustySG.git
cd dustysn
pip install -e .
```

## Requirements

* Python 3.7 or later
* Having the ``emcee``, ``corner``, and ``astropy`` packages installed
