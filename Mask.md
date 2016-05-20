Mask file is used in PySAR for DEM error estimation, phase ramp estimation, velocity inversion, etc. It use Mask.h5 file by default, or Modified_Mask.h5 if existed, or it can be specified in template option 'pysar.mask.file', the priority is:

script input > template option > Modified_Mask.h5 > Mask.h5

