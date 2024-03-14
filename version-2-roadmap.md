The mintpy version 2.0 in mind:

### API syntax

+ Use snake_case for all APIs, the rules are: snake_case for all functions and their arguments, the "_" can be omitted only if 1) it's a func argument, AND 2) the leading word can be abbreviated as one letter, e.g. fname, dname, xstep, etc. The incomplete list is as below:
   - `readfile.read(fname, dname=None, xstep=1, ystep=1, dtype=None, no_data_values=None, verbose=True)`

+ Use `verbose` to replace `print_msg` as the arg name.

### Documentation

+ Use neutral names for different coordinate systems (WGS84 and UTM) for the following attribute and option names. Solution: use SNWE instead?
   - attributes: `REF_LAT/LON`, `LAT/LON_REF1/2/3/4`
   - template options: `mintpy.subset/reference.lalo`, `mintpy.network.aoiLALO`, `mintpy.geocode.laloStep`
   - script options: `geocode`, `reference_point`, `save_gbis/kmz/roipac`, `subset`, `view/tsview`