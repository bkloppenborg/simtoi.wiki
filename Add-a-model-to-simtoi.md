Adding a model to SIMTOI is not a particularly difficult process, but it requires
a few steps that are not obvious without a understanding of how SIMTOI is designed. 
The instructions below give an overview of the whole process. 
After reading this document it will probably be useful to inspect a simple model,
like `CSphere` to see how things fit together.
When designing your model, keep in mind that SIMTOI is designed to be as focused
on things which are directly observable rather than inferred, thus the developers have
made a strong effort to re-dimention models into observable units, like milliarcseconds.

## 1. Create a subclass of `CModel`

All models in SIMTOI are subclasses of `CModel`.
The `CModel` class provides several methods for getting/setting parameters, rotation/translation,
temperature to flux conversions, flux normalizations, and saving/restoring models.
Clearly, you may either create a direct decedent of `CModel` or use an existing subclass for the
basis of your model.
Your subclass must define the `mID` and `mName` data members as well as several additional
functions as explained below.

## 2. Fill in the constructor

We suggest you define the unique identifier and human friendly name of the model within
your class constructor.

* `mID` - A unique ID for this type of model.
* `mName` - A useful string to describe the model to a user. Keep this as short as possible
  as it will be displayed in several locations in the user interface.

More than likely your model will have one or more parameters that will be user-defined.
To create these variable use one of the `CParameterMap::addParameters` functions.
We suggest you use the variant which includes help text for the user:

```c++
unsigned int addParameter(string internal_name, double value,
	double min, double max, bool free, double step_size,
	string human_name, string help, unsigned int decimal_places=1);
```

For example, to add the effective temperature for the spherical model we use
the following line:

```
addParameter("T_eff", 5000, 2E3, 1E6, false, 100, "T_eff", "Effective temperature (Kelvin)", 0);
```

Variables that are added via. `addParameter` may be accessed by name in the `mParams`
datamember (e.g. `mParams["T_eff"].getValue()` returns the effective temperature).
You may also access several other properties as described in the `CParameter` class.

## 5. Define a `Create` function

All models must have a `Create` function in order to be registered in the model factory
class. 
The creation function simply returns a down-casted shared pointer to your class' constructor.
For example, the `CSphere::Create` function is as follows:

```c++
shared_ptr<CModel> CSphere::Create()
{
    return shared_ptr<CModel>(new CSphere());
}
```

## 6. Define an `Init` function

All models must have an `Init` function. 
This function is called once when the model is first created.
In almost all cases the `Init` function should initialize as much of the model as possible
including vertices, elements, vertex arrays, OpenGL buffers, shader variables, and
textures.
For example the `CSphere` model, creates all of the geometry and uploads it to the GPU.
The geometry is later scaled using an OpenGL shader.

## 7. Define a `preRender` function

All models must have a `preRender` function.
This function is responsible for determining the maximum flux that will be rendered by 
the model. 
This function is extremely important as it ensures SIMTOI models with multiple components 
will have correct flux ratios.
This function is called prior to rendering a frame, thus doing expensive computations here
can significantly degrade SIMTOI's performance.

## 8. Define a `Render` function

All models must have a `Render` function.
This function actually renders the model, thus it is responsible for setting up the model,
normalizing the flux, using any loaded shaders, uploading the view, translation, rotation,
and scale matricies, uploading the texture, and calling any necessary OpenGL drawing functions.
SIMTOI uses an OpenGL 3.3 compliant context, thus only vertex and element buffers should
be used.

## 9. Add your model to the `load()` function in `load_models.cpp`

After your model is fully defined, save it in the `models` subdirectory and add it to
the `load()` function in the `load_models.cpp` file.

## 10. Compile and run simtoi

Lastly re-run CMake, build SIMTOI, and run it. You should find your model has been
automatically added to the model creation GUI.

```
cd build
cmake ..
make
../bin/simtoi
```