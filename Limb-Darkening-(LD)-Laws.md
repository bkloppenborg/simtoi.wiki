SIMTOI implements a series of limb darkening laws, they are identified as follows:

## None
No limb darkening applied to the model.

## LDL - Hestroffer
This power law limb darkening implemented according to [Hestroffer (1997)](http://adsabs.harvard.edu/abs/1997A%26A...327..199H) model and is of the form:

\[ I_{\lamba} (\mu, \alpha) = \mu^\alpha \]

## LDL - Claret (2000)
This implements the four-parameter limb darkening law according to [Claret (2000)](http://adsabs.harvard.edu/abs/2000A%26A...363.1081C) and is of the functional form:

\[ I_{\lamba} (\mu, a_k) = 1 - \sum_{k=1}^{4} a_k (1 - \mu^{k/2}) \]

Be careful when using this limb darkening law as the limits placed on the coefficients in SIMTOI do not guarantee flux is conserved.