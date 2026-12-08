## Extract
### `clip`
Extracts features using the features of a polygon feature class. Extracted
features are cut along the edges of the operator polygons.

```python
from fudgeo import GeoPackage, FeatureClass, MemoryGeoPackage
from spyops.analysis import clip

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
mem = MemoryGeoPackage.create()
source = gpkg['hydro_a']
operator = gpkg['index_a'].copy(
    name='index_082J16_a', where_clause="""DATANAME = '082J16'""", geopackage=mem)
target = FeatureClass(geopackage=gpkg, name='clipped_hydro_a')

fc = clip(source, operator=operator, target=target)
```

### `select`
Select features from a feature class using a where clause (optional) and
write results to a target feature class.  Aliased as `extract_features`.

```python
from fudgeo import GeoPackage, FeatureClass
from spyops.analysis import select

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['structures_a']
target = FeatureClass(geopackage=gpkg, name='selected_structures_a')

fc = select(source, target=target, where_clause="""ENTITY = 'Golf course' AND VALDATE = 1987""")
```

### `split`
Extracts features for each polygon in the operator feature class and uses
values from the specified field to name the output feature classes.

```python
from fudgeo import GeoPackage
from spyops.analysis import split

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']
operator = gpkg['index_a']
output = GeoPackage.create('/another/path/hydro_split.gpkg')

fcs = split(source, operator=operator, field='DATANAME', geopackage=output)
```

### `split_by_attributes`
Split an input table or feature class by groups of attributes.

```python
from fudgeo import GeoPackage
from spyops.analysis import split_by_attributes

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['transmission_l']
output = GeoPackage.create('/another/path/transmission_split.gpkg')

fcs = split_by_attributes(source, group_fields=('ENTITY', 'CODE'), geopackage=output)
```

### `table_select`
Select rows from a table using a where clause (optional) and 
write results to a target table.  Aliased as `extract_rows`.

```python
from fudgeo import GeoPackage, Table
from spyops.analysis import table_select

gpkg = GeoPackage('/some/path/world_tables.gpkg')
source = gpkg['cities']
target = Table(geopackage=gpkg, name='cities_peru')

tbl = table_select(source, target=target, where_clause="""FIPS_CNTRY = 'PE'""")
```


## Overlay
### `count_overlapping_features`
Creates a planarized representation of the source feature class(es) with a
count of overlapping features and count of overlapping features class(es).
Optionally create an overlap table of cross-references between the
target feature class FID and the overlapping source features FID.


```python
from fudgeo import GeoPackage, FeatureClass, MemoryGeoPackage, Table
from spyops.analysis import count_overlapping_features

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
mem = MemoryGeoPackage.create()
source = gpkg['hydro_a'], gpkg['index_a']

target = FeatureClass(geopackage=gpkg, name='cof_a')
table = Table(geopackage=gpkg, name='overlaps')

fc, tbl = count_overlapping_features(source, target=target, overlap=table, min_count=2)
```

### `erase`
Removes the portion of the input feature class that overlaps with the
operator feature class.

```python
from fudgeo import GeoPackage, FeatureClass, MemoryGeoPackage
from spyops.analysis import erase

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
mem = MemoryGeoPackage.create()
source = gpkg['hydro_a']
operator = gpkg['index_a'].copy(
    name='index_082J16_a', where_clause="""DATANAME = '082J16'""", geopackage=mem)
target = FeatureClass(geopackage=gpkg, name='erased_hydro_a')

fc = erase(source, operator=operator, target=target)
```


### `identity`
Generates a new feature class representing all the input features and
for those that overlap the operator feature class will be adjusted based
on the intersection.  Attributes from the operator feature class will be
added to the output feature class.

```python
from fudgeo import GeoPackage, FeatureClass
from spyops.analysis import identity, AlgorithmOption, AttributeOption

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']
operator = gpkg['structures_a']

# all attributes
target = FeatureClass(geopackage=gpkg, name='sh_identity_a')
fc = identity(source, operator=operator, target=target)

# all attributes except the original FID columns will be copied to the output
target = FeatureClass(geopackage=gpkg, name='sh_identity_sans_a')
fc = identity(source, operator=operator, target=target, 
              attribute_option=AttributeOption.SANS_FID)

# algorithm options, applies source and operator
target = FeatureClass(geopackage=gpkg, name='sh_identity_classic_a')
fc = identity(source, operator=operator, target=target, 
              algorithm_option=AlgorithmOption.CLASSIC)
```


### `intersect`
Extracts the portion of the input feature class that overlaps with the
operator feature class.  Optionally, extends the output feature class
with attributes from the operator feature class.

```python
from fudgeo import GeoPackage, FeatureClass
from spyops.analysis import (
    intersect, AlgorithmOption, AttributeOption, OutputTypeOption)

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']
operator = gpkg['structures_a']

# all attributes and output will be polygon
target = FeatureClass(geopackage=gpkg, name='sh_intersection_a')
fc = intersect(source, operator=operator, target=target)

# only fid and output will be points for the intersections
target = FeatureClass(geopackage=gpkg, name='sh_intersection_only_pt')
fc = intersect(source, operator=operator, target=target,
               attribute_option=AttributeOption.ONLY_FID,
               output_type_option=OutputTypeOption.POINT)

# algorithm options, applies to polygon inputs (source / operator)
target = FeatureClass(geopackage=gpkg, name='sh_intersection_classic_a')
fc = intersect(source, operator=operator, target=target,
               algorithm_option=AlgorithmOption.CLASSIC)
```

### `symmetrical_difference`
Extracts the portion of the input feature class and operator feature class
that do not intersect.  Optionally, extends the output feature class
with attributes from the operator feature class.

```python
from fudgeo import GeoPackage, FeatureClass
from spyops.analysis import (
    symmetrical_difference, AlgorithmOption, AttributeOption)

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']
operator = gpkg['structures_a']

# inputs (source / operator) must have same geometry type (e.g. polygon)
target = FeatureClass(geopackage=gpkg, name='sh_sym_diff_a')
fc = symmetrical_difference(source, operator=operator, target=target)

# all attributes except the original FID columns will be copied to the output
target = FeatureClass(geopackage=gpkg, name='sh_sym_diff_sans_a')
fc = symmetrical_difference(source, operator=operator, target=target, 
                            attribute_option=AttributeOption.SANS_FID)

# algorithm options, applies to polygon inputs (source / operator)
target = FeatureClass(geopackage=gpkg, name='sh_sym_diff_classic_a')
fc = symmetrical_difference(source, operator=operator, target=target, 
                            algorithm_option=AlgorithmOption.CLASSIC)
```

### `union`
Combines the geometries from the source and operator feature classes into
a single output feature class. The output contains all features from both
inputs, with overlapping areas split into separate features. Optionally,
extends the output feature class with attributes from the operator feature
class. Only polygon geometry types are supported.

```python
from fudgeo import GeoPackage, FeatureClass
from spyops.analysis import (
    union, AlgorithmOption, AttributeOption)

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']
operator = gpkg['structures_a']

# inputs (source / operator) must have polygon geometry
target = FeatureClass(geopackage=gpkg, name='sh_union_a')
fc = union(source, operator=operator, target=target)

# all attributes except the original FID columns will be copied to the output
target = FeatureClass(geopackage=gpkg, name='sh_union_sans_a')
fc = union(source, operator=operator, target=target, 
           attribute_option=AttributeOption.SANS_FID)

# algorithm options, applies to polygon inputs (source / operator)
target = FeatureClass(geopackage=gpkg, name='sh_union_classic_a')
fc = union(source, operator=operator, target=target, 
           algorithm_option=AlgorithmOption.CLASSIC)
```

### `update`
Finds the intersection of the source and operator feature classes.  For the
intersecting features the source geometries are modified and the operator
features are added to the target geometries.  The target feature class
attribute table will only have columns that are common between the source
and the operator feature classes.

```python
from fudgeo import FeatureClass, GeoPackage
from spyops.analysis import update

gpkg = GeoPackage('/some/path/inputs.gpkg')
source = gpkg['intersect_holes_a']
operator = gpkg['intersect_holes_shifted_a']

target = FeatureClass(gpkg, name='sans_borders_a')
fc = update(source, operator=operator, target=target, keep_borders=False)
```


## Proximity
### `buffer`
Create polygons that are a specified distance around the input features.

```python
from fudgeo import FeatureClass, GeoPackage
from spyops.analysis import (
    BufferTypeOption, DecimalDegrees, DissolveOption,
    EndOption, Meters, SideOption, buffer)

gpkg = GeoPackage('../world_features.gpkg')

# buffer each polygon feature by distance stored in the LIN_UNIT field
source = gpkg['admin_a']
target = FeatureClass(geopackage=gpkg, name='buffered_admin_a')
areas = buffer(source, target=target, distance='LIN_UNIT')

# buffer each line feature by 250 meters on the right side of the line,
# group based on ISO_CC and RANK fields and dissolve based on the grouping
# buffers are calculated using geodesic techniques
source = gpkg['roads_l']
target = FeatureClass(geopackage=gpkg, name='grouped_roads_l')
grouped = buffer(
    source, target=target, distance=Meters(250),
    buffer_type=BufferTypeOption.GEODESIC, dissolve_option=DissolveOption.LIST,
    group_fields=['ISO_CC', 'RANK'], side_option=SideOption.RIGHT,
    end_option=EndOption.FLAT)

# buffer each point feature by 1 degree, dissolve all features into one polygon
source = gpkg['airports_p']
target = FeatureClass(geopackage=gpkg, name='circles_airport_p')
single = buffer(
    source, target=target, distance=DecimalDegrees(1),
    dissolve_option=DissolveOption.ALL)
```

The `distance` parameter can be input as a `LinearUnit`, `DecimalDegrees` or a `Field`.  The
following units are supported as input to `distance`:

- `DecimalDegrees` (aliased as `Degrees`)
- `FeetInternational` (aliased as `Feet`)
- `FeetUS` (aliased as `USSurveyFeet`)
- `Kilometers` (aliased as `Kilometres`)
- `Meters` (aliased as `Metres`)
- `MilesInternational` (aliased as `Miles`)
- `MilesUS` (aliased as `USSurveyMiles` and `StatuteMiles`)
- `NauticalMilesInternational` (aliased as `NauticalMiles`)
- `NauticalMilesUS` (aliased as `USNauticalMiles`)
- `YardsInternational` ate (aliased as `Yards`)
- `YardsUS` (aliased as `USSurveyYards`)


When the `distance` is specified using a `Field` (or the name of a field) then the `Field` must
have a numeric or text data type.  When the `Field` is numeric then the `distance` will be
interpreted as being the same units as the input feature class. For example, in a feature 
class with a Geographic Coordinthate System (GCS) the value of `0.1` in the `distance` field
will be interpreted as `0.1 Decimal Degrees` and translated to `DecimalDegrees(0.1)`. 

When the `Field` data type is text then the values in the field will be parsed into units. 
For example, the value of `1000 m` in the `distance` field will be translated to `Meters(1000)`.
The following unit names are supported:

- `DecimalDegrees`: dd, decimal degree, decimal degrees, decimal_degree, decimal_degrees, decimaldegree, decimaldegrees, deg, degree, degrees
- `FeetInternational`: feet, feet int, feet international, feet_int, feet_international, feetint, feetinternational, foot, foot int, foot international, foot_int, foot_international, footint, footinternational, ft
- `FeetUS`: feet us, feet_us, feetus, foot us, foot_us, footus, us feet, us foot, us survey feet, us survey foot, us_feet, us_foot, us_survey_feet, us_survey_foot, usfeet, usfoot, ussurveyfeet, ussurveyfoot
- `Kilometers`: kilometer, kilometers, kilometre, kilometres, km, kms
- `Meters`: m, meter, meters, metre, metres, ms
- `MilesInternational`: mi, mile, mile int, mile international, mile_int, mile_international, mileint, mileinternational, miles, miles int, miles international, miles_int, miles_international, milesint, milesinternational, statute mile, statute miles, statute_mile, statute_miles, statutemile, statutemiles
- `MilesUS`: mile us, mile_us, miles us, miles_us, milesus, mileus, us mile, us miles, us survey mile, us survey miles, us_mile, us_miles, us_survey_mile, us_survey_miles, usmile, usmiles, ussurveymile, ussurveymiles
- `NauticalMilesInternational`: nautical mile, nautical mile international, nautical miles, nautical miles international, nautical_mile, nautical_mile_international, nautical_miles, nautical_miles_international, nauticalmile, nauticalmileinternational, nauticalmiles, nauticalmilesinternational, nm
- `NauticalMilesUS`: nautical mile us, nautical miles us, nautical_mile_us, nautical_miles_us, nauticalmilesus, nauticalmileus, us nautical mile, us nautical miles, us_nautical_mile, us_nautical_miles, usnauticalmile, usnauticalmiles
- `YardsInternational`: yard, yard int, yard international, yard_int, yard_international, yardint, yardinternational, yards, yards int, yards international, yards_int, yards_international, yardsint, yardsinternational, yd, yds
- `YardsUS`: us survey yard, us survey yards, us yard, us yards, us_survey_yard, us_survey_yards, us_yard, us_yards, ussurveyyard, ussurveyyards, usyard, usyards, yard us, yard_us, yards us, yards_us, yardsus, yardus


The `buffer_type` option will be honored or ignored depending on the feature class 
coordinate reference system (CRS) and input `distance` type (Angular and/or Linear).

| CRS | Units   | Buffer Type | Mode     | Notes                                                              |
|-----|---------|-------------|----------|--------------------------------------------------------------------|
| GCS | Angular | Geodesic    | Geodesic | Equivalent distance calculated in meters for each feature          |
| GCS | Angular | Planar      | Planar   | Decimal Degree distance applied as is to each feature              |
| GCS | Linear  | Geodesic    | Geodesic | Distance converted to meters, applied in an equidistant projection |
| GCS | Linear  | Planar      | Geodesic | Distance converted to meters, applied in an equidistant projection |
| GCS | Mixed   | Geodesic    | Geodesic | Distance type mix, calculates distance for use in Geodesic         |
| GCS | Mixed   | Planar      | Geodesic | Distance type mix, calculates distance for use in Geodesic         |
| PCS | Angular | Geodesic    | Geodesic | Equivalent distance calculated in meters for each feature          |
| PCS | Angular | Planar      | Geodesic | Equivalent distance calculated in meters for each feature          |
| PCS | Linear  | Geodesic    | Geodesic | Distance converted to meters, applied in an equidistant projection |
| PCS | Linear  | Planar      | Planar   | Distance converted to CRS units, applied in feature class CRS      |
| PCS | Mixed   | Geodesic    | Geodesic | Distance type mix, calculates distance for use in Geodesic         |
| PCS | Mixed   | Planar      | Geodesic | Distance type mix, calculates distance for use in Geodesic         |


There are three possibilities for the `dissolve_option` parameter:

- `NONE` - each input feature gets its own output buffer (default)
- `LIST` - features are dissolved into groups based on the `group_fields` parameter
- `ALL` - dissolves all features into one feature


Support for `side_option` values varies by geometry type:

- `FULL` - buffer is created that surrounds the input feature, applies to all geometry types (default)
- `LEFT` - buffer is created on the topological left side only, applies to line features only
- `RIGHT` - buffer is created on the topological right side only, applies to line features only
- `ONLY_OUTSIDE` - the input feature is excluded from the output buffer, applies to polygons only

The `end_option` values available are:

- `ROUND` - rounded ends (default)
- `FLAT` - flat ends, available for all geometry types but only useful for line features
- `SQUARE` - squared ends


### `create_thiessen_polygons`
Create a feature class containing Thiessen polygons (aka Voronoi diagram)
based on a point feature class input.

```python
from fudgeo import FeatureClass
from spyops.analysis import create_thiessen_polygons

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['structures_p']

target = FeatureClass(geopackage=gpkg, name='thiessen_structures_a')
fc = create_thiessen_polygons(source, target=target, include_attributes=True)
```

### `generate_near_table`
Creates a table of proximity attributes measuring from the source feature
class to the operator feature classes.  Table includes source feature
identifier and operator feature identifiers, feature class name, coordinates
of the nearest point on the feature, the distance to the feature, and
the angle to the feature.

Default is to return only the nearest operator feature for each source
feature (e.g. closest_count=1).  Set closest_count=None to return all
operator features within the search radius or use another number to
return a subset of operator features within the search radius (e.g.
closest_count=5 will return the 5 nearest operator features).


```python
from fudgeo import FeatureClass, GeoPackage, Table
from spyops.analysis import LengthUnit, SearchRadiusOption, Meters, generate_near_table

gpkg = GeoPackage('../ntdb_zm.gpkg')

source = gpkg['toponymy_p']
target = Table(name='topo_nearest', geopackage=gpkg)
# exclusively find the closest feature within the same feature class
# using a maximum of 1000 meter search radius
tbl = generate_near_table(
    source, operator=source, target=target, search_radius=Meters(1000), 
    search_option=SearchRadiusOption.GEODESIC)

source = gpkg['toponymy_6654_p']
operator = gpkg['hydro_lcc_a']
target = Table(name='topo_hydro_nearest', geopackage=gpkg)
# find the 5 closest features within the hydro_lcc_a feature class, report
# distances in international feet
tbl = generate_near_table(
    source, operator=operator, target=target, closest_count=5, 
    search_option=SearchRadiusOption.PLANAR, length_unit=LengthUnit.FEET)
```

### `multiple_buffer`
Generate polygons around the input features using the input distances.  The
polygons can be created as overlapping or non-overlapping. For polygon feature 
classes the input feature can be removed from the buffer by using the 
`only_outside` option set to `True`.


```python
from fudgeo import FeatureClass, GeoPackage
from spyops.analysis import BufferTypeOption, DistanceUnit, multiple_buffer

gpkg = GeoPackage('../world_features.gpkg')

source = gpkg['admin_a']
target = FeatureClass(geopackage=gpkg, name='buffered_admin_a')
# buffer each polygon feature by distances in kilometers, negative distances
# will buffer the feature inside the polygon
distances = [-20, -10, 0, 10, 20, 35, 50]
rings = multiple_buffer(
    source, target=target, field_name='BUFF_DIST', 
    distance_unit=DistanceUnit.KILOMETERS, distances=distances,  
    buffer_type=BufferTypeOption.GEODESIC,
    overlapping=False, only_outside=True)


source = gpkg['airports_p']
target = FeatureClass(geopackage=gpkg, name='circles_airport_p')
# buffer each point by distances in miles
rings = multiple_buffer(
    source, target=target, distance_unit=DistanceUnit.MILES, distances=[20, 35, 50],  
    buffer_type=BufferTypeOption.GEODESIC, overlapping=False)
```

### `near`
Adds proximity attributes to a feature class that capture the nearest
feature from another feature class along with coordinates of the nearest
point on that feature, the distance to the feature, and the angle to
the nearest feature.


```python
from fudgeo import FeatureClass, GeoPackage
from spyops.analysis import LengthUnit, SearchRadiusOption, Meters, near

gpkg = GeoPackage('../ntdb_zm.gpkg')

source = gpkg['toponymy_p']
# exclusively find the closest feature within the same feature class
# using a maximum of 1000 meter search radius
near(source, operator=source, search_radius=Meters(1000), 
     search_option=SearchRadiusOption.GEODESIC)

source = gpkg['toponymy_6654_p']
operator = gpkg['hydro_lcc_a']
# find the closest feature within the hydro_lcc_a feature class, report
# distances in international feet
near(source, operator=operator, search_option=SearchRadiusOption.PLANAR, 
     length_unit=LengthUnit.FEET)
```

## Statistics
### `frequency`
Calculate the frequency of unique field values from a table or feature class.  
Optionally, add summary statistics.

```python
from fudgeo import GeoPackage, Table
from spyops.analysis import Sum, frequency

gpkg = GeoPackage('../world_features.gpkg')

source = gpkg['admin_a']
target = Table(geopackage=gpkg, name='stats')

tbl = frequency(source, target=target, group_fields=['COUNTRY', 'ADMINTYPE'], 
                stats_fields=Sum('Shape_Area'))
```

For supported statistics refer to the [`statistics`](https://github.com/realiii/spyops/wiki/Analysis#statistics-1) function.

### `statistics`
Calculate summary statistics for selected fields in a table or feature class.  
Optionally, perform summary statistics on groups of records using one or more fields.

```python
from fudgeo import GeoPackage, Table
from spyops.analysis import Average, Mode, statistics

gpkg = GeoPackage('../world_features.gpkg')

source = gpkg['admin_a']
target = Table(geopackage=gpkg, name='stats')

tbl = statistics(source, target=target, group_fields=['ISO_CC', 'ISO_SUB'], 
                 stats_fields=[Average('LAND_RANK'), Mode('DISPUTED')])
```

The following statistics are supported for numeric fields:

- `Average` (aliased as `Avg` and `Mean`)
- `CountOutlier` (aliased as `Outliers`)
- `FirstQuartile` (aliased as `Q1`)
- `InterquartileRange` (aliased as `IQR`)
- `Kurtosis` (aliased as `Kurt`)
- `Median`
- `Range`
- `Skewness` (aliased as `Skew`)
- `StandardDeviation` (aliased as `StdDev`)
- `Summation` (aliased as `Sum`)
- `ThirdQuartile` (aliased as `Q3`)
- `Variance` (aliased as `Var`)
- `Variation` (aliased as `CV` and `CoefficientOfVariation`)

The following statistics are supported for date fields:

- `Average` (aliased as `Avg` and `Mean`)
- `CountOutlier` (aliased as `Outliers`)
- `FirstQuartile` (aliased as `Q1`)
- `Median`
- `Range`
- `ThirdQuartile` (aliased as `Q3`)

And the following statistics are supported for all field types:

- `Concatenate` (aliased as `Concat`)
- `Count`
- `CountNonNull`
- `CountNull`
- `First`
- `Last`
- `LeastCommon` (aliased as `Least`)
- `Maximum` (aliased as `Max`)
- `Minimum` (aliased as `Min`)
- `Mode` (aliased as `MostCommon` and `Most`)
- `Unique`


### `summarize_within`
Overlay a polygon feature class with an operator feature class to generate
a summary of the feature count (all geometry types), point count (points),
length (lines and polygons), and area (polygons) within each source polygon.

Optionally, include attribute field statistics in the output feature class
based on specified statistics fields.

Optionally, create a table which summarizes the stats field based on
source polygons and a field specified from the operator feature class.
Field statistics, if provided, will be calculated per polygon and field
value combination.  Feature counts and geometry attributes will also
be included in the table.


```python
from fudgeo import FeatureClass, GeoPackage, Table
from spyops.analysis import First, LengthUnit, summarize_within

gpkg = GeoPackage('../world_features.gpkg')

source = gpkg['admin_a']
operator = gpkg['airports_p']
target = FeatureClass(geopackage=gpkg, name='summary_a')
target_table = Table(geopackage=gpkg, name='stats_iso_cc')

fc, tbl = summarize_within(
    source, operator=operator, target=target, keep_all=False, 
    stats_fields=[First('NAME')], field='ISO_CC', target_table=target_table)
```

For supported statistics refer to the [`statistics`](https://github.com/realiii/spyops/wiki/Analysis#statistics-1) function.

### `tabulate_intersection`
Perform an intersection of the source and operator feature classes,
grouping the source by group fields and the operator by class fields.
Generate a table of the intersection results that includes geometry
attributes, counts, and statistics from the operator feature class.


```python
from fudgeo import GeoPackage, Table
from spyops.analysis import First, LengthUnit, tabulate_intersection

gpkg = GeoPackage('../world_features.gpkg')

source = gpkg['admin_a']
operator = gpkg['railroads_l']
target = Table(geopackage=gpkg, name='stats')

tbl = tabulate_intersection(
    source, operator=operator, target=target, 
    group_fields=['ISO_CC', 'ISO_SUB'], class_fields=['RR_FEATURE'],
    stats_fields=[First('NAME1')], length_unit=LengthUnit.MILES)
```

For supported statistics refer to the [`statistics`](https://github.com/realiii/spyops/wiki/Analysis#statistics-1) function.
