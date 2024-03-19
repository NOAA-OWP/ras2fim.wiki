# Base Scripts Explanation <img src="https://github.com/NOAA-OWP/ras2fim/blob/main/doc/ras2fim_agency_20211018.png" align="right" alt="ras2fim agency" height="80"><br><br>

<img src="https://github.com/NOAA-OWP/ras2fim/blob/main/doc/ras2fim_logo_20211018.png" align="right"
     alt="ras2fim logo" width="160" height="160">
**Script name:** `ras2fim.py`

RAS2FIM is computed from a base orchestration python script named `ras2fim.py`.  This script kicks off eight (8) steps in a serial process to create the desired RAS2FIM depth grids and rating curves.  An explanation of these scripts is detailed below.  Please note that each of these scripts was written such that it could run in a stand-alone mode.  An overview of the use of each script is provided below.
<p align="center">
<img src="https://private-user-images.githubusercontent.com/23247850/314180684-4ceca0d3-86ca-497d-83d3-9640928e8426.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTA4NzIxODksIm5iZiI6MTcxMDg3MTg4OSwicGF0aCI6Ii8yMzI0Nzg1MC8zMTQxODA2ODQtNGNlY2EwZDMtODZjYS00OTdkLTgzZDMtOTY0MDkyOGU4NDI2LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAzMTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMzE5VDE4MTEyOVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWNkZmNhMWFhODY1MDJhOWNlZWY1ZTAwYWZlMzEyOTAxNGY3ZTYzNmFjNDRmZWFhNGQ1ZmFlZTBiMGU1ZDc0MDgmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.Uxddq-s1TsTfhfdbtEQprilEbsf5t-HXsKY9wAFT51U" alt="workflow" width="700">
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
## #3 - Get Terrain Data for HUC-12 watersheds

For flood inundation mapping, a raster digital elevation model (DEM) is required for the floodplain.  For RAS2FIM, terrain is compiled on a HUC-12 watershed basis.  There are two options.  For each a GeoTIFF named with the HUC-12 number as the file name is created.

### #3a - Web Scrape Terrain Data (USGS 3DEP)
**Script name:** `get_usgs_dem_from_shape`

First, if the user does not specify an input terrain, then bare-earth digital elevation models (DEMs) will be acquired via a request to the [United States Geological Survey (USGS) 3DEP Web coverage service](https://elevation.nationalmap.gov/arcgis/services/3DEPElevation/ImageServer/WCSServer?request=GetCapabilities&service=WCS) for the relevant HUC-12 watersheds within the desired HUC-8 watershed.  The DEMs are returned in the HEC-RAS models' coordinate reference system (CRS).  Vertical data is converted to feet if the user specifies that HEC-RAS models are in English (SI) units.
<p align="center">
<img src="https://user-images.githubusercontent.com/79324516/141381466-1c4b4895-94ee-4fae-9fbe-a81f0ed2493b.png" alt="Step3" width="600">
</p>

Note: **Considerations** `get_usgs_dem_from_shape` :
* Terrain is requested at a 3m resolution in a Web Mercator (EPSG:3857).  Each HUC-12 is converted back the user requested coordinate reference system (CRS).  This conversion will likely generate a different grid resolution for each returned DEM due to the reprojection.
* In some places the USGS Terrain is great and in other areas it isn't.  Check the metadata of the USGS for information regarding the source of the data in the requested area.
* It is possible/likely that the USGS 3DEP terrain was not used to create the HEC-RAS models.  Please consider this when assessing the viability of mapping HEC-RAS models on this terrain.

### #3b - HUC-12 terrains from user supplied terrain
**Script name:** `clip_dem_from_shape`

The user can optionally supply a path to another terrain surface which will be used for the creation of the flood depth grids. Note that this surface is not used to alter or modify the supplied HEC-RAS models. It is only used for flood depth delineation. These surface data need to be in the same coordinate reference system (CRS) as the provided HEC-RAS models. The user supplied terrain can be either a GeoTIFF or Virtual Raster (VRT).

***
## #4 - Convert Terrain GeoTIFF to HEC-RAS Terrains (HDF5)
**Script name:** `convert_tif_to_ras_hdf5`

For the terrain to be used automatically with HEC-RAS, each HUC-12 GeoTIFF will need to be converted to a HEC-RAS compliant HDF5 file.  This script creates the files using a command line interface with the `RasProcess.exe` that is packaged and installed with HEC-RAS.

***
## #5 - Create Depth Grids and Synthetic Rating Curves
**Script names:** `create_fim_rasters` and `worker_fim_rasters`

This is where the bulk of the RAS2FIM workflow is performed.  The provided HEC-RAS models are 'cut' to a spatial limits between cross sections that approximate the conflated limits of the National Water Model reach.  From these cut models, a synthetic rating curve is computed by running multiple flow rates down the river and computing a [reach averaged depth](https://github.com/NOAA-OWP/ras2fim/wiki/Reach-Average-Depth-Primer) for each discharge.  The provided terrain is used in conjunction with RAS Mapper to simulate the model and generate flood depth grids at the prescribed even reach averaged depth increments.

In the conflation output `XXXXXXXX_interim_list_of_streams.csv` in step #2, each feature-id from the National Water Model that conflates to a HEC-RAS model will note the (1) path to the corresponding HEC-RAS model [ras_path], (2) the cross section limits upstream [us_xs] and downstream [ds_xs] and (3) the peak flow rate for all cross sections and the profiles within these cross sections [peak_flow].

For example, feature-id **#6974668** conflates to the **Hunter_Cr** model between cross sections **22805** and **20261** with a peak discharge of **135.29 cms.**

<p align="center">
<img src="https://user-images.githubusercontent.com/79324516/141848797-e99bae4a-fd12-4d41-a898-71ddaf5d9479.png" alt="Step5" width="500">
</p>

A new HEC-RAS model is created for the feature-id that is 'clipped' to the limits determined in the conflation process.  If available, two (2) additional cross sections area added upstream and downstream of the limits.  This is to minimize flood inundation mapping gaps when compositing adjacent reaches' depth grids.

<p align="center">
<img src="https://user-images.githubusercontent.com/79324516/141852305-336c67ae-c3aa-4c98-ae2a-78897fba8dd6.png" alt="Step5_Clip_RAS" width="500">
</p>

A **first pass** steady flow file is created for the new HEC-RAS geometry model.  The `create_fim_rasters` script is hard coded to multiply the provided peak discharge by 1.2 and split that resulting value into value into 75 flow values.  For example, a flow of 135.29 cms is broken into flow values at an interval of 2.16 cms.  A reach averaged depth is simulated for 75 flow values **[2.16 cms, 4.32 cms, 6.48 cms .... 157.68 cms, 159.84 cms, 162.0 cms]**

For each of these flow values, a reach average depth is calculated and a 'first-pass synthetic rating curve' is determined.  From the first-pass rating curve, flows are interpolated at points where it is assumed that the HEC-RAS model will compute flood depths at the desired depth intervals.  For RAS2FIM flood depth grids are evaluated at **every 0.2 meters (metric) or 0.5 feet (SI).**

<p align="center">
<img src="https://user-images.githubusercontent.com/79324516/141853771-8a2f0397-20cb-4cc8-954a-a617a7603f45.png" alt="Step5_Flows" width="1200">
</p>

From these interpolated values, a revised flow file is created and HEC-RAS is recomputed.  For this second pass, a RAS Mapper files is written that requests that a flood inundation grid be generated for each depth interval.  Note that for all HEC-RAS simulations, flow rates are constant down the reach.  All flow is assumed to be sub-critical and downstream energy is set at 'normal depth' with a slope of 0.5%.

<p align="center">
<img src="https://user-images.githubusercontent.com/79324516/141857158-48a0d9c4-9333-4365-be64-0170bcedeeca.png" alt="Step5_DepthGrids" width="1200">
</p>

<p align="center">
<img src="https://user-images.githubusercontent.com/79324516/141857669-dd7616e6-43a0-424b-8013-c97b4735b2f6.png" alt="Step5_DepthGrids" width="1200">
</p>

***
## #6 - Simplify FIM Rasters
**Script names:** `simplify_fim_rasters`

The flood depth raster files that are generated by RAS Mapper are typically large files where each grid is stored as a 32 bit float value.  Additionally, each grid has the same footprint as the underlying terrain (HUC-12 watershed in RAS2FIM).  RAS2FIM can generate thousands of depth grids for a HUC-8 watershed.  To reduce the size of these grids, this script converts each flood inundation raster to a format prescribed in the [Interagency Flood Risk Management Flood Decision Support Toolbox (InFRM FDST) guidance](https://webapps.usgs.gov/infrm/pubs/FDST%20Map%20Submission%20Guidelines%20_vDec20.pdf).

Per InFRM guidance converted grids:
* Re-projected to WGS84 Web Mercator (Auxiliary Sphere) - EPSG 3857
* Resampled to 3-meter cell size
* Converted to 16 bit unsigned integers (UInt16)
* Null value set to 65535

To convert to 16 bit unsigned integers, **all final grids report either decimeters of depth (metric) or 1/10th of foot (SI)**.  For example, a value of 52 in the converted grid would translate to 5.2 meters (metric) or 5.2 feet (SI) of flooded depth.

The InFRM naming scheme is XXXXXXXX_YYY.tif where the XXXXXXXXX = feature-id and YYY = reach average depth.  **6947668-22.tif** is on feature-id 6947668 with a reach average depth of 2.2 meters.

***
## #7 - Calculate Terrain Statistics
**Script names:** `calculate_all_terrain_stats`

RAS Mapper will delineate on any terrain that is provided.  It makes no determination that the terrain of which the delineation is performed matches the cross section vertical point data.  It is possible that the terrain that is harvested in step #3 from the USGS 3DEP does not match or have the same accuracy as the terrain used to create the provided HEC-RAS models.  This script makes a calculation on each 'clipped' (step #5) HEC-RAS model and determines the vertical difference between the terrain and the model. 

After the completion of the RAS2FIM workflow, it is advised that a maximum threshold for the median, mean and the standard deviation of the vertical error be evaluated on each run.  If the error is too great, then it further advised that the flood inundation rasters be disregarded.  If this is the case, it would be a good idea to locate an better alternative terrain source that more closely matches the provided HEC-RAS geometry.

This script creates a point at every station-elevation pair along every cross section in a HEC-RAS model.  At each point, the elevation in the model is compared to the elevation of the terrain digital elevation model (DEM).  The difference in these points is aggregate on a 'per model' basis and statistics are reported for each model.

<p align="center">
<img src="https://user-images.githubusercontent.com/79324516/141888672-1961a18c-1995-4688-93f2-2bcb915377a2.png" alt="Step5_DepthGrids" width="1000">
</p>
