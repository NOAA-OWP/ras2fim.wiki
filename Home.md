# About RAS2FIM <img src="https://github.com/NOAA-OWP/ras2fim/blob/main/doc/ras2fim_agency_20211018.png" align="right" alt="ras2fim agency" height="80"><br><br>

<img src="https://github.com/NOAA-OWP/ras2fim/blob/main/doc/ras2fim_logo_20211018.png" align="right"
     alt="ras2fim logo" width="160" height="160">
RAS2FIM is a software repository designed to generate _**Flood Inundation Mapping (FIM)**_ geospatial grids from one-dimensional Hydrologic Engineering Center - _**River Analysis System**_ (HEC-_**RAS**_) flood simulation models.   

RAS2FIM was created using open-source tools and is written in Python.  It is maintained by a small team of at the NOAA National Water Center, but all are welcome to collaborate.  RAS2FIM combines the uses of programmatic geospatial tools with the HEC-RAS API to create flood inundation raster stacks keyed to the [National Water Model](https://water.noaa.gov/about/nwm) hydrofabric.  This workflow was created so that these grids can be referenced to historical, current and forecasted stream flow rates for flood mapping services.

The repository is currently undergoing a significant documentation phase. Please refer to the [CHANGELOG](https://github.com/NOAA-OWP/ras2fim/blob/dev/docs/CHANGELOG.md) for the latest updates. Check out the RAS2FIM [Quick Facts](https://github.com/NOAA-OWP/ras2fim/wiki/RAS2FIM-Quick-Facts) or the [Known Issues and Opportunities for Improvement](https://github.com/NOAA-OWP/ras2fim/wiki/Known-Shortcomings-and-Opportunities-for-Improvement) pages. Check out the [README](https://github.com/NOAA-OWP/ras2fim/blob/dev/README.md) for information on getting started and to see scientific credits and references.

### Quick Overview

For RAS2FIM, a user will need to supply geospatial one-dimensional HEC-RAS models for rivers.  This can be a single river or several models similar to those published as [Base Level Engineering](https://webapps.usgs.gov/infrm/estbfe/).  

All models must be:
* On the same geographic projection (example: EPSG:2277)
* Be contained within the same HUC-8 watershed (example: 12090301)
<br><br>
<img src="https://github.com/NOAA-OWP/ras2fim/blob/main/doc/ras2fim_overview.png" alt="ras2fim workflow" width="884" height="481">
<br>


![](https://github.com/NOAA-OWP/ras2fim/blob/main/doc/ras2fim_sample_output.png)

### Development History
Development initially started in 2019 with the [Center for Water and the Environment of the University of Texas](https://cwe.engr.utexas.edu/) by [Andy Carter](https://www.linkedin.com/in/andycarterpe/) under the guidance of [Dr. David Maidment](https://www.caee.utexas.edu/prof/maidment/CAEE/maidment.htm).  In 2021, the code base was refined through the [NOAA National Water Center](https://water.noaa.gov/about/nwc) by the Flood Inundation Mapping team.  The first public release was 7 Nov 2021.