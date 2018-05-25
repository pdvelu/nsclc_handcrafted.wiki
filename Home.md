Welcome to the nsclc_handcrafted wiki!

## Project Overview
### Introduction

### Main goals
_Determine histomorphometric features associated with different molecular subtypes._
_Determine TIL interactions within different molecular subtypes._
_Determine if these features can also predict survival._
_Correlate strength of molecular subtype prediction with variant allele frequency._

## Analysis Pipeline
### Pre-processing
_Region of interest (ROI) annotation._  
Annotation is performed using ASAP 1.6 (currently only runs on Windows). Three ROIs representing the heterogeneity of the tumor are chosen of size ~1mm.
- [ ] EGFR
- [x] KRAS
- [ ] WT

_Region of interest (ROI) extraction._
Extraction of the ROI can be performed as tiles alone, or "stitched" back together into the original ROI.
Additional parameters include magnification (original, output) and tile size.

