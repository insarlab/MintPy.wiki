Run the following command to test the demo datasets:   
```
cd ${PROJECT_NAME}/PYSAR
pysarApp.py ${PROJECT_NAME}.txt
```

#### Fernandina volcano, Galápagos, Ecuador from Sentinel-1 with ISCE ([Zenodo](https://zenodo.org/record/2596744); ~750M in size)  
```
wget https://zenodo.org/record/2596744/files/FernandinaSenDT128.tar.xz
tar -xvJf FernandinaSenDT128.tar.xz
cd FernandinaSenDT128/PYSAR
pysarApp.py ${PYSAR_HOME}/docs/examples/input_files/FernandinaSenDT128.txt     
```

<p align="left">
  <img width="650" src="https://github.com/yunjunz/PySAR/blob/master/docs/resources/images/FernandinaSenDT128_POI.jpg">
</p>     

#### The 2008 Wells, Nevada earthquake from Envisat with Gamma ([Zenodo](https://zenodo.org/record/2613771); ~280M in size)    

```
wget https://zenodo.org/record/2613771/files/WellsEnvD2T399.tar.xz
tar -xvJf WellsEnvD2T399.tar.xz
cd WellsEnvD2T399/PYSAR
pysarApp.py ${PYSAR_HOME}/docs/examples/input_files/WellsEnvD2T399.txt
```

<p align="left">
  <img width="650" src="https://github.com/yunjunz/PySAR/blob/master/docs/resources/images/WellsEnvD2T399_CO_POI.jpg">
</p>    

#### Kuju volcano, Kyushu, Japan from ALOS-1 with ROI_PAC ([Zenodo](https://zenodo.org/record/2557863); ~240M in size)    

```
wget https://zenodo.org/record/2557863/files/KujuAlosAT422F650.tar.xz
tar -xvJf KujuAlosAT422F650.tar.xz
cd KujuAlosAT422F650/PYSAR
pysarApp.py ${PYSAR_HOME}/docs/examples/input_files/KujuAlosAT422F650.txt     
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
* Zhang Yunjun, & Falk Amelung. (2019). InSAR Stack of Fernandina volcano in Galápagos, Ecuador from Sentinel-1 (Version 1.0.3) [Data set]. Zenodo. http://doi.org/10.5281/zenodo.2596744
* Sang-Hoon Hong, Zhang Yunjun, & Falk Amelung. (2019). InSAR Stack of the 2008 Wells, Nevada earthquake from Envisat (Version 1.0.1) [Data set]. Zenodo. http://doi.org/10.5281/zenodo.2613771
* Zhang Yunjun, Falk Amelung, & Yosuke Aoki. (2017). InSAR Stack of Kuju volcano in Kyushu, Japan from ALOS-1 (Version 1.1.0) [Data set]. Zenodo. http://doi.org/10.5281/zenodo.2557863