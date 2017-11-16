Here is some demo dataset for testing, just download and unzip it, and run the command below:   

    cd $PROJECT_NAME/PYSAR
    pysarApp.py $PROJECT_NAME_template.txt

+ **Kuju Volcano with ALOS Asc Track 422 Frame 650** - [Link to Download Data](https://miami.box.com/v/pysar-demo-KujuAlosAT422F650)   
              <img src="https://github.com/yunjunz/PySAR/blob/master/docs/resources/vel_KujuAlosAT422F650.png" width="800">  

      cd KujuAlosAT422F650/PYSAR
      pysarApp.py KujuAlosAT422F650_template.txt

  pysarApp.py reads this custom template and update the corresponding options in the default full template file **_pysarApp_template.txt_** (generated automatically by PySAR whenever you run pysarApp.py; if it already exists, the existing one will be used). Then it runs through the whole processing chain step by step. You can modify the parameters, method for tropospheric delay correction etc. by changing the option value in pysarApp_template.txt, and re-run pysarApp.py to update your processing; and re-do this on and on until you are happy with your result. If no pysarApp_template.txt found, you can generate it with default values using the command below, all options are documented inside the file:    

      pysarApp.py -g

  To re-run the program:     

      pysarApp.py

  Check the auto plotted figures in **PYSAR/PIC** folder, and modify the plotting parameters to adjust your plotting, and re-run the plotting script to update your plotting result, a modified version is attached in the example data link above:   

      ./plot_pysarApp.sh

  By default, it's using ROI_PAC product in radar coordinate in ROIPAC/RADAR folder; if you want to try PySAR with geo coordinate ROI_PAC product in ROIPAC/GEO folder, edit "Data Loading" part in template file: comment out the "RADAR COORD ROIPAC PRODUCTS" part and un-comment "GEO COORD ROIPAC PRODUCTS" part, and re-run pysarApp.py    

### Reference
Yunjun, Z., Amelung F., Aoki Y., (2016). Poster: A time series InSAR survey of volcanic deformation in Kyushu, SW Japan with JERS and ALOS data (G51B-1113). AGU Fall Meeting 2016, Dec 12-16, 2016, San Francisco, CA, USA. [PDF](https://yunjunzhang.files.wordpress.com/2015/01/yunjun_2016_agu.pdf)