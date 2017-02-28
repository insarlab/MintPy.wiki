To run the default processing chain:   

    cd SanAndreasT356EnvD/PYSAR/   
    pysarApp.py SanAndreasT356EnvD.template   
   
SanAndreasT356EnvD.template is a text file with option names and values. An example is shown below:
   
## Template
   
    pysar.unwrapFiles    = /SanAndreasT356EnvD/PROCESS/DONE/IFG*/filt*.unw   
    pysar.corFiles       = /SanAndreasT356EnvD/PROCESS/DONE/IFG*/filt*rlks.cor   
    pysar.wrapFiles      = /SanAndreasT356EnvD/PROCESS/DONE/IFG*/filt*rlks.int              #optional
    pysar.geomap         = /SanAndreasT356EnvD/PROCESS/GEO/*050102-070809*/geomap*.trans
    pysar.dem.radarCoord = /SanAndreasT356EnvD/PROCESS/DONE/*050102-070809*/radar*.hgt
    pysar.dem.geoCoord   = /SanAndreasT356EnvD/DEM/srtm1_30m.dem                            #optional
    
    pysar.network.dropIfgramIndex = 7:9 15 25 26             #start from 1
    pysar.network.dropDate        = 20080520 20090816
    pysar.network.maxTempBaseline = 720
    pysar.network.maxPerpBaseline = 2000
    pysar.network.reference       = Modified_unwrapIfgram.h5
    pysar.network.reference       = Paris.list
    pysar.network.coherenceBase   = yes                      #search and use coherence from input
    
    pysar.subset.yx               = 1800:2000,700:800        #optional
    pysar.subset.lalo             = 31.5:32.5,130.5:131.0    #optional, priority: lalo > yx
    
    pysar.reference.yx            = 257 , 151                #optional
    pysar.reference.lalo          = 31.8, 130.8              #[not implemented yet]
    pysar.reference.date          = 20090120
    
    pysar.troposphericDelay.method        = pyaps            #['height-correlation'] 
    pysar.troposphericDelay.polyOrder     = 1                #for 'height-correlation' method
    pysar.troposphericDelay.weatherModel  = ECMWF            #['ERA', 'MERRA', 'NARR'], for 'pyaps' method
    pysar.topoError                       = yes              #['no']
    pysar.deramp                          = plane            #['plane', 'quadratic']
    pysar.geocode                         = yes              #['no']

   
## pysarApp processing chain:
### 1. Data Loading and Preparation   
- Load Data   
- Modify Network (optional)   
- Subset (optional)   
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