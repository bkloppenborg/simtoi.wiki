SIMTOI has native support for two types of data

## Photometric data

SIMTOI can read photometric data files that conform to the [AAVSO data format](http://www.aavso.org/format-data-file). The AAVSO format consists of a series
of comma-separated fields in which a single line denotes a single observation.
The format is as follows:

    JD, Magnitude, Uncertainty, HQUncertainty, Band, ...

Although SIMTOI will parse the entire line, only the Julian Date (JD), magnitude,
uncertainty, and (photometric) band will be used.

SIMTOI un

| Band| Wavelength | Band | Wavelength |
|-----|------------|------|------------|
| U   | 365 nm     | J    | 1.220 um   |
| B   | 445 nm     | H    | 1.630 um   |
| V   | 551 nm     | K    | 1.290 um   |
| R   | 658 nm     | L    | 3.450 um   |
| I   | 806 nm     | M    | 4.750 um   |
|     |            | N    | 10.5 um    |
|     |            | Q    | 21.0 um    |
    
   
    
    
    
