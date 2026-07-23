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
