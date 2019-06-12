## Prepare SNAP products for MintPy

Metadata reference: https://mintpy.readthedocs.io/en/latest/api/attributes/#required_attributes

### From *.hdr file

.hdr file can be read using `readfile.read_envi_hdr()`

+ samples -> WIDTH     
+ lines -> LENGTH, FILE_LENGTH     
+ data type -> DATA_TYPE [optional]    
+ map info -> X/Y_FIRST/STEP/UNIT      

### from *.dim file

+ radar_frequency -> WAVELENGTH     
+ antenna_pointing -> ANTENNA_SIDE [optional]
+ first_line_time, last_line_time -> CENTER_LINE_UTC
+ first/last_near/far_lat/long -> LAT/LON_REF1/2/3/4
+ PASS -> ORBIT_DIRECTION
+ azimuth_looks -> ALOOKS
+ range_looks -> RLOOKS
+ pulse_repetition_frequency -> PRF [optional]
+ slant_range_to_first_pixel -> STARTING_RANGE

+ RANGE_PIXEL_SIZE
+ EARTH_RADIUS
+ HEIGHT
+ PLATFORM
+ AZIMUTH_PIXEL_SIZE [optional]
+ HEADING [optional]

#### Interferogram dependent
+ Perp Baseline -> P_BASELINE_TOP_HDR / P_BASELINE_BOTTOM_HDR
+ DATE12
