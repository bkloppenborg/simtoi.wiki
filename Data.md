SIMTOI has native support for two types of data

## Optical Interferometry Exchange Format (OIFITS)

SIMTOI has built-in support for the 
[OIFITS format](http://www.mrao.cam.ac.uk/research/optical-interferometry/oifits/)
squared visibility (V2), triple amplitude (T3Amp), and triple amplitude phase (T3Phi)
data. At the present time SIMTOI does not support high spectral dispersion observations.

### How OIFITS data is treated

SIMTOI uses [liboi](https://github.com/bkloppenborg/liboi) for reading and simulating
OIFITS data. SIMTOI regards an OIFITS file as a complete observation which should be
simulated. Thus when SIMTOI opens an OIFITS file it will calculate the average Julian
Date and average wavelength and use these for the simulation.

### How SIMTOI simulates OIFITS data

For every OIFITS file SIMTOI completes the following steps to simulate OIFITS data:

1. Set the average Julian Date (computed during OIFITS file import)
2. Set the average wavelength (computed during OIFITS file import)
3. Sets model parameters as given in the GUI or specified by the minimization engine
4. Converts model temperature to model fluxes for every model
5. Normalizes the fluxes using the maximum flux computed in step 4.
   This step is necessary because of limitations imposed by OpenGL.
6. Renders each model to a 4x multi-sample anti-aliasing (4x MAA) off-screen render buffer
7. Hands the OpenGL image to [liboi](https://github.com/bkloppenborg/liboi) which completes
   the necessary image to OIFITS / chi / chi-squared / log Z computations.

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
    
### How photometry is simulated
    
