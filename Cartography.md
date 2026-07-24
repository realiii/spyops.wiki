## Generalization
### `simplify_line`
Removes vertices from line features while retaining overall line shape
based on the specified tolerance.

```python
from fudgeo import FeatureClass, GeoPackage
from spyops.cartography import Meters, simplify_line

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['topography_z_l']
target = FeatureClass(gpkg, name='simplified_contours_l')

fc = simplify_line(source, target=target, tolerance=Meters(100))
```
