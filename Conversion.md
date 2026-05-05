## GeoPackage
### `table_to_geopackage`
Copy one or more tables into a GeoPackage.  

Feature classes can be included however no analysis settings or 
transformations are applied to the output.
```python
from fudgeo import GeoPackage, MemoryGeoPackage
from spyops.conversion import table_to_geopackage
from spyops.environment import Setting
from spyops.environment.context import Swap

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
mem = MemoryGeoPackage.create()
source = gpkg['hydro_a'], gpkg['hydro_zm_a']

with Swap(Setting.OVERWRITE, True):
    results = table_to_geopackage(source, geopackage=mem)
```
