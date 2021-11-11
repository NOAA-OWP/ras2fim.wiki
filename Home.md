# About RAS2FIM <img src="https://github.com/NOAA-OWP/ras2fim/blob/main/doc/ras2fim_agency_20211018.png" align="right" alt="ras2fim agency" height="80"><br><br>

<img src="https://github.com/NOAA-OWP/ras2fim/blob/main/doc/ras2fim_logo_20211018.png" align="right"
     alt="ras2fim logo" width="160" height="160">
RAS2FIM is a software repository designed to generate _**Flood Inundation Mapping (FIM)**_ geospatial grids from one-dimensional Hydrologic Engineering Center - _**River Analysis System**_ (HEC-_**RAS**_) flood simulation models.   

RAS2FIM was created using open-source tools and is written in Python.  It is maintained by a small team of at the NOAA National Water Center, but all are welcome to collaborate.  RAS2FIM combines the uses of programmatic geospatial tools with the HEC-RAS API to create flood inundation raster stacks keyed to the [National Water Model](https://water.noaa.gov/about/nwm) hydrofabric.  This workflow was created so that these grids can be referenced to historical, current and forecasted stream flow rates for flood mapping services.

The repository is currently undergoing a significant documentation phase. Please refer to the [CHANGELOG](https://github.com/NOAA-OWP/ras2fim/blob/dev/docs/CHANGELOG.md) for the latest updates. Check out the RAS2FIM [Quick Facts](https://github.com/NOAA-OWP/ras2fim/wiki/RAS2FIM-Quick-Facts) or the [Known Issues and Opportunities for Improvement](https://github.com/NOAA-OWP/ras2fim/wiki/Known-Shortcomings-and-Opportunities-for-Improvement) pages. Check out the [README](https://github.com/NOAA-OWP/ras2fim/blob/dev/README.md) for information on getting started and to see scientific credits and references.
***
## Quick Overview

From the user supplied HEC-RAS models, RAS2FIM utilizes HEC-RAS in a one-dimensional steady-state hydraulic analysis to determine a 'reach averaged' depth.  A reach averaged depth is determined for multiple flow rates which are used to create a 'synthetic rating curve'.  For each reach in the National Water Model where a provided HEC-RAS model conflates, a synthetic rating curve is stored to determine what flood map should be used at a given flow rate.

At even average depth intervals, flood inundation depth grids are computed against either (1) user supplied terrain data or (2) terrain served by the [USGS 3DEP service](https://www.usgs.gov/core-science-systems/ngp/3dep/about-3dep-products-services?qt-science_support_page_related_con=0#qt-science_support_page_related_con).

Using HEC-RAS Mapper in an automated fashion, multiple flood depth grids for a subject National Water Model reach (`feature-id`).  These grids are converted to an [Interagency Flood Risk Management (InFRM)](https://webapps.usgs.gov/infrm/) compliant structure.

<p align="center">
<img src="https://github.com/NOAA-OWP/ras2fim/blob/main/doc/ras2fim_sample_output.png" alt="ras2fim sample" width="850">
</p>


*** 

## Input Data

<p align="center">
<img src="https://github.com/NOAA-OWP/ras2fim/blob/main/doc/ras2fim_overview.png" alt="ras2fim workflow" width="850">
</p>

### HEC-RAS Files
For RAS2FIM, a user will need to supply geospatial one-dimensional HEC-RAS models for rivers.  This can be a single river or several models similar to those published as [Base Level Engineering](https://webapps.usgs.gov/infrm/estbfe/).  

All models must be:
* On the same geographic projection (example: EPSG:2277)
* Be contained within the same HUC-8 watershed (example: 12090301)

### National Datasets
In addition to the HEC-RAS models, there are a few additional Input Data sets.  There are discussed in the [Input Data Dictionary](https://github.com/NOAA-OWP/ras2fim/wiki/Input-Data-Dictionary)

**Location:**
`s3://noaa-nws-owp-fim/ras2fim/national-datasets`

The needed input are in a requestor-pays Amazon Web Service s3 bucket.  [AWS CLI tools](https://aws.amazon.com/cli/) will be necessary to obtain.

**Files:**
* `nwm_flows.gpkg`: NWM v2.1 flowlines, converted to geopackage.
* `WBD_National.gpkg`: Watershed Boundary Dataset, converted to a geopackage.
* `nwm_wbd_lookup.nc`: NetCDF file that contains a lookup between the Watershed Boundary Dataset and National Water Model flowlines.

### Terrain
If the user does not specify an input terrain, then bare-earth digital elevation models (DEMs) will be acquired via a request to the United States Geological Survey (USGS) 3DEP Web coverage service for the relevant HUC-12 watersheds within the desired HUC-8 watershed.

The user can optionally supply a path to another terrain surface which will be used for the creation of the flood depth grids.  Note that this surface is not used to alter or modify the supplied HEC-RAS models.  It is only used for flood depth delineation. These surface data need to be in the same coordinate reference system (CRS) as the provided HEC-RAS models.  The user supplied terrain can be either a GeoTIFF or Virtual Raster (VRT).
***
## Script Functions
Development initially started in 2019 with the [Center for Water and the Environment of the University of Texas](https://cwe.engr.utexas.edu/) by [Andy Carter](https://www.linkedin.com/in/andycarterpe/) under the guidance of [Dr. David Maidment](https://www.caee.utexas.edu/prof/maidment/CAEE/maidment.htm).  In 2021, the code base was refined through the [NOAA National Water Center](https://water.noaa.gov/about/nwc) by the Flood Inundation Mapping team.  The first public release was 7 Nov 2021.
***
## Development History
Development initially started in 2019 with the [Center for Water and the Environment of the University of Texas](https://cwe.engr.utexas.edu/) by [Andy Carter](https://www.linkedin.com/in/andycarterpe/) under the guidance of [Dr. David Maidment](https://www.caee.utexas.edu/prof/maidment/CAEE/maidment.htm).  In 2021, the code base was refined through the [NOAA National Water Center](https://water.noaa.gov/about/nwc) by the Flood Inundation Mapping team.  The first public release was 7 Nov 2021.