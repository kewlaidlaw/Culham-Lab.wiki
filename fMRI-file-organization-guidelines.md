# fMRI File Organization Guidelines #

To make everyone's lives easier and keep your computer and your brains tidy, the Culham lab uses a specific file structure for organizing data files that come out of fMRI analysis using Brain Voyager. The below is a breakdown of which file types go in which folders. All data analysis should be found within a master Analysis folder, organized for each study (clearly named, and itself included in a reference database with metadata about the study itself). 

Note that this organizational structure is currently only good for one participant; groups of participants will need a slightly different organization, TBD. 

# DICOM #

Folder with raw data, never to be deleted or mucked around with

# Analysis #
Primary folder that holds all analysis data files for a particular study. These are the 'main' files that will be used during analysis, including:
1. .GLM
1. .MDM
1. .PRT
1. .SDM
1. DesignMatrix.txt
1. Anat_blahblah_MNI.vmr (or Anat_blahblah_TRF_MNI.vmr if needed to adjust for head tilt during pre-processing)
1. .VTC (smoothed and unsmoothed)

## Motion Files #

Created folder to store the following file types:
1. .log
1. 3DMC.sdm (note: not all sdm files should be included, only 3D motion correction files)

## Obsolete #

Any files that were created when performing analyses that will not be used moving forward (i.e. PRTs, GLMs). Move, do not delete files.

## Secondary Files #

Created folder to store all files generated during pre-processing that are no longer of particular use in analysis stages. Includes:
1. .AMR
1. .FLT
1. .FMR
1. .STC
1. .POS
1. .TRF
1. .V16
1. .VMR **except** the Anat_blahblah_MNI.vmr (or Anat_blahblah_TRF_MNI.vmr if needed to add additional step when pre-processing to correct for head tilt-related errors) file

## Surfaces #

Created folder to store all files related to surfaces:
1. .SRF
1. .VWP

## Videos #

Any video files that were recorded during data collection





