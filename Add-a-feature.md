Features are objects which may modify the flux distribution of models.
They are fairly easy to construct, but we have written this guide to help explain
how they should be assembled and when they are used in the SIMTOI modeling process.

## 1. Subclass `CFeature`

All features in SIMTOI are a subclass of the `CFeature` class.
This base class enforces the presence of a virtual function called `apply` which
is called by SIMTOI to apply the feature to the model.

## 2. Fill in the constructor

We suggest you define the unique identifier and human friendly name of the model within
your class constructor.

* `mID` - A unique ID for this feature
* `mName` - A useful string to describe the feature to a user. Keep this as short as possible
  as it will be displayed in several locations in the user interface.

More than likely your feature will have one or more parameters that will be user-defined.
To create these variable use one of the `CParameterMap::addParameters` functions.
We suggest you use the variant which includes help text for the user:

```c++
unsigned int addParameter(string internal_name, double value,
	double min, double max, bool free, double step_size,
	string human_name, string help, unsigned int decimal_places=1);
```

For example, the uniform spot model defines a "difference in temperature" variable as
follows:

```c++
addParameter("delta_T", -500, -2000, 2000, false, 100, "Delta T", "Temperature of the spot relative to the surface temperature", 0);
```


Variables that are added via. `addParameter` may be accessed by name in the `mParams`
datamember (e.g. `mParams["delta_T"].getValue()` returns the spot relative temperature).
You may also access several other properties as described in the `CParameter` class.

## 3. Define a `Create` function

All features must have a `Create` function so that they must be registered with the
feature factory.

```c++
static shared_ptr<CFeature> Create()
{
    return shared_ptr<CFeature>(new CUniformSpot());
}
```

## 4. Define an `apply` function

The `apply` function is called during a model's `preRender` function.
It is used to change the flux of the model's pixels such that the feature is
correctly realized.

Features access model's pixels using the `CModel::GetPixelTemperatures`.
Features may determine where they are applicable by using the `CModel::FindPixels`
function which will provide a list of pixel IDs which should be modified.
See the `CUniformSpot` feature for an example of this process.

## 5. Register your feature with the feature factory

Add your feature to the `load` function found in `src/features/load_features.cpp`
following the syntax used with the `CUniformSpot` feature.

## 6. Compile and run simtoi

Lastly re-run CMake, build SIMTOI, and run it. You should find your featre has been
automatically added to the model creation GUI.

```
cd build
cmake ..
make
../bin/simtoi
```