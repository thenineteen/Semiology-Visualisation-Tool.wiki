Welcome to the Semiology-Visualisation-Tool wiki!

* read the README
* Don't forget to pull before making changes.


This software preprocesses the Semio2Brain Database spreadsheet which has extracted thousands of patient-level seizure semiology localisation and lateralistion information from published literature, and converts them to a visualisation of the brain regions involved in surgery (epileptogenic zone), sEEG (seizure onset zone) or multimodal concordance (irritative, functional deficit and seizure onset zones). 

In brief, it cleans the DataFrame, pivots occurrences of semiology, allowing for semiology_dictionary taxonomy replacement regex searches (SemioDict YAML), maps the documented localisations to gif parcellations and can scale these mappings using different scalers/transformers. Data can be filtered based on the ground-truth used to label the localisation and lateralisation, Concordance, stereo-EEG/electrical stimulation and Epilepsy-Topology.

The slicer module then takes the output of this module (in the format of gif parcellations and patient numbers/intensities) to allow a 3D visualisation of semiology to complete the Semiology Visualisation Tool. 

## Semiology Descriptions v 1.0.1

[The spreadsheet of semiology descriptions, shown below, can be downloaded from here](https://github.com/thenineteen/Semiology-Visualisation-Tool/blob/master/resources/Semiology%20Descriptions%20v101.xlsx) 
![](https://github.com/thenineteen/Semiology-Visualisation-Tool/blob/master/images/Semiology%20Descriptions%20v101.jpg)

## Branches
* Master branch - for download and use with 3D-Slicer for 3D-visualisations
* Profiling branch - #208 - see the GitHub branch original pull request for details on how to profile
* MegaAnalysis-March2020 branch - original verbose module for development and progress stats prior to integration with 3D Slicer with GUI
  ** (thenineteen jupyter notebook backwards compatibility)
* Mappings-calibration-starting-at-v-1.1.0 - for manual visual calibration of mapping descriptions of brain regions to GIF parcellations

## History Timeline
* Dec 2018 project conception (JD, AM, GR)
* Jan 2019 - Aug 2020 Data collection (GR, AM)
* Aug 2019 first working module using jupyter notebook (AM)
* March/April 2020 first integrated SVT software with 3D slicer (AM, FPG)
* Aug 2020 complete database integrated
* 2021 Bayesian inference (AM)