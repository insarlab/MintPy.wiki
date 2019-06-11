## Prepare SNAP products for MintPy

Metadata reference: https://mintpy.readthedocs.io/en/latest/api/attributes/#required_attributes

### From *.hdr file

.hdf file can be read using `readfile.read_envi_hdr()`

samples -> WIDTH     
lines -> LENGTH, FILE_LENGTH     
data type -> DATA_TYPE [optional]    
map info -> X/Y_FIRST/STEP/UNIT      
