Run the following command to test the demo datasets:   

    cd ${PROJECT_NAME}/PYSAR
    pysarApp.py ${PROJECT_NAME}.txt


+ **Fernandina volcano, Galápagos, Ecuador with Sentinel-1 descending track 128** ([Zenodo](https://zenodo.org/record/2571980); ~750M in size)  
    

      wget https://zenodo.org/record/2571980/files/FernandinaSenDT128.tar.xz
      tar -xvJf FernandinaSenDT128.tar.xz
      cd FernandinaSenDT128/PYSAR
      pysarApp.py FernandinaSenDT128.txt     


<p align="left">
  <img width="650" src="https://github.com/yunjunz/PySAR/blob/master/docs/resources/images/FernandinaSenDT128_POI.jpg">
</p>    


+ **Kuju volcano, Kyushu, Japan with ALOS-1 ascending track 422 frame 650** ([Zenodo](https://zenodo.org/record/2557863); ~240M in size)    

      wget https://zenodo.org/record/2557863/files/KujuAlosAT422F650.tar.xz
      tar -xvJf KujuAlosAT422F650.tar.xz
      cd KujuAlosAT422F650/PYSAR
      pysarApp.py KujuAlosAT422F650.txt     

<p align="left">
  <img width="650" src="https://github.com/yunjunz/PySAR/blob/master/docs/resources/images/KujuAlosAT422F650_vel.jpg">
</p>    

  pysarApp.py reads this custom template and update the corresponding options in the default full template file **_pysarApp_template.txt_** (generated automatically by PySAR whenever you run pysarApp.py; if it already exists, the existing one will be used). Then it runs through the whole processing chain step by step. You can modify the parameters, method for tropospheric delay correction etc. by changing the option value in pysarApp_template.txt, and re-run pysarApp.py to update your processing; and re-do this on and on until you are happy with your result. If no pysarApp_template.txt found, you can generate it with default values using the command below, all options are documented inside the file:    

      pysarApp.py -g

  To re-run the program:     

      pysarApp.py

  Check the auto plotted figures in **PYSAR/PIC** folder, and modify the plotting parameters to adjust your plotting, and re-run the plotting script to update your plotting result, a modified version is attached in the example data link above:   

      ./plot_pysarApp.sh
   

### Reference
* Yunjun, Z., Amelung F., Aoki Y., (2016). Poster: A time series InSAR survey of volcanic deformation in Kyushu, SW Japan with JERS and ALOS data (G51B-1113). AGU Fall Meeting 2016, Dec 12-16, 2016, San Francisco, CA, USA. [PDF](https://yunjunzhang.files.wordpress.com/2015/01/yunjun_2016_agu.pdf)    
* Zhang Yunjun. (2017). InSAR Stack of KujuAlosAT422F650 (Version 2) [Data set]. Zenodo. http://doi.org/10.5281/zenodo.2557863
* Yunjun, Zhang. (2019). InSAR Stack of FernandinaSenDT128 (Version 2) [Data set]. Zenodo. http://doi.org/10.5281/zenodo.2562349