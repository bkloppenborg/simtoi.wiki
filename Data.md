SIMTOI has native support for two types of data

## Broadband photometric data

SIMTOI supports broadband photometry in the UBVRIJHKLM filters. Photometric
observations are simulated by rendering a model at the *mean* filter wavelength.
Filters may be specified by name (see below for limitations) or by wavelength
(in meters).

### Data format

SIMTOI can read photometric data files that conform to the [AAVSO data format](http://www.aavso.org/format-data-file). The AAVSO format consists of a series
of comma-separated fields in which a single line denotes a single observation.
The format is as follows:

    JD, Magnitude, Uncertainty, HQUncertainty, Band, ...

Although SIMTOI will parse the entire line, only the Julian Date (JD), magnitude,
uncertainty, and (photometric) band will be used.

The band may be specified in meters or use one of the following common abbreviations:

| Band| Wavelength | Band | Wavelength |
|-----|------------|------|------------|
| U   | 365 nm     | J    | 1.250 um   |
| B   | 445 nm     | H    | 1.635 um   |
| V   | 551 nm     | K    | 2.200 um   |
| R   | 658 nm     | L    | 3.450 um   |
| I   | 806 nm     | M    | 4.750 um   |
|     |            | N    | 10.5 um    |
|     |            | Q    | 21.0 um    |
    

The UBVRI wavelengths are based upon the mean of the Johnson-Cousin filter system.
The JHK filters are based upon the 
[Mauna Kea Observatory NIR filter set](http://www.ifa.hawaii.edu/~tokunaga/MKO-NIR_filter_set.html).
The filter values for LMN and Q were taken from the
[Wikipedia article on photometric systems](http://en.wikipedia.org/wiki/Photometric_system), but
should be close enough to be useful.
    
    
    
