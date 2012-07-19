SIMTOI implements a series of limb darkening laws, they are identified as follows:

## Implementation

In SIMTOI all limb darkening laws are implemented through OpenGL shaders.  The shaders modify the transparency of the model by applying one of the limb darkening laws listed below.  In all cases, the geometric nature of limb darkening is enforced through \[\mu \], the dot product of the viewing direction, \[ \hat{z} \], and the surface normal vector, \[ \hat{n} \]:

\[\mu = \hat{z} \cdot \hat{n} \].

The dot product is computed in the vertex shader (i.e. *.vert) and stored in the `vec3 normal` variable which is passed on to the fragment shader (i.e. *.frag).  The fragment shaders compute the corresponding limb darkening, and _scales_ the transparency of the current vertex:

```
    gl_FragColor = vec4(color.x, 0, 0, intensity * color.w);
```

All shaders have unique IDs for serialization to JSON objects.  The IDs are found in CGLShaderList.h.  To add a new shader, see the samples in the CGLShaderList::LoadShaders() function.

## None
No limb darkening applied to the model.

## LDL - Power Law
This power law limb darkening implemented according to [Hestroffer (1997)](http://adsabs.harvard.edu/abs/1997A%26A...327..199H) model and is of the form:

\[ I_{\lamba} (\mu, \alpha) = 1 - \mu^\alpha \]

## LDL - Claret (2000)
This implements the four-parameter limb darkening law according to [Claret (2000)](http://adsabs.harvard.edu/abs/2000A%26A...363.1081C) and is of the functional form:

\[ I_{\lamba} (\mu, a_k) = 1 - \sum_{k=1}^{4} a_k (1 - \mu^{k/2}) \]

**Be careful when using this limb darkening law as the limits placed on the coefficients in SIMTOI do not guarantee flux conservation!**

## LDL - Quadratic 

\[ I(\mu) = 1 - a_1 (1 - \mu) - a_2 (1-\mu)^2 \]

## LDL - Logarithmic:

\[ I(\mu) = 1 - a_1 (1 - \mu) - a_2 \mu \ln (\mu) \]

## LDL - Square Root:

\[ I(\mu) = 1 - a_1 (1 - \mu) - a_2 (1-\sqrt{\mu}) \]