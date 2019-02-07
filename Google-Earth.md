PySAR use [pyKML](https://pythonhosted.org/pykml/) module to output files into [Google Earth](https://www.google.com/earth/) KML/KMZ format as point or raster image. Below are screenshots of the displacement time-series and average velocity of [Fernandina volcano, Galápagos, Ecuador estimated from Sentinel-1 data](https://github.com/yunjunz/PySAR/wiki/Example).    
      
      
+ **Displacement time-series** ([download KMZ file](https://miami.box.com/v/FernandinaSenDT128TS))     
   
      generate_kmz_timeseries.py geo_timeseries_ECMWF_ramp_demErr.h5 --vel geo_velocity_mask.h5 --tcoh geo_temporalCoherence.h5     
        
        
<p align="center">
  <img src="https://yunjunzhang.files.wordpress.com/2019/02/fernandinasendt128_ge-1.png">
</p>    
      
      
       
       
       
+ **Raster Image** ([download KMZ file](https://miami.box.com/v/FernandinaSenDT128VEL))     
 
      save_kml.py geo_velocity_masked.h5 --wrap --wrap-range -3 3    
      
       
<p align="center">
  <img src="https://yunjunzhang.files.wordpress.com/2019/02/vel_fernandinasendt128_ge.png">
</p>    
