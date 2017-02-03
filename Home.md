*** NOTE: This repository and wiki description page are under construction. ***

# Introduction
This github repository provides data and modeling code corresponding to the following paper:

>
>

If you use these materials in your research, please cite the above paper. You might also be interested in other available datasets and modeling code -- see [this](http://kendrickkay.net/socmodel/), [this](http://kendrickkay.net/vtcdata/), and [this](http://crcns.org/data-sets/vc/vim-1/about-vim-1). If you have any questions, contact [Kendrick](mailto:kendrick@post.harvard.edu).

# Basic description

There are two fMRI experiments. The first experiment is the main experiment which involved 9 subjects, a range of stimuli (22 stimuli + 1 blank = 23 conditions), and three different tasks (fixation task, categorization task, and one-back task). The second experiment is an additional experiment which involved 1 subject, a wider range of stimuli (114 stimuli + 1 blank = 115 conditions), and a single task (fixation task). In Experiment 1, each stimuli corresponds to 10 distinct images (e.g. 10 different faces corresponding to the FACE stimulus), whereas in Experiment 2, each stimulus corresponds to a single image.

The data have been pre-processed, including slice time correction, motion correction, and spatial undistortion based on fieldmap measurements. Additionally, the data have been analyzed and denoised using the GLM implemented in [GLMdenoise](http://kendrickkay.net/GLMdenoise/). Finally, beta weights produced by the GLM have been averaged across each region of interest (ROI) (defined using independent localizer data). The resulting ROI-averaged beta weights (in units of percent signal change) are provided in this repository.

# Code dependencies

In order to use the modeling code, it is assumed that the [knkutils](http://github.com/kendrickkay/knkutils/) repository is available on the MATLAB path.

# Files

* README.md - A short text document referring the reader to this wiki.

* experimentN.mat - The stimuli and data from Experiment N.

* experimentN.gif - A sample movie showing what Experiment N actually looked like.

* experimentN.m4v - A sample movie showing what Experiment N actually looked like.

* experimentNstimuli - A folder of image (.png) files showing the stimuli from Experiment N.

* experimentNthumbnails.png - A single image showing thumbnails of all stimuli. Note that for Experiment 1, this shows just the first of the ten images corresponding to each stimulus.





## Contents of experiment1.mat


Contents of the data files

Contents of 'dataset01.mat', 'dataset02.mat', and 'dataset03.mat':

'roivol' is 80 x 80 x 26 with integers between 0 and 14 indicating the ROI assignment. 0 means no ROI assignment.




roilabels - Cell vector indicating ROI names (1 x 8) 
stimlabels - Cell vector indicating stimulus names (1 x 23) 

stimuli - uint8 matrix with the stimuli. The values should be directly interpreted as luminance values (no gamma correction necessary). (500 pixels x 500 pixels x 10 frames x 23 stimuli). 10 frames, how were they trial presented

subjectbeta - single-subject beta weights (9 subjects x 8 ROIs x 23 stimuli x 3 tasks)PSC
subjectbetase - error on subjectbeta
subjectbetaboot - single-subject bootstraps of the beta weights (9 subjects x 8 ROIs x 23 stimuli x 3 tasks x 100 bootstraps)

groupbeta - % 8 ROIs x 23 stimuli x 3 tasks
groupbetase - "
groupbetaboot - % 8 ROIs x 23 stimuli x 3 tasks x 100 bootstraps

grouprt -  1 x 23 stimuli (mean RT across subjects)
grouprtse - % 1 x 23 stimuli (regular old standard error calculation)

subjectrt -  % 9 subjects x 23 stimuli (bootstrapped median RT for a given subject)
subjectrtse - % 9 subjects x 23 stimuli (1/2 of the 68% range)

groupcategoryjudgment - 1 x 23 stimuli with a cell vector of strings and NaN.  'WORD' 'FACE' 'OTHER' NaN
groupcategorypercentage - 1 x 23 stimuli with percentage of time rated (the mean across subjects)




assume linearized. notes on linearizations
-sqrt for eyeballs

stimulus%02d_%02d.png is just a depiction of

NOTICE that the first stimuli is blank stimulus.

NOTE: just LH

don't load in the png, these have been sqrt and stuff

NOTE that RT cat for blank stimuli will have NaNs

caveat to keep in mind: due to limited coverage, we DO NOT have all 9 subjects beyond IPS1 (IPS2/3/4/5, FEF)

    % NOTES:
    % face at 100% contrast is FACE
    % word at 100% contrast is WORD
    % noise at 100% contrast is NOISE
    % face at 0phcoh is already NOISE
    % face at 100phcoh is the same as FACE
    % word at 100phcoh is the same as WORD

% NOTE:
% - funny stat discrepancy!
%   - in original data, bootstrap on the unit lengthed subjects, get md (50) and 1/2 (84-16) as er. then posthoc scale
%   - in the boot approach, bootstrap and do the appropriate scale given what we see, ... then if you calculate error
%     bars, they will reflect this funny gain variabiility

expt2: ,'roilabels','stimlabels','stimuli','subjectbeta','subjectbetase','subjectbetaboot');


# Terms of use

The content provided here is licensed under a Creative Commons Attribution 3.0 Unported License (http://creativecommons.org/licenses/by/3.0/). You are free to share and adapt the content as you please, under the condition that you cite the manuscript described above.