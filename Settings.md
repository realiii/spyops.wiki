Settings can be used globally or on a specific function call using context managers.

## General
### Overwrite
The default for `spyops` is to avoid overwriting existing GeoPackages, Feature Classes, and Tables.  
This can be controlled using the `overwrite` setting.

```python
from spyops.analysis import clip
from spyops.environment import ANALYSIS_SETTINGS, Setting
from spyops.environment.context import Swap

# set overwrite globally
ANALYSIS_SETTINGS.overwrite = True

# set overwrite on a specific function call
with Swap(Setting.OVERWRITE, True):
    fc = clip(source, operator=operator, target=target)
```

### On Invalid
The `on_invalid` setting is used to control how invalid geometries are handled
when read from a `GeoPackage`.  By default, when an invalid geometry is encountered
`spyops` will raise an exception.  

In the case where an invalid geometry is encountered it is recommended to use the 
[`check_geometry`](https://github.com/realiii/spyops/wiki/Data-Management#check_geometry)` function
and the [`repair_geometry`](https://github.com/realiii/spyops/wiki/Data-Management#repair_geometry)` function
to find and resolve issues in the feature class.  This is the best option.

As an alternative, the `on_invalid` setting can be used, this can serve as a
quick way to ignore or fix issues on-the-fly but does not address underlying
geometry issues in the feature class.

```python
from fudgeo.enumeration import OnInvalid
from spyops.analysis import clip
from spyops.environment import ANALYSIS_SETTINGS, Setting
from spyops.environment.context import Swap

# set on_invalid option for a specific function call
with Swap(Setting.ON_INVALID, OnInvalid.fix):
    fc = clip(source, operator=operator, target=target)
```

## Coordinates
### Output Coordinate System
The `output_coordinate_system` setting can be used to specify the coordinate reference system (CRS) for the `target`
feature class.  The default is `None`, which means that the `target` feature class will have the CRS of the 
`source` feature class.

```python
from pyproj import CRS
from spyops.analysis import clip
from spyops.environment import ANALYSIS_SETTINGS, Setting
from spyops.environment.context import Swap

# set globally, can be set using a pyproj CRS, 
# fudgeo SpatialReferenceSystem object, or fudgeo FeatureClass object
ANALYSIS_SETTINGS.output_coordinate_system = CRS(4326) 
ANALYSIS_SETTINGS.output_coordinate_system = operator.spatial_reference_system 
ANALYSIS_SETTINGS.output_coordinate_system = source

# can clear the setting by using None
ANALYSIS_SETTINGS.output_coordinate_system = None

# or set via context during a function call
with Swap(Setting.OUTPUT_COORDINATE_SYSTEM, CRS(4326)):
    fc = clip(source, operator=operator, target=target)

# use None to ignore the current output_coordinate_system setting
with Swap(Setting.OUTPUT_COORDINATE_SYSTEM, None):
    fc = clip(source, operator=operator, target=target)
```

If the `source` and / or `operator` feature class(es) have different Spatial Reference Systems and 
`geographic_transformations` (see below) are not specified then a "best guess" will be made as to the transformation
needed to transform the `source` and / or `operator` feature class(es).  When a transformation guess is used, a 
warning will be shown that describes the guess.

### Geographic Transformations
The `geographic_transformations` setting can be used to specify transformations between coordinate systems and / or 
datums.  When transforming spatial data having different datums it is essential to use the grid files to ensure that 
the datum transformations are as accurate as possible.

Use the `pyproj` [sync](https://pyproj4.github.io/pyproj/stable/cli.html#Sub-commands)
to download grid files for geographic transformations.

```commandline
pyproj sync --verbose --all --include-already-downloaded --target-directory /Users/username/folder/grids
```

Once downloaded the grid files can be specified for use by `spyops` using the `configure_grids` function.

```python
from pathlib import Path
from spyops.crs.util import configure_grids

configure_grids(data_path=Path('/Users/username/folder/grids'))
```

Transformations can be specified `geographic_transformations` setting, transformations that apply to the 
Spatial Reference Systems of the `source`, `operator` feature classes and / or the `output_coordinate_system` will be
preferred when performing coordinate transformations.

```python
from pyproj import CRS, Transformer
from spyops.analysis import clip
from spyops.crs.transform import get_transforms
from spyops.crs.util import crs_from_srs
from spyops.environment import ANALYSIS_SETTINGS, Setting
from spyops.environment.context import Swap

output_crs = CRS(4326)
source_crs = crs_from_srs(source.spatial_reference_system)
# simple example using the suggested transformation, ensure always_xy is True
xform = Transformer.from_crs(source_crs, output_crs, always_xy=True, only_best=True)

with (Swap(Setting.OUTPUT_COORDINATE_SYSTEM, output_crs),
      Swap(Setting.GEOGRAPHIC_TRANSFORMATIONS, xform)):
    fc = clip(source, operator=operator, target=target)

# use the get_transforms function to understand if a transformation is required,
# access the best option (based on pyproj best available), or access all options
transformation = get_transforms(source, output_crs)
if transformation.is_required:
    if transformation.best:
        xforms = [transformation.best]
    else:
        xforms = [o.transformer for o in transformation.options]
else:
    xforms = None
with (Swap(Setting.OUTPUT_COORDINATE_SYSTEM, output_crs),
      Swap(Setting.GEOGRAPHIC_TRANSFORMATIONS, xforms)):
    fc = clip(source, operator=operator, target=target)
```

If no `geographic_transformations` are specified then a "best guess" will be made as to the transformation needed.
The "best guess" is "best" based on `pyroj` determination and if this does not exist (for example, a grid file is 
missing) then the first transformation in the list of available transformations is used.

### Extent
The `extent` setting can be used to restrict processing to a specific area of interest.  The `extent` limits the 
features used in processing, any feature that is within or touches the extent will be considered for processing, 
there is no clipping performed by the extent.  A coordinate reference system must be specified for the extent when 
using bounds or a polygon.

```python
from pyproj import CRS
from shapely.creation import box
from spyops.analysis import erase
from spyops.environment import ANALYSIS_SETTINGS, Extent, Setting
from spyops.environment.context import Swap

# extent can be specified using shapely polygon, a fudgeo feature class, or bounds 
extent = Extent(box(-120, 30, -100, 50, crs=CRS(4326)))
extent = Extent.from_feature_class(operator)
extent = Extent.from_bounds(-120, 30, -100, 50, crs=CRS(4326))

with Swap(Setting.EXTENT, extent):
    fc = erase(source=source, operator=operator, target=target)
```

## Geometry Dimensions
### XY Tolerance
In the dimension category, the `xy_tolerance` setting can be used to specify a tolerance value for XY coordinates.
The default for `xy_tolerance` is `None`, for the most part it is recommended to use the default unless you have a 
specific reason to change it, for example, if dealing with some dirty data or need to downgrade the data fidelity.

```python
from spyops.analysis import clip
from spyops.environment import ANALYSIS_SETTINGS, Setting
from spyops.environment.context import Swap

# set on the function call as an argument in units of the source coordinate reference system
fc = clip(source, operator=operator, target=target, xy_tolerance=0.001)

# or set globally (not recommended) in units of the source coordinate reference system
ANALYSIS_SETTINGS.xy_tolerance = 0.001 

# or set via context during a function call
with Swap(Setting.XY_TOLERANCE, 0.001):
    fc = clip(source, operator=operator, target=target)
```

The units of the `xy_tolerance` are interpreted as being the same as the coordinate reference system of the `source` 
feature class in the function call.  In situations where the `source` and / or `operator` units differ from one 
another or are different from the `output_coordinate_system` units, the `xy_tolerance` will be converted to the correct
units as based on the CRS of the `target` (either from `source` or from `output_coordinate_system`).
Be cautious when working with a mixture of different coordinate reference systems that have different units 
(e.g. metres, feet, US Survey Feet, decimal degrees, etc.).

### M/Z Options
The `output_m_option` and `output_z_option` settings can be used to control how M and Z values are handled in the 
output feature class based in the inputs. The `z_value` setting can be used to specify a constant Z 
value for the output feature class when z values are present or specified for output.  The `z_value` will only be used
to replace NaN values.

The defaults for `output_m_option` and `output_z_option` are `OutputMOption.SAME` and `OutputZOption.SAME` respectively.
`SAME` means that if an input feature class has M or Z values then the output feature class will have the same values.
Other options are `OutputMOption.ENABLED` / `OutputZOption.ENABLED`, which will enable M and Z values in the output 
feature class regardless of the M and Z settings in the input feature classes.  Similarly 
`OutputMOption.DISABLED` / `OutputZOption.DISABLED` will remove M and Z values from the output feature class.

```python
from spyops.analysis import clip
from spyops.environment import ANALYSIS_SETTINGS, Setting
from spyops.environment.context import Swap
from spyops.environment.enumeration import OutputMOption, OutputZOption

# set globally (disable to force into 2D)
ANALYSIS_SETTINGS.output_m_option = OutputMOption.DISABLED
ANALYSIS_SETTINGS.output_z_option = OutputZOption.DISABLED

# or set via context during a function call
with (Swap(Setting.OUTPUT_M_OPTION, OutputMOption.DISABLED), 
      Swap(Setting.OUTPUT_Z_OPTION, OutputZOption.DISABLED)):
    fc = clip(source, operator=operator, target=target)
```

## Workspace
In the workspace category are the `current_workspace` and `scratch_workspace` settings can be used to specify 
the current workspace for analysis operations. These settings allow you to control where intermediate and final 
results are stored during analysis tasks.  The main benefit of specifying a `current_workspace` is that it allows 
you use strings to specify feature classes and tables instead of fully hydrated `FeatureClass` and `Table` objects.
The `scratch_workspace` setting is used to specify a workspace for temporary results.

### Current Workspace
```python
from fudgeo import GeoPackage, FeatureClass
from spyops.analysis import clip
from spyops.environment import ANALYSIS_SETTINGS, Setting
from spyops.environment.context import Swap

# fully hydrated objects
gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']
operator = gpkg['index_a']
target = FeatureClass(geopackage=gpkg, name='clipped_hydro_a')
fc = clip(source, operator=operator, target=target)

# use strings instead of hydrated objects
gpkg = GeoPackage('/some/data/ntdb_zm.gpkg')
target = FeatureClass(geopackage=gpkg, name='clipped_hydro_a')
with Swap(Setting.CURRENT_WORKSPACE, gpkg):
    fc = clip('hydro_a', operator='index_a', target=target)
```

### Scratch Folder
The `scratch_folder` setting can be used to specify a temporary folder.  Not presently used by any internal operations.

```python
from pathlib import Path
from spyops.environment import ANALYSIS_SETTINGS, Setting
from spyops.environment.context import Swap

path = Path('/some/data')
with Swap(Setting.SCRATCH_FOLDER, path):
    ...
```

## Python
### except hook
In tracebacks from `spyops` functions there can be a large amount of internal frame reporting due to 
the use of validation decorators.  If this is problematic then the following except hook can be used 
(see example), this hook is not installed by default.

```python
import sys
from spyops.hook import validation_excepthook

sys.excepthook = validation_excepthook
```
