Use the following commands to convert PySAR product into [UNAVCO InSAR Archive](https://winsar.unavco.org/portal/insar/) format. All files should be geocoded in the same coordinations and resolution.       

    add_attribute.py timeseries.h5 add_attribute.txt
    save_unavco.py timeseries.h5 -i incidence_angle.h5 -d dem.h5 -c temporal_coherence.h5 -m mask.h5

#### add_attribute.txt
Create an text file (i.e. *add_attribute.txt*) with the following attributes and manual modify them for your dataset.   

    ##### UNAVCO Required Metadata
    mission              = ALOS                 # ERS,ENV,S1,RS1,RS2,CSK,TSX,JERS,ALOS,ALOS2
    beam_mode            = SM                   # S2,IW
    beam_swath           = 7
    relative_orbit       = 422
    processing_software  = ROI_PAC
    processing_type      = LOS_TIMESERIES
    #first_date          =                      # grab by script
    #last_date           =                      # grab by script
    #scene_footprint     =                      # grab by script
    #history             =                      # grab by script
    frame                    = 650              # first frame number, need in file name
    
    ##### UNAVCO Recommended Metadata
    atmos_correct_method     = ERA-Interim
    post_processing_method   = PySAR
    processing_dem           = GSI_DEHM_10m
    unwrap_method            = SNAPHU
    #flight_direction        =                  # grab by script
    #look_direction          =                  # grab by script
    #polarization            =
    #prf                     =                  # grab by script
    #wavelength              =                  # grab by script
    #master_platform         =            #For INTERFEROGRAM products
    #master_absolute_orbit   =            #For INTERFEROGRAM products
    #master_doppler          =            #For INTERFEROGRAM products
    #slave_platform          =            #For INTERFEROGRAM products
    #slave_absolute_orbit    =            #For INTERFEROGRAM products
    #slave_doppler           =            #For INTERFEROGRAM products
    #percent_unwrapped       =
    #average_coherence       =
    #max_coherence           =
    #percent_atmos_corrected =
    #baseline_perp           =
    
    ##### INSARMAPS Metadata
    reference    = 'Yunjun, Z., Amelung F., Aoki Y., (2016). Poster: A time series InSAR survey of volcanic deformation in Kyushu, SW Japan with JERS and ALOS data (G51B-1113). AGU Fall Meeting 2016, Dec 12-16, 2016, San Francisco, CA, USA.'
    referencePdf = 'https://yunjunzhang.files.wordpress.com/2015/01/yunjun_2016_agu.pdf'
    unavcoUrl    = ''

#### Reference
Baker, S., (2015), Product Format Specification of UNAVCO InSAR Product Archive [DOC](https://docs.google.com/document/d/1fm6RY8aL4hhRa88M9cd_Ejh6OL3YfibfjN1UQ7TWsmI/edit)