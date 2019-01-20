We recommend using [HDF-EOS5 format](http://hdfeos.org) to share the displacement time-series product, which can be generated using _save_hdfeos5.py_ in PySAR. 


### Filename convention    
We use a filename convension inheritated from [UNAVCO InSAR Archive format](https://winsar.unavco.org/insar/).

\<SAT>\_\<SW>\_\<RELORB>\_\<FRAME1>(\_\<FRAME2>)\_\<DATE1>\_\<DATE2>(\_\<SUB>).he5

E.g. S1_IW12_128_0593_0597_20141213_20170928.he5

  | Items     | Descriptions | Values |
  | --------- | ------------ | -------|
  | \<SAT>    | Mission name | ERS, ENV, S1, RS1, RS2, CSK, TSC, JERS, ALOS, ALOS2, NISAR |
  | \<SW>     | Beam mode with swath number   | SM2 (for ENV), IW3 (for S1) |
  | \<RELORB> | Relative orbit (track) number | 3 digits with zero padding  |
  | \<FRAME1> | Start frame number | 4 digits with zero padding  |
  | \<FRAME2> | End frame number   | 4 digits with zero padding <br> Shown only if it's different from \<FRAME1>  |
  | \<DATE1>  | Start date         | YYYYMMDD |
  | \<DATE2>  | End date           | YYYYMMDD <br> "XXXXXXXX" if update mode is ON. |
  | \<SUB>    | Subset range       | N{:05d}_S{:05d}_W{:05d}_E{:05d} in degrees <br> number with precision of 3 digits after decimal * 1000 <br> E.g. S00500_N01300_W001200_E005800 <br> Shown only if data is cropped. |