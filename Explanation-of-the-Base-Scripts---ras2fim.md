# Base Script Explanation <img src="https://github.com/NOAA-OWP/ras2fim/blob/main/doc/ras2fim_agency_20211018.png" align="right" alt="ras2fim agency" height="80"><br><br>

<img src="https://github.com/NOAA-OWP/ras2fim/blob/main/doc/ras2fim_logo_20211018.png" align="right"
     alt="ras2fim logo" width="160" height="160">
RAS2FIM is computed from a base orchestration python script named `ras2fim.py`.  This script kicks off seven (7) steps in a serial process to create the desired RAS2FIM depth grids and rating curves.  As explanation of the logic of theses scripts is detailed below.  Please note that each of these scripts was written such that it could run in a stand-alone mode.  