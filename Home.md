*** NOTE: This repository and wiki description page are under construction. ***

# Introduction
This github repository provides data and modeling code described in the following paper:

>
>

If you use these materials in your research, please cite the above paper. You might also be interested in other available datasets and modeling code -- see http://kendrickkay.net/socmodel/ and http://kendrickkay.net/vtcdata/.

# Basic description

There are two fMRI experiments. The first experiment is the main experiment collected in 9 subjects in which a range of stimuli (22 stimuli + 1 blank = 23 conditions) and three different tasks (fixation, categorization, one-back tasks). The second experiment is an additional experiment collected in 1 subject using a wider range of stimuli (114 stimuli + 1 blank = 115 conditions). The data have been pre-processed, including slice time correction, motion correction, and spatial undistortion based on fieldmap measurements. Additionally, the data have been analyzed and denoised using the GLM implemented in GLMdenoise. This prepares the data in the format of beta weights (in units of percent signal change) for further analysis. Independent localizer data were used to define regions of interest (ROIs).

# Code dependencies

For the modeling code, it is assumed that the knkutils repository (http://github.com/kendrickkay/knkutils/) is available on the MATLAB path.

# Files

* experimentN.m4v - A sample movie showing what Experiment N actually looked like.

* experimentN.mat - Stimuli and data for Experiment N.

* experimentNstimuli - Image (.png) files showing the stimuli from Experiment 1.

* salop;;;;;;;;;;;;;;experimentNthumbnails.png - A single image showing thumbnails of all stimuli. For Experiment 1, this just shows the first of the ten frames corresponding to each stimulus.

