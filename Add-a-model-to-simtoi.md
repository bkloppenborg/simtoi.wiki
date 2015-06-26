Adding a model to SIMTOI is not a particularly difficult process, but it requires
a few steps that are not straightforward. 
The instructions below give an overview of the whole process. 
After reading this document it will probably be useful to inspect a simple model,
like `CSphere` to see how things fit together.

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

## 5. Define a `Create` function
## 6. Define an `Init` function
## 7. Define a `preRender` function
## 8. Define a `Render` function
## 9. Add your model to the `load()` function in `load_models.cpp`