# Base Scripts Explanation <img src="https://github.com/NOAA-OWP/ras2fim/blob/main/doc/ras2fim_agency_20211018.png" align="right" alt="ras2fim agency" height="80"><br><br>

<img src="https://github.com/NOAA-OWP/ras2fim/blob/main/doc/ras2fim_logo_20211018.png" align="right"
     alt="ras2fim logo" width="160" height="160">
**Script name:** `ras2fim.py`

RAS2FIM is computed from a base orchestration python script named `ras2fim.py`.  This script kicks off seven (7) steps in a serial process to create the desired RAS2FIM depth grids and rating curves.  An explanation of theses scripts is detailed below.  Please note that each of these scripts was written such that it could run in a stand-alone mode.  An overview of the use of each script is provided below.
<p align="center">
<img src="https://user-images.githubusercontent.com/79324516/141365984-79551d52-22d1-4803-af0a-9bcaa1b21201.png" alt="workflow" width="600">
</p>

***
## #1 - Create Shapes From HEC-RAS 
**Script name:** `create_shapes_from_hecras.py`

The user provides a path to a directory containing HEC-RAS files.  This routine walks the directory and finds all the HEC-RAS projects (prj).  It determines the geometry that is set in the active HEC-RAS plan of each project.  If a corresponding HEC-RAS Hierarchical Data Format (g01.hdf) of the geometry does not exist, the script will compute the active HEC-RAS plan so that one is generated.  After running all the models, stream centerlines and cross section vector geometry and attribute data is read from the HDF files.  These data are merged into two shapefiles.  `stream_LN_from_ras.shp` and `cross_section_LN_from_ras.shp`

<p align="center">
<img src="https://user-images.githubusercontent.com/79324516/141369906-4e078a41-027b-4997-b35c-22e28c24ed92.png" alt="Step1" width="700">
</p>

Note: **Considerations** `create_shapes_from_hecras.py` :
* All models must be on the same coordinate reference system (CRS)
* If a HEC-RAS model has multiple reaches and rivers - only the first reach/river is extracted
***
## #2 - Conflate HEC-RAS Rivers to National Water Model Streams
**Script name:** `conflate_hecras_to_nwm.py`

The [National Water Model](https://water.noaa.gov/about/nwm) defines rivers and streams within the contiguous United States (CONUS) through the assignment of a unique numeric code known as a `feature-id`.  Within CONUS there are currently approximately 2.7 million stream-reaches defined.  The National Water model configurations calculates stream flows for each of these reaches.

This script determines what portion of the user provided HEC-RAS models best represents each of the National Water Model streams within the subject HUC-8 watershed.  This is determined by:
1. Clipping the National Water Model (NWM) streams to the subject HUC-8 watershed boundary
2. Setting and attributing points on clipped NWM streams at a regular interval (default = 150 feet)
3. Read the stream centerline shapefile for all the HEC-RAS models.
4. Buffer the HEC-RAS stream centerline (default = 600 ft) and delete NWM stream points that are not within this buffer
5. Snap the remaining points to the HEC-RAS lines and retain NWM feature-id attributes.
6. Rank and determine HEC-RAS model with the most snapped feature-id points
7. Determine the starting and ending HEC-RAS cross section for the most popular HEC-RAS model for each feature-id
8. Create a CSV lookup `XXXXXXXX_stream_qc.csv` where XXXXXXXX is the HUC-8.  Contains feature-id, HEC-RAS path, cross section station limits and peak flow rate from the HEC-RAS model

<p align="center">
<img src="https://user-images.githubusercontent.com/79324516/141377502-0efeae97-256c-499c-b31f-aa862f78cb99.png" alt="Step2" width="700">
</p>

Note: **Considerations** `conflate_hecras_to_nwm.py` :
* Conflation may return the wrong HEC-RAS model.  Check the `XXXXXXXX_interim_list_of_streams.csv` for matches with low counts of snapped points
* Two HEC-RAS models may 'split' a feature-id.  The most popular wins, however a portion of each HEC-RAS model maybe more correct.  RAS2FIM simply picks the most popular and ignores the other.
* Confluences are the most likely area for a false snap.
***
## #3 - Get Terrain Data for HUC_12

### #3a - Web Scrape Terrain Data (USGS 3DEP)
**Script name:** `get_usgs_dem_from_shape`

### #3b - HUC-12 terrains from user supplied terrain
**Script name:** `clip_dem_from_shape`