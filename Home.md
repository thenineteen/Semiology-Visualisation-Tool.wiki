Welcome to the Semiology-Visualisation-Tool wiki!

* read the README
* Don't forget to pull before making changes.


This module pre-processes the Mega_Analysis spreadsheet which has extracted thousands of patient-level semiology localisation information from published literature. In brief, it cleans the DataFrame, pivots occurences of semiology, allowing for semiology_dictionary ontology replacement regex searches, maps the documented localisations to gif parcellations and can scale these mappings using different scalers/transformers. data can be filtered based on the ground-truth used to label the localisation and lateralisation, Concordance, stereo-EEG/electrical stimulation and Epilepsy-Topology.

The [slicer module](https://github.com/fepegar/EpilepsySemiology) then takes the output of this module (in the format of gif parcellations and patient numbers/intensities) to allow a 3D visualisation of semiology to complete the Semiology Visualisation Tool. This was later merged into this repository. 



## Branches
* Master branch - to be used with slicer module for 3D visualisation
  ** (merged from separate repo (https://github.com/fepegar/EpilepsySemiology))
* MegaAnalysis-March2020 branch - original verbose module for development and progress stats 
  ** (thenineteen jupyter backwards compatibility)
* other branch brief descriptions for developers: