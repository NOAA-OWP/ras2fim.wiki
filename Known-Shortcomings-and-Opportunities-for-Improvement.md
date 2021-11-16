# Known Shortcomings and Opportunities for Improvement <img src="https://github.com/NOAA-OWP/ras2fim/blob/main/doc/ras2fim_agency_20211018.png" align="right" alt="ras2fim agency" height="80"><br><br>

<img src="https://github.com/NOAA-OWP/ras2fim/blob/main/doc/ras2fim_logo_20211018.png" align="right"
     alt="ras2fim logo" width="160" height="160">

## Known Shortcomings and Opportunities for Improvement
***

### HEC-RAS Model Limitations of RAS2FIM

* RAS2FIM currently assumed that all HEC-RAS model are composed of a single reach and a single river.  It multiple reaches and rivers are in the HEC-RAS geometry file, only the first reach and the first river is evaluated.

* Only steady-state one-dimensional models can be evaluated. Unsteady and 2-dimensional models are not allowed to be used as input to the RAS2FIM workflow.

* Bridges, culverts and in-line structures are allowed in the provided HEC-RAS models.  Storage areas, lateral structures, SA/2D Connections and 2D flow areas are not allowed.
