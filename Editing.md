### `densify`
Add points along line and polygon features.  This is an in place operation with no undo.

```python
from fudgeo import GeoPackage
from spyops.editing import densify, Metres

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

densify(source, distance=Metres(100))
```

### `erase_point`
Delete points from the source feature class that intersect the polygons of the 
operator feature class (remove_inside=True e.g. erase) or that are completely outside
the operator feature class (remove_inside=False e.g. clip).

```python
from fudgeo import GeoPackage, MemoryGeoPackage
from spyops.editing import erase_point

mem = MemoryGeoPackage.create()
gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['structures_p']
operator = gpkg['index_a'].copy(
    'selected_index_a', geopackage=mem, where_clause="""FID IN (1, 5)""")

erase_point(source, operator=operator, remove_inside=True)
```

### `flip`
Reverse the point order for line features.  This is an in place operation with no undo.

```python
from fudgeo import GeoPackage
from spyops.editing import flip

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['transmission_zm_l']

flip(source)
```

### `generalize`
Performs a Douglas-Peucker simplification of line or polygon features using
the specified tolerance.  This is an in place operation with no undo.

```python
from fudgeo import GeoPackage
from spyops.editing import generalize, Metres

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['transmission_l']

generalize(source, tolerance=Metres(10))
```
