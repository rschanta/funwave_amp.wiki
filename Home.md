# FUNWAVE_AMP

## Introduction
The `funwave_amp` module originates from a pre-processing and post-processing pipeline I developed for my master's thesis at the University of Delaware to run large (10000+) ensembles of the FUNWAVE-TVD numerical model for the purposes of sensitivity analysis and training data generation. This pipeline architecture grew over time to include more and more FUNWAVE-TVD features under a consistent framework, making it easier to investigate a wide variety of model capabilities. At the present, key current capabilities include:

- The automated generation of input files (including `input.txt`, `DEPTH_FILE`, etc.) to the FUNWAVE-TVD model, given ranges of input parameters and user-defined preprocessing code defining variable relationships and constraints.
- The automated "condensing" of raw output files into xarray's stored as NetCDFs such that all output variables lie along a grid defined in the same file, along with its metadata. User-defined input wave spectra, friction arrays, and breakwater arrays also live in the same file.
- The automated "condensing" of station file outputs into one xarray per simulation stored as NetCDFs, such that output variables lie on the grid of stations in the same file, along with metadata.

## The Generation Pipeline




