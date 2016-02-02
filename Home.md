# Automated fiber quantification (AFQ)

AFQ is designed to automatically identify major fiber tracts and quantify tissue properties along their trajectories.  The result is a "Tract Profile" of MRI parameters that can be used to study white matter tissue properties in healthy brains or quantify abnormalities in diseased brains.  In the future we hope to be able to automatically identify abnormalities in an individual and quantify that individual's risk for various functional consequences. AFQ is based on the main mrDiffusion software package but hopefully at some point will be written as a standalone routine. The software is described in:

Yeatman JD, Dougherty RF, Myall NJ, Wandell BA, Feldman HM (2012) Tract Profiles of White Matter Properties:
Automating Fiber-Tract Quantification.  PLoS ONE 7(11): e49790. doi:10.1371/journal.pone.0049790 

The main steps in the AFQ analysis pipeline are briefly described below and each one is linked to a detailed description of the function. AFQ requires that the data be [preprocessed in mrDiffusion with dtiInit](https://github.com/vistalab/vistasoft/blob/master/mrDiffusion/dtiInit/dtiInit.m) to create a dt6.mat file (or processed in another software program and imported into mrDiffusion format). [AFQ_run](https://github.com/yeatmanlab/AFQ/blob/master/functions/AFQ_run.m) is the main routine that will analyze data for a group of subjects. This function runs the full automated pipeline and is extensively documented. The example given in [help AFQ_run](https://github.com/yeatmanlab/AFQ/blob/master/functions/AFQ_run.m) will analyze an example data set that is included in the repository and take this data through the whole pipeline.  For an example of how to analyze a single subject you can also see [AFQ_example.m](https://github.com/yeatmanlab/AFQ/blob/master/tutorials/AFQ_example.m).

Inputs into [AFQ_run](https://github.com/yeatmanlab/AFQ/blob/master/functions/AFQ_run.m) are a cell array of paths to subject's DTI data and, if there are two groups of subjects, a binary vector of 0s and 1s identifying subjects as patients (1) or controls (0).  If two groups are provided AFQ_run will output plots of the normal range of the desired diffusion measurement (FA, RD etc.) along each of 20 major fiber tracts.  Each subject that is outside this normal range on a given tract will be flagged and plotted with respect to the controls. It will also automatically perform group comparisons for each Tract Profile and plot out the results.  If only one group of subjects is provided then the segmented fiber groups and Tract Profiles will be returned.

![Tract Profiles](https://github.com/yeatmanlab/AFQ/blob/master/tutorials/images/TractProfiles.jpg)


## Download AFQ

To run AFQ you must download [AFQ](https://github.com/yeatmanlab/AFQ), [vistasoft](https://github.com/vistalab/vistasoft), and [spm5 or spm8](http://www.fil.ion.ucl.ac.uk/spm/software/) and add them to your [MATLAB search path](http://www.mathworks.com/help/matlab/matlab_env/what-is-the-matlab-search-path.html?refresh=true), preferably by creating a startup.m file. There are several options for downloading the software off of the [Yeatman Lab github site](https://github.com/yeatmanlab/AFQ). [v1.2 is the current stable release](https://github.com/yeatmanlab/AFQ/releases/tag/v1.2). 

Another (highly recommended) option is to [clone](http://gitref.org/creating/) AFQ using [git](http://git-scm.com/). Git can easily be [installed](http://git-scm.com/downloads) on macs or windows and is already installed on most linux releases. The benefit to using git is that you can track changes to the AFQ software and make sure you are working with the most up to date version. To get AFQ with git open your terminal window, then type:
    git clone https://github.com/jyeatman/AFQ.git
This will download the current version of the repository. To switch to the most recent stable release (v0.1), change into the AFQ directory and use the '''checkout''' command:
   git checkout v0.1
Each time there is a new stable release I will tag it in the repository.  To list all the tags use the '''tag''' command
   git tag -l
To update the AFQ software, change into the AFQ directory and type:
   git pull
I'm am constantly adding more function to improve the AFQ software.  I do not necessarily commit these changes to master branch on github because I do not want to change functionality for current users. I use a separate development branch (called "devo") for ongoing software development and maintain the "master" branch as a stable release. You can switch from: the "master" branch and the "devo" branch by typing
   git checkout --track origin/devo
This command will tell git to switch over to the "devo" branch so whenever you update the software with '''git pull''', git will pull any changes that I have made to the development branch. You can now switch back and forth between the branches by typing either:
  git checkout master
  git checkout devo
And you can check which branch you are running by typing:
  git branch
For more information on how branches work see the [http://git-scm.com/book/ch3-5.html git help page for remote branches.]

## AFQ Tutorials

I am working on writing a set of matlab tutorials demonstrating the different features of AFQ.  They will be posted as they are written.

'''1.''' To run the full AFQ pipeline on one or 2 groups of subjects see '''[http://www.stanford.edu/~jyeatman/AFQ/doc/functions/AFQ_run.html help AFQ_run]'''

'''2.''' For an example of how to track, segment, clean, analyze and visualize fiber groups in an individual subject see '''[http://www.stanford.edu/~jyeatman/AFQ/example/AFQ_example.html AFQ_example]'''

'''3''' Statistical tests can be rendered on a fiber groups Tract Profile. For an example of how to do an independent samples T-test and visualize the T statistics along the Tract Profiles see '''[http://white.stanford.edu/~jyeatman/AFQ_example_GroupComparison.html AFQ_example_GroupComparison]'''

'''4''' [http://www.stanford.edu/~jyeatman/AFQ/doc/index.html Here is a complete list of AFQ functions]

## AFQ Options

There are a number of options that can be changed in AFQ (however the defaults are most likely fine).  All the options for running AFQ are saved in the afq structure that is created with AFQ_Create. To change any of the options define the parameter to be changed and the value that it should be changed to using AFQ_Create.  All the parameters are described in AFQ_Create. In a matlab command window type
   edit AFQ_Create

## 3D Visualization

AFQ contains a number of functions for rendering meshses of fiber tracts and cortical surfaces.  The below video was created using the code in the [http://www.stanford.edu/~jyeatman/AFQ/example/CortexAndFibersMovie.html CortexAndFibersMovie.m] tutorial which is included in the AFQ software release.

![3D Rotating Brain](http://www.jasonyeatman.com/wp-content/uploads/FibersMovie_3Dvis.gif)

AFQ contains a number of tools to visualize data on a mesh of the cortical surface. See the page of [[AFQ Cortical Meshes]] for some examples of the tools.

##AFQ Pipeline

'''AFQ_run'''

Run the full AFQ analysis pipeline on a group of subjects. The following sections describe the AFQ pipeline.  An example of how to use AFQ can be found [http://www.stanford.edu/~jyeatman/AFQ/example/AFQ_example.html here]

'''1. AFQ_WholebrainTractography'''

Perform whole brain tractography for a subject.  All fibers will be tracked from a white matter mask using deterministic tractography (STT)

'''2. AFQ_SegmentFiberGroups'''

This function will segment a whole brain fiber group into the 20 fascicles that are defined in the Wakana et al. (2007) white matter atlas.  Candidate fibers for each fascicle are defined with an automated 2 ROI approach.  Then fiber tracts are refined by comparing each fiber within the fascicle to a probabilistic fiber tract atlas.

'''3. AFQ_removeFiberOutliers'''

This function will clean stray fibers that deviate substantially from the core of a fiber group.  It does this by representing a fiber group as a 3-D gaussian and removing fibers that deviate substantially from the fiber group center.

'''4. AFQ_ComputeTractProperties'''

Define the core of the tract and calculate diffusion measurements along the trajectory of the fiber group weighting each fibers contribution to the measurement based on its distance from the tract core

'''4. AFQ_ComputeNorms'''

Compute norms for each tract based on the control group.

'''5. AFQ_ComparePatientsToNorms'''

Compare each patient to the norms and identify ones that deviate from the standardized Tract Profiles

'''6. AFQ_plot'''

Visualize the results. This contains a variety of functions for plotting either groups or individual subjects.

'''7. AFQ_RenderFibers'''

Render a fiber group and Tract Profile in 3-D.

'''8. AFQ_exportData'''

Export all the tract profiles as a .csv file that can be read into MS Excel or SPSS

==User Notes==

Discussion ongoing in the [https://groups.google.com/forum/?fromgroups#!forum/automated-fiber-quantification-afq AFQ Google Group]

1. Function for coregistering Tract Profiles is in development but has not been fully tested yet

2. Making Tract Profiles for the full tract is not yet recommended. To do this Tract Profiles need to be coregistered across subjects and some subjects tracts must be flipped to make sure that their start and endpoints are consistent.  This will be implemented soon.

3. Tract volume calculations are currently being done based on the covariance matrix at each point. This method is noisy and will be improved in subsequent releases.
