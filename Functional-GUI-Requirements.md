# Initial Ideas 

* 2D world map with product footprints overlayed on hi-res land-cover surface, 3D would be nice

# Input and Output Files
* Dedop processor shall only accept Sentinel-3 L1A as input files. L1A files contain geo-located bursts with all calibrations applied.

* Dedop processor shall generate Sentinel-3 L1B and (optional) Sentinel-3 L1B-S. L1B files contain geo-located and fully calibrated multi-looked SAR power echoes. L1B-S files (which is an intermediate product) contain fully SAR-processed and calibrated SAR echoes, arranged in stacks prior to multi-looking.

The format of these files is netCDF and is specified in the document "Product Data Format Specification - SRAL/MWR Level 1 & 2 Instrument Products", issue 2.0.

Other auxiliary input files are:
* Characterisation file (CHD): containing parameters related with the instrument.
* Configuration file (CNF): containing parameters that modify the processing, such as switches.
* Constants file (CST): containing basic constants.

* Dedop processor shall use CHD, CNF and CST files.
