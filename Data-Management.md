## Features
### `multipart_to_singlepart`
Generates a feature class with single-part geometries by splitting
multipart input features.  A column named `ORIG_FID` is added to the output
feature class to track the original feature identifier.

```python
from fudgeo import GeoPackage, FeatureClass
from spyops.management.features import multipart_to_singlepart
from spyops.shared.enumeration import AlgorithmOption, AttributeOption

gpkg = GeoPackage('/some/path/ntdb_zm_small.gpkg')
source = gpkg['structures_zm_ma']

# output will be single-part features
target = FeatureClass(geopackage=gpkg, name='structures_explode_zm_a')
fc = multipart_to_singlepart(source, target=target)
assert source.is_multi_part is True
assert fc.is_multi_part is False
```

## Feature Class

## Fields

## General

## Indexes

## Table
