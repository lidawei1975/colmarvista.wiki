Welcome to the COLMARvista wiki page.

## Instructions
1. [Save and load of current workspace.](Save-and-load)
2. [How to upload and view 2D NMR spectra.](How-to-view-2D-NMR-spectra)
3. [How to run peak picking (or loading) and peak fitting.](Running-Deep-Picker-and-Peak-Fitting)
4. [How to process Bruker time domain data.](Processing-Bruker-Data)
5. [How to run manual phase correction.](Manual-phase-correction)
6. [Pseudo-3D workflow.](Pseudo‐3D-Data-Processing)

## Instructions for COLMARvista 1D (colmarvista/index_1d.html)
1. [Save and load of current workspace.](Save-and-load-1D)
2. [How to upload and view 1D NMR spectra.](How-to-view-NMR-spectra-1D)
3. [How to run peak picking and peak fitting.](Running-Deep-Picker-and-Peak-Fitting-1D)
4. [How to process Bruker time domain data.](Processing-Bruker-Data-1D)
5. [How to run manual phase correction.](Manual-phase-correction-for-1D)

## Known Limitations
1. COLMARvista has an inherent total file size limit of 4GB. It may fail if your spectral file is too large or if your pseudo-3D experiments contain too many planes.
2. Pseudo-3D time-domain data processing does not function if the experiment is incomplete (i.e., the actual number of traces along the indirect dimension is less than the planned number).
3. COLMARvista 1D generally doesn't have out of memory problem. 
4. NUS reconstruction is limited to 2D only at this moment. 