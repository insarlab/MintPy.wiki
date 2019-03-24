Run the following command to test the demo datasets:   
```
cd ${PROJECT_NAME}/PYSAR
pysarApp.py ${PROJECT_NAME}.txt
```

+ **Fernandina volcano, Galápagos, Ecuador with Sentinel-1 descending track 128** ([Zenodo](https://zenodo.org/record/2596744); ~750M in size)  
```
wget https://zenodo.org/record/2596744/files/FernandinaSenDT128.tar.xz
tar -xvJf FernandinaSenDT128.tar.xz
cd FernandinaSenDT128/PYSAR
pysarApp.py FernandinaSenDT128.txt     
```

<p align="left">
  <img width="650" src="https://github.com/yunjunz/PySAR/blob/master/docs/resources/images/FernandinaSenDT128_POI.jpg">
</p>     

+ **Kuju volcano, Kyushu, Japan with ALOS-1 ascending track 422 frame 650** ([Zenodo](https://zenodo.org/record/2557863); ~240M in size)    

```
wget https://zenodo.org/record/2557863/files/KujuAlosAT422F650.tar.xz
tar -xvJf KujuAlosAT422F650.tar.xz
cd KujuAlosAT422F650/PYSAR
pysarApp.py KujuAlosAT422F650.txt     
```

<p align="left">
  <img width="650" src="https://github.com/yunjunz/PySAR/blob/master/docs/resources/images/KujuAlosAT422F650_vel.jpg">
</p>    
     
<br><br>
Check the auto plotted figures in **PYSAR/PIC** folder, and modify the plotting parameters to adjust your plotting, and re-run the plotting script to update your plotting result:   

```
./plot_pysarApp.sh
```

### Reference
* Zhang Yunjun. (2017). InSAR Stack of Kuju volcano in Kyushu, Japan from ALOS-1 (Version 1.1.0) [Data set]. Zenodo. http://doi.org/10.5281/zenodo.2557863
* Yunjun, Zhang. (2019). InSAR Stack of Fernandina volcano in Galápagos, Ecuador from Sentinel-1 (Version 1.0.3) [Data set]. Zenodo. http://doi.org/10.5281/zenodo.2596744