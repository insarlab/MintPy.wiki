To run the default processing chain:   

    cd SanAndreasT356EnvD/PYSAR/   
    pysarApp.py SanAndreasT356EnvD.template   
   
SanAndreasT356EnvD.template is a text file with option names and values. An example is shown below:
   
## Template
   
    # Input Data (not needed for Miami user)
    pysar.unwrapFiles    = /SanAndreasT356EnvD/PROCESS/DONE/IFG*/filt*.unw
    pysar.corFiles       = /SanAndreasT356EnvD/PROCESS/DONE/IFG*/filt*rlks.cor
    pysar.wrapFiles      = /SanAndreasT356EnvD/PROCESS/DONE/IFG*/filt*rlks.int     #optional
    pysar.geomap         = /SanAndreasT356EnvD/PROCESS/GEO/*050102-070809*/geomap*.trans
    pysar.dem.radarCoord = /SanAndreasT356EnvD/PROCESS/DONE/*050102-070809*/radar*.hgt
    pysar.dem.geoCoord   = /SanAndreasT356EnvD/DEM/srtm1_30m.dem                   #optional

    pysar.network.reference       = date12.list         #optional
    pysar.network.coherenceBase   = yes                 #optional, auto for yes

    pysar.subset.yx          = 1800:2000,700:800        #optional, auto/no/off for whole area
    pysar.subset.lalo        = 31.5:32.5,130.5:131.0    #optional, auto/no/off for whole area
    
    pysar.reference.yx       = 257 , 151                #optional, auto for max coherence selection
    pysar.reference.lalo     = 31.8, 130.8              #optional, auto for max coherence selection
    pysar.reference.date     = 20090120                 #optional, auto for the first date
 
    pysar.troposphericDelay.method        = pyaps   #[height_correlation], auto for no tropospheric correction
    pysar.troposphericDelay.polyOrder     = 1       #for height_correlation method
    pysar.troposphericDelay.weatherModel  = ECMWF   #[ERA, MERRA, NARR], for pyaps method

    pysar.topoError = yes               #[no], auto for yes
    pysar.deramp    = plane             #[plane, quadratic, baseline_cor, base_trop_cor], auto for no
    pysar.geocode   = yes               #[no], auto for yes

   
## pysarApp processing chain:
### 1. Data Loading and Preparation   
- Load Data   
- Subset (optional)   
- Modify Network (optional)   
- Reference in space    
- Unwrapping Error Correction (optional)   
   
### 2. SBAS Network Inversion
- Time series Inversion   
- Calculate Temporal Coherence   
- Update Mask based on Temporal Coherence   
- Calculate Incident Angle   
   
### 3. Phase Error Corrections
- Local Oscillator Drift (LOD) Correction (for Envisat)   
- Tropospheric Delay Correction   
    BaseTropCor   
    Height-Correlation   
    PyAPS: ECMWF, MERRA, NARR   
- Topographic Residual (DEM error) Correction   
- Deramp/Ramp Removal   
    plane, quadratic, quadratic_range, quadratic_azimuth, plane_range, plane_azimuth;   
    baselineCor   
    BaseTropCor   
   
### 4. Linear Velocity Inversion   
- Velocity Inversion   
   
### 5. Post-processing   
- Geocode   
- Mask   

### 6. Output
- Google Earth   
- UNAVCO InSAR Archive   