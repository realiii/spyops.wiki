## Features
### `delete_features`
Deletes features from a feature class based on an optional where clause.
If no where clause is provided, all features will be deleted from the feature
class while preserving the schema and structure. This function modifies the
input feature class in place and returns the modified feature class object.

```python
from fudgeo import GeoPackage
from spyops.management.features import delete_features

gpkg = GeoPackage('/some/path/ntdb_zm_small.gpkg')
source = gpkg['hydro_a']

delete_features(source, where="""ENTITY_NAME = 'Lake, isolated'""")
```

### `multipart_to_singlepart`
Generates a feature class with single-part geometries by splitting
multipart input features.  A column named `ORIG_FID` is added to the output
feature class to track the original feature identifier.

```python
from fudgeo import GeoPackage, FeatureClass
from spyops.management.features import multipart_to_singlepart

gpkg = GeoPackage('/some/path/ntdb_zm_small.gpkg')
source = gpkg['structures_zm_ma']

# output will be single-part features
target = FeatureClass(geopackage=gpkg, name='structures_explode_zm_a')
fc = multipart_to_singlepart(source, target=target)
assert source.is_multi_part is True
assert fc.is_multi_part is False
```

## Feature Class
### `create_feature_class`
Creates a new feature class in a GeoPackage with a specified geometry type,
spatial reference system, and optional fields. The function initializes an
empty feature class with the provided schema definition. If no fields are
specified, only the default geometry field and primary key will be created. 

```python
from fudgeo import Field, GeoPackage
from fudgeo.enumeration import FieldType, ShapeType
from pyproj import CRS
from spyops.crs.util import srs_from_crs
from spyops.management.feature_class import create_feature_class

gpkg = GeoPackage('/some/path/data.gpkg')
srs = srs_from_crs(CRS(4326))

fc = create_feature_class(
    geopackage=gpkg, name='fire_hydrants_p', srs=srs, 
    shape_type=ShapeType.point, z_enabled=True,
    fields=[Field(name='ID', data_type=FieldType.integer), 
            Field(name='COLOR', data_type=FieldType.text)], 
)
```

### `recalculate_feature_class_extent`
Recalculates the extent of a feature class based on the geometry of its
features. This function updates the extent metadata of the feature class
in place and returns the modified feature class object.

```python
from fudgeo import GeoPackage
from spyops.management.feature_class import recalculate_feature_class_extent

gpkg = GeoPackage('/some/path/ntdb_zm_small.gpkg')
source = gpkg['hydro_a']
print(source.extent)
# (nan, nan, nan, nan)

recalculate_feature_class_extent(source)
print(source.extent)
# (-114.5, 51, -114, 51.25)
```

## Fields

## General

## Indexes

## Table
