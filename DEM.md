#### Corrected DEM ####

MintPy estimates DEM residual in time series domain using Fattahi and Amelung's method (2013, TGRS), and output an estimated DEM residual value for each pixel into file demRadar/demGeo_error.h5. It can be used to generate a new, corrected DEM after masking and proper decamping, using the command below.

```
mask.py demRadar_error.h5 -m maskTempCoh.h5
add.py demRadar_error_masked.h5 demRadar.h5 demRadar_cor.h5
```

To better under this correction approach, please keep in mind:    
1. InSAR measures relative range distance, so does this step. Thus, this estimated DEM residual is with respect to the reference pixel, which has zero value.
2. Fattahi and Amelung (2013, TGRS) method estimate phase components correlated with perpendicular baseline history, which should mainly be DEM residual; it also contains the correlated part from temporal deformation or orbit error, if they are correlated, or partially correlated with perpendicular baseline history.    

#### Reference
Fattahi, H., and F. Amelung (2013), DEM Error Correction in InSAR Time Series, _Geoscience and Remote Sensing, IEEE Transactions on,_ 51(7), 4249-4259, doi:[10.1109/TGRS.2012.2227761](http://dx.doi.org/10.1109/TGRS.2012.2227761).   