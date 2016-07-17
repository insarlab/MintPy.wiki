# Default Processing Chain

**1. Data Loading and Preparation**

 Loading Data

 Subset # optional

 Seeding

 Modify Network # optional

 Unwrapping Error Correction # optional

**2. SBAS Network Inversion**

Time series Inversion

Calculate Temporal Coherence

Update Mask based on Temporal Coherence

Calculate Incident Angle

**3. Phase Noise Corrections**

Local Oscillator Drift (LOD) Correction
    for Envisat only

Tropospheric Delay Correction                
    BaseTropCor
    Height-Correlation
    PyAPS: ECMWF, MERRA, NARR

Topographic Residual (DEM error) Correction

Ramp Removal
    plane, quadratic, quadratic_range, quadratic_azimuth, plane_range, plane_azimuth;
    baselineCor
    BaseTropCor

**4. Linear Velocity Inversion**

Velocity Inversion

**5. Post-processing**

Geocode

Mask

Google Earth
