### `densify`
Add points along line and polygon features.  This is an in place operation with no undo.

```python
from fudgeo import GeoPackage
from spyops.editing import densify, Metres

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

densify(source, distance=Metres(100))
```

### `generalize`
Performs a Douglas-Peucker simplification of line or polygon features using
the specified tolerance.  The simplification is performed in place with no undo.

```python
from fudgeo import GeoPackage
from spyops.editing import generalize, Metres

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['transmission_l']

generalize(source, tolerance=Metres(10))
```
