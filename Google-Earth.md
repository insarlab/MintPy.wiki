PySAR use [pyKML](https://pythonhosted.org/pykml/) module to output files into [Google Earth](https://www.google.com/earth/) .kmz format using script [save_kml.py](https://github.com/yunjunz/PySAR/blob/master/pysar/save_kml.py). Check its usage by typing "save_kml.py -h" in your terminal. Below is an screenshot of the velocity of [Kuju example](https://github.com/yunjunz/PySAR/wiki/Example) using the command:   




<p align="center">
  <img src="https://yunjunzhang.files.wordpress.com/2019/02/fernandinasendt128_ge-1.png">
</p>    

    save_kml.py geo_velocity_masked.h5 -c jet_r -u cm --ylim -2.5 0.5 --cbar-height 2000    
   

  <img src="https://github.com/yunjunz/PySAR/blob/master/docs/resources/vel_KujuAlosAT422F650_GoogleEarth.jpg" width="500">   

* [Download KMZ file](https://github.com/yunjunz/PySAR/blob/master/docs/resources/vel_KujuAlosAT422F650.kmz)