## Features
### `add_xy_coordinates`
Adds `POINT_X` and `POINT_Y` fields to a feature class.  Adds a `POINT_Z` field
when the feature class is Z enabled and `POINT_M` field when the feature class is 
M enabled.  If the feature class already contains these fields, then the values 
in these fields will be updated.

XY and Z values will be in the coordinate system of the feature class or
the output coordinate system when set.

```python
from fudgeo import GeoPackage
from spyops.management import add_xy_coordinates, WeightOption

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')

# NOTE two dimensional based centroid
add_xy_coordinates(gpkg['transmission_l'], weight_option=WeightOption.TWO_D)

# NOTE Z dimension used when determining centroid, best for 3D 
#  features and features with vertical sections
add_xy_coordinates(gpkg['transmission_z_l'], weight_option=WeightOption.THREE_D)
```

### `adjust_3d_z`
Adjust the Z values in 3D features using the specified adjuster function.
Use the optional where clause to filter features to be adjusted.

```python
from fudgeo import GeoPackage
from spyops.management import adjust_3d_z

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_zm_a']

def change(zs):
    """
    Increase Z values by 12.345 and negate
    """
    return -(zs + 12.345)

adjust_3d_z(source, adjuster=change, where_clause="""FID <= 10""")
```

### `bearing_distance_to_line`
Create a line feature class from the source table or feature class using
the input parameters for XY location, distance, and bearing.  The generated
lines are built using the specified path option and in the specified
coordinate system.  The PLANAR path option is only applicable to projected
coordinate systems.

```python
from fudgeo import FeatureClass, GeoPackage
from pyproj import CRS
from spyops.management import (
    AngleUnit, BearingPathOption, LengthUnit, bearing_distance_to_line)

gpkg = GeoPackage('/some/path/geodesic.gpkg')
source = gpkg['survey_data_table']
target = FeatureClass(gpkg, name='survey_l')

fc = bearing_distance_to_line(
    source, target=target, x_field='LON', y_field='LAT', distance_field='DIST',
    bearing_field='BEAR', distance_unit=LengthUnit.KILOMETERS,
    bearing_unit=AngleUnit.DEGREES, path_option=BearingPathOption.GEODESIC,
    coordinate_system=CRS(4326))
```

### `calculate_geometry_attributes`
Calculates geometry attributes for a feature class.  Options vary based on
the geometry type and dimensionality of the geometry, that is, does the
geometry have Z and / or M values.  Geometry attributes will be
calculated using the feature class's coordinate reference system
or the output coordinate system when set.

```python
from fudgeo import Field, GeoPackage
from fudgeo.enumeration import FieldType
from pyproj import CRS
from spyops.environment import Setting
from spyops.environment.context import Swap
from spyops.management import (
    calculate_geometry_attributes, GeometryAttribute, LengthUnit)

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['transmission_l']

field = Field('LENGTH', data_type=FieldType.real)
source.add_fields([field])

with Swap(Setting.OUTPUT_COORDINATE_SYSTEM, CRS(2955)):
    calculate_geometry_attributes(
        source, field=field, geometry_attribute=GeometryAttribute.LENGTH, 
        length_unit=LengthUnit.FEET_US)
```

### `check_geometry`
Check geometries in a feature class for errors.  The checks performed vary
based on the geometry type and dimensionality of the geometry, that is,
whether the geometry is a point, line, or polygon, and whether it has Z
values and M values.  The results are written to a table.

It is ok to specify a check option that does not apply to the geometry,
it will be ignored.  The following checks are available:

- **EXTENT**: checks if the feature class metadata extent is set and matches the geometry extent
- **EMPTY**: checks if the geometry is empty
- **EMPTY_PART**: checks if any part of the geometry is empty, this is applied
  to multipart geometries only
- **EMPTY_POINT**: checks if any point in the geometry is empty
- **POINT_COUNT**: checks if the number of points in the geometry is valid,
  for lines this is 2 and for polygons this is 3
- **EMPTY_RING**: checks if any ring in a polygon geometry is empty
- **ORIENTATION**: checks if the polygon geometry has a valid orientation
- **UNCLOSED**: checks if the polygon geometry is closed
- **SELF_INTERSECTION**: checks if the polygon geometry has self-intersections
- **OUTSIDE_RING**: checks if the polygon geometry has rings that are
  outside the exterior ring
- **OVERLAP_RING**: checks if the polygon geometry has rings that overlap
- **NAN_Z**: checks if the geometry has any Z values that are NaN
- **NAN_M**: checks if the geometry has any M values that are NaN
- **REPEATED_XY**: checks if the geometry has any repeated XY coordinates, the
  xy tolerance is used to determine if two points are considered the same,
  if not set, then the xy tolerance is set 1e-8
- **REPEATED_M**: checks if the geometry has any repeated M values
- **MISMATCH_Z**: checks if the geometry has different Z values for the same XY
- **MISMATCH_M**: checks if the geometry has different M values for the same XY

The default checks are: EXTENT, EMPTY, EMPTY_PART, EMPTY_RING, EMPTY_POINT,
NAN_Z, NAN_M, REPEATED_XY, REPEATED_M, MISMATCH_Z, and MISMATCH_M.

```python
from fudgeo import GeoPackage, Table
from spyops.management import GeometryCheck, check_geometry

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['transmission_zm_l']

# use OR operator to combine checks to be performed
options = GeometryCheck.EMPTY | GeometryCheck.EMPTY_POINT | GeometryCheck.NAN_Z

target = Table(geopackage=gpkg, name='cg_results')
tbl = check_geometry(source, target=target, check_options=options, xy_tolerance=1e-6)
```

### `copy_features`
Copies features from one feature class to another using an optional where clause.

```python
from fudgeo import GeoPackage, FeatureClass
from spyops.management import copy_features

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['structures_a']
target = FeatureClass(geopackage=gpkg, name='copy_structures_a')

where_clause = """ENTITY = 'Golf course' AND VALDATE = 1987"""
fc = copy_features(source, target=target, where_clause=where_clause)
```

### `delete_features`
Deletes features from a feature class based on an optional where clause.
If no where clause is provided, all features will be deleted from the feature
class while preserving the schema and structure. This function modifies the
input feature class in place and returns the modified feature class object.

```python
from fudgeo import GeoPackage
from spyops.management import delete_features

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

delete_features(source, where_clause="""ENTITY_NAME = 'Lake, isolated'""")
```

### `feature_envelope_to_polygon`
Create a polygon feature class where each polygon represents the extent of
the feature (or the parts) in the source feature class coordinate reference
system or in the Output Coordinate System via Settings.

```python
from fudgeo import FeatureClass, GeoPackage
from spyops.management import feature_envelope_to_polygon

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['transmission_ml']

target = FeatureClass(geopackage=gpkg, name='envelope_a')
fc = feature_envelope_to_polygon(source=source, target=target, as_multi_part=True)
```

### `feature_to_line`
Creates a feature class containing lines generated from the intersections
of input line features and / or the boundary of polygon features

```python
from fudgeo import FeatureClass, GeoPackage
from spyops.management import feature_to_line

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['index_a'], gpkg['structures_a']

target = FeatureClass(geopackage=gpkg, name='combo_l')
fc = feature_to_line(source=source, target=target, xy_tolerance=10**-6)
```

### `feature_to_point`
Create a feature class containing points which represent the centroid of
each input feature or a point located inside each input feature.

```python
from fudgeo import FeatureClass, GeoPackage
from spyops.management import feature_to_point

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['transmission_ml']

target = FeatureClass(geopackage=gpkg, name='inside_p')
fc = feature_to_point(source=source, target=target, inside=True)
```

### `feature_to_polygon`
Creates a feature class containing polygons generated from enclosed areas
defined by the features of input line and / or polygon features. Optionally, 
adds attributes to the generated polygons based on the label point feature class.

```python
from fudgeo import FeatureClass, GeoPackage
from spyops.management import feature_to_polygon

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['index_a'], gpkg['structures_a']

target = FeatureClass(geopackage=gpkg, name='combo_a')
fc = feature_to_polygon(source=source, target=target, xy_tolerance=10**-6)
```

### `feature_vertices_to_points`
Create a feature class from the vertices of a feature class based on the
specified point type.

```python
from fudgeo import FeatureClass, GeoPackage
from spyops.management import feature_vertices_to_points, PointTypeOption

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['transmission_ml']

target = FeatureClass(geopackage=gpkg, name='both_ends_p')
fc = feature_vertices_to_points(source=source, target=target, 
                                point_type=PointTypeOption.BOTH_ENDS)
```

### `geodetic_densify`
Create a feature class in which the segments of source lines or polygons
are densified based on a specified geodetic path algorithm.  Densified
points are placed approximately at the specified distance between the
segment start and end points.

```python
from fudgeo import GeoPackage, FeatureClass
from spyops.management import GeodeticPathOption, Miles, geodetic_densify

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['transmission_l']

# use geodesic paths approximate every 10 miles along the lines
target = FeatureClass(geopackage=gpkg, name='transmission_geo_l')
fc = geodetic_densify(source, target=target, 
                      path_option=GeodeticPathOption.GEODESIC, 
                      distance=Miles(10))
```

### `minimum_bounding_geometry`
Create a feature class containing polygons which represent the specified
minimum bounding geometry type around each input feature, all input 
features, or for a group of input features based on group option and 
optional group fields.

```python
from fudgeo import GeoPackage, FeatureClass
from spyops.management import GroupOption, MinimumGeometryOption, minimum_bounding_geometry

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['transmission_ml']

# generate a single convex hull around all the transmission features
target = FeatureClass(geopackage=gpkg, name='bounding_a')
fc = minimum_bounding_geometry(
  source, target=target, add_geometric_attributes=True,
  geometry_type=MinimumGeometryOption.CONVEX_HULL,
  group_option=GroupOption.ALL)
```

### `multipart_to_singlepart`
Generates a feature class with single-part geometries by splitting
multipart input features.  A column named `ORIG_FID` is added to the output
feature class to track the original feature identifier.

```python
from fudgeo import GeoPackage, FeatureClass
from spyops.management import multipart_to_singlepart

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['structures_zm_ma']

# output will be single-part features
target = FeatureClass(geopackage=gpkg, name='structures_explode_zm_a')
fc = multipart_to_singlepart(source, target=target)
assert source.is_multi_part is True
assert fc.is_multi_part is False
```

### `points_to_line`
Create a line feature class from the points in a feature class based on 
specified grouping (one or more fields).  Optionally, sort the points by 
one or more fields.  Add attributes to the line features using the 
specified attribute source option.  Lines can be generated as segments (two point) 
or continuous and be closed or open.


```python
from fudgeo import FeatureClass, GeoPackage
from spyops.management import Ascending, AttributeSource, points_to_line

gpkg = GeoPackage('/some/path/inputs.gpkg')
source = gpkg['river_p']

target = FeatureClass(geopackage=gpkg, name='river_l')
fc = points_to_line(source, target=target, group_fields=('NAME', 'SYSTEM'),
                    sort_fields=Ascending('vertex_index'), 
                    close_line=False, construct_continuous=True,
                    attribute_source=AttributeSource.BOTH)
```

### `polygon_to_line`
Create a line feature class from the rings of polygon features.

```python
from fudgeo import FeatureClass, GeoPackage
from spyops.management import polygon_to_line

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

target = FeatureClass(geopackage=gpkg, name='rings_l')
fc = polygon_to_line(source=source, target=target)
```

### `repair_geometry`
Repairs geometries in a feature class.  The repairs performed vary based
on the geometry type.  The repairs performed:

- **EMPTY**: drops empty features (if drop_empty=True), sets to empty otherwise
- **EMPTY_POINT**: removes empty points (i.e., XY values are NaN), removing
  points may cause emptiness in rings, parts, and / or geometries
- **EMPTY_PART**: removes empty parts from multipart geometries
- **EMPTY_RING**: checks if any ring in a polygon geometry is empty
- **POINT_COUNT**: applies to lines and polygons, lines must have at least 2
  points and polygons 3 points, fixes are attempted, but bad point count
  will likely result in an empty geometry.
- **UNCLOSED**: ensures polygon rings are closed
- **ORIENTATION**: corrects the orientation for rings in a polygon
- **SELF_INTERSECTION**: fixes self-intersections as best as possible, this
  is best handled as a manual edit
- **OUTSIDE_RING**: fixes this configuration as best as possible, this
  is best handled as a manual edit
- **OVERLAP_RING**: fixes overlaps as best as possible, this is best handled
  as a manual edit
- **EXTENT**: updates the feature class extent to match the geometry extent


```python
from fudgeo import GeoPackage, FeatureClass
from spyops.management import repair_geometry

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['structures_zm_ma']

repair_geometry(source, drop_empty=False)
```

### `split_line_at_point`
Split line features based on intersection and/or distance to point features.
When distance is specified all the points within that distance from a line
are used to split the line.  When distance is not specified (e.g. None)
only the closest point to each line is used.  When distance is 0 then only
the points that intersect the line are used.

```python
from fudgeo import FeatureClass, GeoPackage
from spyops.management import split_line_at_point

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['transmission_l']
operator = gpkg['toponymy_p']
target = FeatureClass(geopackage=gpkg, name='splits_l')

fc = split_line_at_point(source=source, operator=operator, target=target, distance='100 Metres')
```

### `split_line_at_vertices`
Create a feature class by splitting line or polygon features into line
segments at each vertice.

```python
from fudgeo import FeatureClass, GeoPackage
from spyops.management import split_line_at_vertices

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['transmission_ml']

target = FeatureClass(geopackage=gpkg, name='segments_l')
fc = split_line_at_vertices(source=source, target=target)
```

### `table_to_ellipse`
Create a feature class containing ellipse geometries as defined by
the input parameters of center X and center Y, semi major and semi minor
axes, and bearing angle.  The PLANAR option is only available when the
coordinate system is a projected coordinate system.


```python
from fudgeo import FeatureClass, GeoPackage
from pyproj import CRS
from spyops.management import (
    AngleUnit, BufferTypeOption, EllipseGeometryType, LengthUnit)

gpkg = GeoPackage('/some/path/geodesic.gpkg')
source = gpkg['ellipse_table']
target = FeatureClass(gpkg, name='ell_a')

table_to_ellipse(source, target=target, x_field='LON', y_field='LAT',
                 major_field='MAJOR', minor_field='MINOR',
                 distance_unit=LengthUnit.METERS,
                 bearing_field='BEAR', bearing_unit=AngleUnit.DEGREES, 
                 buffer_type=BufferTypeOption.GEODESIC,
                 geometry_type=EllipseGeometryType.POLYGON,
                 coordinate_system=CRS(4326))
```

### `unsplit_line`
Join line features that have coincident end points.  Optionally perform
the operation within a group of lines based one or more group fields and
generate statistics for attributes.


```python
from fudgeo import FeatureClass, GeoPackage
from spyops.environment import Setting
from spyops.environment.context import Swap
from spyops.management import Average, Concatenate, unsplit_line

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
target = FeatureClass(geopackage=gpkg, name='joined_l')

fields = 'ENTITY', 'ENTITY_NAME', 'DATANAME'
statistics = Average('ACCURACY'), Concatenate('CODE')

with Swap(Setting.CURRENT_WORKSPACE, gpkg):
    unsplit_line('transmission_l', target=target, group_fields=fields, statistics=statistics)
```

### `xy_table_to_point`
Converts a table with XY coordinates into a point feature class.  Optionally
allows for Z and / or M values to be added to each point.  The input fields
for XY (and Z / M) must be numeric, fields from the input table will be
added to the output feature class.

The output feature class will be in the specified coordinate reference
system or will be transformed to the specified coordinate reference
into the analysis settings output coordinate reference system.

```python
from fudgeo import GeoPackage, FeatureClass
from pyproj import CRS
from spyops.environment import Extent, Setting
from spyops.environment.context import Swap
from spyops.management import xy_table_to_point

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['xyzm_table']

crs = CRS(4617)
target = FeatureClass(geopackage=gpkg, name='out_points')

with (Swap(Setting.OUTPUT_COORDINATE_SYSTEM, CRS(32611)),
      Swap(Setting.EXTENT, Extent.from_bounds(-114, 50, -113, 51, crs=crs))):
    fc = xy_table_to_point(
        source, target=target, coordinate_system=crs,
        x_field='x_coord', y_field='y_coord')
```

### `xy_to_line`
Converts a table with Start XY and End XY coordinates into a line feature
class.  The input fields for XY must be numeric, fields from the input
table will be added to the output feature class.  The output feature
class will be in the specified coordinate reference system.

The line type option determines the type of line that is created.  The
point count specifies the number of additional points to be created
along the line in addition to the start and end points.


```python
from fudgeo import GeoPackage, FeatureClass
from pyproj import CRS
from spyops.management import xy_to_line, LineTypeOption

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['line_xy_table']

target = FeatureClass(geopackage=gpkg, name='out_lines')

crs = CRS(4617)
fc = xy_to_line(source, target=target, coordinate_system=crs, 
                start_x_field='start_x', start_y_field='start_y', 
                end_x_field='end_x', end_y_field='end_y', 
                line_type=LineTypeOption.GEODESIC, point_count=5)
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
from spyops.management import create_feature_class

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
from spyops.management import recalculate_feature_class_extent

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']
print(source.extent)
# (nan, nan, nan, nan)

recalculate_feature_class_extent(source)
print(source.extent)
# (-114.5, 51, -114, 51.25)
```

## Fields
### `add_field`
Adds one or more fields to an existing feature class or table. Field definitions 
can be provided as a list of `Field` and / or derived from the fields of existing
tables and / or feature classes.  If field names are repeated, only the first
definition is used.

```python
from fudgeo import Field, GeoPackage
from fudgeo.enumeration import FieldType
from spyops.management import add_field

gpkg = GeoPackage('/some/path/world_tables.gpkg')
admin = gpkg['admin']

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

fields = [Field(name='STATUS', data_type=FieldType.text, alias='Quality Assurance Status'), 
          Field(name='YEAR', data_type=FieldType.integer, alias='Aerial Photo Year')]
add_field(source, fields=fields, elements=[admin])
```

### `add_gps_metadata_fields`
Add GNSS GPS Metadata fields to a Feature Class, if a field name already
exists in the Feature Class, it is not overwritten.  If not already
enabled, the Schema Extension is enabled in the GeoPackage.

```python
from fudgeo import GeoPackage
from spyops.management import add_gps_metadata_fields

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

add_gps_metadata_fields(source)
```

The following fields are added to all feature classes regardless of geometry type:

| Name                      | Alias                           | Type     |
|---------------------------|---------------------------------|----------|
| `GNSS_POSITIONSOURCETYPE` | Position Source Type            | TEXT     |
| `GNSS_RECEIVER`           | Receiver Name                   | TEXT     |
| `GNSS_LATITUDE`           | Latitude                        | REAL     |
| `GNSS_LONGITUDE`          | Longitude                       | REAL     |
| `GNSS_ALTITUDE`           | Altitude                        | REAL     |
| `GNSS_H_RMS`              | Horizontal Accuracy (m)         | REAL     |
| `GNSS_V_RMS`              | Vertical Accuracy (m)           | REAL     |
| `GNSS_FIXDATETIME`        | Fix Time                        | DATETIME |
| `GNSS_FIXTYPE`            | Fix Type                        | TEXT     |
| `GNSS_CORRECTIONAGE`      | Correction Age                  | REAL     |
| `GNSS_STATIONID`          | Station ID                      | INTEGER  |
| `GNSS_NUMSATS`            | Number of Satellites            | INTEGER  |
| `GNSS_PDOP`               | PDOP                            | REAL     |
| `GNSS_HDOP`               | HDOP                            | REAL     |
| `GNSS_VDOP`               | VDOP                            | REAL     |
| `GNSS_DIRECTION`          | Direction of travel (°)         | REAL     |
| `GNSS_SPEED`              | Speed (km/h)                    | REAL     |
| `SNSR_AZIMUTH`            | Compass reading (°)             | REAL     |
| `GNSS_AVG_H_RMS`          | Average Horizontal Accuracy (m) | REAL     |
| `GNSS_AVG_V_RMS`          | Average Vertical Accuracy (m)   | REAL     |
| `GNSS_AVG_POSITIONS`      | Averaged Positions              | INTEGER  |
| `GNSS_H_STDDEV`           | Standard Deviation (m)          | REAL     |

The following fields are added to `[Multi]LineString` and `[Multi]Polygon` feature classes:

| Name                    | Alias                           | Type     |
|-------------------------|---------------------------------|----------|
| `GNSS_AVG_H_RMS`        | Average Horizontal Accuracy (m) | REAL     |
| `GNSS_AVG_V_RMS`        | Average Vertical Accuracy (m)   | REAL     |
| `GNSS_WORST_H_RMS`      | Worst Horizontal Accuracy (m)   | REAL     |
| `GNSS_WORST_V_RMS`      | Worst Vertical Accuracy (m)     | REAL     |
| `GNSS_WORST_FIXTYPE`    | Worst Fix Type                  | TEXT     |
| `GNSS_MANUAL_LOCATIONS` | Number of Manual Locations      | INTEGER  |

Relevant enumeration constraints are enabled for the following fields:

- `GNSS_NUM_SATS_FIELD`
- `GNSS_POLY_LINE_FIELDS`
- `GNSS_POSITION_SOURCE_TYPE_FIELD`
- `GNSS_WORST_FIX_TYPE_FIELD`


### `alter_field`
Change the name of a field, add / update the alias name for a field, or add / update
a field comment (longer description).

```python
from fudgeo import Field, GeoPackage
from spyops.management import alter_field, FieldProperty

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

new_name = 'DATA_SOURCE_NAME'
alter_field(source, field='DATANAME', value=new_name)
alter_field(source, field=new_name, field_property=FieldProperty.ALIAS, 
            value='Data Source Name')
```

### `calculate_end_time`
Calculates an End Value for each row / feature in a Table / Feature Class.
The End Values derived from the next value in the Start Field row / feature 
as defined by the underlying table order or based on supplied sort fields.

```python
from fudgeo import GeoPackage
from spyops.management import calculate_end_time

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['roads_l']

calculate_end_time(source, start_field='START_DATE', end_field='END_DATE')
```

### `calculate_field`
Updates an existing field for rows in a table / feature class using a SQL
expression. The expression must be valid SQL for SQLite. Other columns can be 
referenced and SQLite functions can be used. The where clause is used to 
limit which rows are updated.

```python
from fudgeo import GeoPackage
from spyops.management import calculate_field

gpkg = GeoPackage('/some/path/data.gpkg')
source = gpkg['roads_l']

# set SPEED = 50 where CLASS = 'PRIMARY'
calculate_field(source, field='SPEED', expression='50', 
                where_clause="""CLASS = 'PRIMARY'""")
```

### `delete_field`
Deletes one or more fields from a table or feature class.  Field can be specified
as a single field, single field name, list of names, or list of 
`Field` objects.

```python
from fudgeo import GeoPackage
from spyops.management import delete_field

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

delete_field(source, fields=['STATUS', 'YEAR'])
```

### `field_statistics_to_table`
Create a table of summary statistics for the selected fields from a table
or feature class. Fields subsetted by the chosen output type.  Optionally, provide
a where clause to operate on a portion of the data.

```python
from fudgeo import GeoPackage, Table
from spyops.management import StatisticOutputOption, field_statistics_to_table

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

target = Table(geopackage=gpkg, name='numeric_stats')
tbl = field_statistics_to_table(
  source, target=target, fields=source.fields[1:], group_fields=['FILE_NAME', 'CODE'], 
  where_clause="""FEATURE_ID > 100""", output_type_option=StatisticOutputOption.NUMERIC) 
```

### `reclassify_field`
Reclassify values in a field by applying a reclassification methodology.
Generates a range label for the reclassified values.  Optionally,
provide a where clause to operate on a subset of the data.

Supported reclassification methods:
- Defined Interval (`DefinedIntervalReclass`)
- Equal Interval (`EqualIntervalReclass`)
- Manual (`ManualReclass`)
- Natural Breaks (`NaturalBreaksReclass`)
- Quantile (`QuantileReclass`)
- Standard Deviation (`StandardDeviationReclass`)
- Unique Values (`UniqueValuesReclass`)

```python
from fudgeo import Field, GeoPackage
from fudgeo.enumeration import FieldType
from spyops.management import (
  DefinedIntervalReclass, ManualReclass, StandardDeviationReclass, 
  StandardDeviationOptions, reclassify_field)

gpkg = GeoPackage('/some/path/inputs.gpkg')
source = gpkg['river_p']

code = Field(name='code', data_type=FieldType.integer)
label = Field(name='label', data_type=FieldType.text)
source.add_fields([code, label])

defined = DefinedIntervalReclass(12.345, reverse=True)
reclassify_field(source, field='distance', output_field=code,
                 label_field=label, reclass=defined)

manual = ManualReclass([(10, 1), (30, 2), (100, 5)])
reclassify_field(source, field='distance', output_field=code,
                 label_field=label, reclass=manual)

std_dev = StandardDeviationReclass(StandardDeviationOptions.THIRD)
reclassify_field(source, field='distance', output_field=code,
                 label_field=label, reclass=std_dev)
```

### `standardize_field`
Standardizes the values in a field by using one of the standardization methods.  
Resulting values are written to an output field in the same feature class or table.  
Optionally, provide a where clause to operate on a subset of the data.

```python
from fudgeo import Field, GeoPackage
from fudgeo.enumeration import FieldType
from spyops.management import StandardizationMethod, standardize_field

gpkg = GeoPackage('/some/path/inputs.gpkg')
source = gpkg['river_p']

output_field = Field(name='distance_standard', data_type=FieldType.real)
source.add_fields([output_field])

standardize_field(source, field='distance', output_field=output_field, 
                  method=StandardizationMethod.ROBUST)
```

### `transform_field`
Transforms values in a field by applying a mathematical function.
Optionally, provide a where clause to operate on a subset of the data.

```python
from fudgeo import Field, GeoPackage
from fudgeo.enumeration import FieldType
from spyops.management import TransformationMethod, transform_field

gpkg = GeoPackage('/some/path/inputs.gpkg')
source = gpkg['river_p']

output_field = Field(name='distance_transform', data_type=FieldType.real)
source.add_fields([output_field])

transform_field(source, field='distance', output_field=output_field,
                method=TransformationMethod.INVERSE, shift=123.456)
```

## General
### `append`
Inserts features or records from one feature class or table into another.
Feature classes must have the same geometry type.

```python
from fudgeo import GeoPackage
from spyops.management import FieldMatchOption, FieldCompareOption, append

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']
target = gpkg['hydro_4617_zm_a']

append(source, target=target, field_match_option=FieldMatchOption.NO_TEST, 
       field_compare_option=FieldCompareOption.COMPATIBLE)
```

### `copy`
Creates a copy of a table or feature class in the same or different GeoPackage.
The function copies the schema, data, and optionally applies a where clause to
filter which rows are copied. This operation is useful for creating backups, 
duplicating data for testing, or moving data between GeoPackages while 
preserving the structure and content.

```python
from fudgeo import FeatureClass, GeoPackage
from spyops.management import copy

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

copy(source, target=FeatureClass(geopackage=gpkg, name='hydro_a_copy'))
```

### `delete`
Delete tables and feature classes from a GeoPackage.  This is permanent deletion with no backup.

```python
from fudgeo import GeoPackage
from spyops.environment import Setting
from spyops.environment.context import Swap
from spyops.management import delete

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')

with Swap(Setting.CURRENT_WORKSPACE, gpkg):
    delete(['hydro_a', 'hydro_zm_a'])
```

### `delete_identical`
Delete Identical rows / features in a Table / Feature Class based on
selected field names. Use XY, Z, and M tolerances to find geometries that
are not quite but almost identical.

```python
from fudgeo import GeoPackage
from spyops.management import delete_identical

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

delete_identical(source, fields=['CODE', 'ENTITY'], include_geometry=True, 
                 xy_tolerance=0.000001)
```

### `find_identical`
Find Identical rows / features in a Table / Feature Class based on selected
field names. Use XY, Z, and M tolerances to find geometries that are not
quite but almost identical.

The target table contains ORIG_FID and REPEAT_FID columns where the ORIG_FID
is the original identifier and the REPEAT_FID is the identifier of one or
more identical rows / features. Only the first repeated identifier is
included in the ORIG_FID column along with its partner repeats.

The target table does not include identifiers for rows / features that do
not have repeats.

```python
from fudgeo import GeoPackage, Table
from spyops.management import find_identical

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_zm_a']

target = Table(geopackage=gpkg, name='repeats')
tbl = find_identical(source, target=target, fields=['CODE', 'ENTITY'], 
                     include_geometry=True, z_tolerance=1)
```

### `rename`
Renames a table or feature class in a GeoPackage.

```python
from spyops.management import rename

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

fc = rename(source, name='hydrology_a')
```

### `sort`
Sort features or records in ascending or descending order, based on one or
more fields. Optionally sort feature classes by geometry.

```python
from fudgeo import FeatureClass, GeoPackage
from spyops.management import Ascending, SpatialSortOption, sort

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

target = FeatureClass(geopackage=gpkg, name='hydro_sorted_a')
fc = sort(source, target=target, sort_fields=Ascending('CODE'), 
          spatial_sort_option=SpatialSortOption.UPPER_RIGHT_ASCENDING)
```

## Generalization
### `dissolve`
Aggregate features based on one or more group fields and optionally
generate statistics for attributes.

```python
from fudgeo import FeatureClass, GeoPackage
from spyops.environment import Setting
from spyops.environment.context import Swap
from spyops.management import Average, Concatenate, dissolve

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
target = FeatureClass(geopackage=gpkg, name='dis_hydro_a')

fields = 'ENTITY', 'ENTITY_NAME', 'DATANAME'
statistics = Average('ACCURACY'), Concatenate('CODE')

with Swap(Setting.CURRENT_WORKSPACE, gpkg):
    dissolve('hydro_a', target=target, group_fields=fields, statistics=statistics)
```
The `statistics` parameter is optional, it is used to specify the statistics to be 
calculated on attributes from the feature class.  The fields used for statistics 
do not need to be part of those specified for `group_fields`.  

For supported statistics refer to the [`statistics`](https://github.com/realiii/spyops/wiki/Analysis#statistics-1) function.

### `eliminate`
Removes selected polygons by merging them with adjacent polygons. Polygons
into which the selected polygons are merged is based on longest or shortest
shared boundary length or largest / smallest area.  Polygon selection is 
based on the where clause provided by the expression argument
(e.g. 'AREA < 20 AND FID IN (10, 11, 12, 13)')


```python
from fudgeo import FeatureClass, GeoPackage
from spyops.management import EliminateMergeOption, eliminate

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_6654_a']

target = FeatureClass(geopackage=gpkg, name='hydro_sans_islands_a')
eliminate(source, target=target, expression="""ENTITY = 'Island'""", 
          merge_option=EliminateMergeOption.AREA_LARGEST, xy_tolerance=0.001)
```

### `eliminate_polygon_part`
Removes parts of polygons smaller than an absolute area, percentage area, 
absolute  percentage area, or absolute or percentage area.  When contained_only
is False and the source polygons are multipart then any polygon in multipart
may be removed.

```python
from fudgeo import FeatureClass, GeoPackage
from spyops.management import EliminateConditionOption, Hectares, eliminate_polygon_part

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

target = FeatureClass(geopackage=gpkg, name='hydro_sans_islands_a')
eliminate_polygon_part(source, target=target, 
                       condition=EliminateConditionOption.AREA_OR_PERCENT, 
                       area=Hectares(10), percentage=25)
```

## Indexes
### `add_attribute_index`
Creates an attribute index on one or more fields in a table or feature class to
improve query performance. Attribute indexes speed up searches and filtering
operations on the specified fields. The function accepts a single field name or
a list of field names to include in the index. Creating indexes on frequently
queried fields can significantly reduce query execution time, especially for
large datasets.

```python
from fudgeo import GeoPackage
from spyops.management import add_attribute_index

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

add_attribute_index(source, name='IDX_HYDRO_STATUS_YEAR', 
                    index_fields=['STATUS', 'YEAR'])
```

### `add_spatial_index`
Creates a spatial index on the geometry column of a feature class to improve
spatial queries. Spatial indexes speed up queries that filter based on spatial
relationships between features. Spatial indexes are automatically created when
a feature class is added to a GeoPackage.

```python
from fudgeo import GeoPackage
from spyops.management import add_spatial_index

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

add_spatial_index(source)
```

### `remove_attribute_index`
Deletes an attribute index from a table or feature class.

```python
from fudgeo import GeoPackage
from spyops.management import remove_attribute_index

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

remove_attribute_index(source, name='IDX_HYDRO_STATUS_YEAR')
```

### `remove_spatial_index`
Deletes a spatial index from a feature class.

```python
from fudgeo import GeoPackage
from spyops.management import remove_spatial_index

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

remove_spatial_index(source)
```

## Projections and Transformations
### `define_projection`
Change the coordinate reference system for a feature class without changing
any coordinate values.  The output spatial reference system will be the
specified coordinate reference system. 

```python
from fudgeo import FeatureClass, GeoPackage
from pyproj import CRS
from spyops.management import define_projection

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

target = FeatureClass(geopackage=gpkg, name='hydro_6654_a')
fc = define_projection(source, target=target, coordinate_system=CRS(6654))
```

### `project`
Transform the features of a feature class into another coordinate system.
Supports geographic and projected coordinate systems, also supports
vertical coordinate systems.  The z values of z-aware features will be
updated if the transform provided includes vertical transformation and the
source coordinate system includes vertical component.

```python
from fudgeo import FeatureClass, GeoPackage
from pyproj import CRS
from spyops.crs.transform import get_transform_best_guess
from spyops.crs.util import crs_from_srs
from spyops.management import project

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

output_crs = CRS(6654)
target = FeatureClass(geopackage=gpkg, name='hydro_6654_a')
transform = get_transform_best_guess(crs_from_srs(source.spatial_reference_system), output_crs)
fc = project(source, target=target, coordinate_system=output_crs, transform=transform)
```
## Sampling
### `generate_points_along_lines`
Create points along lines (linear rings) at the specified intervals based
on the specified placement option.  

Placement option `DISTANCE` creates points at the specified distance interval, 
e.g. 100 metres will be placed at 200, 300, 400 metres, etc. Placement option
`PERCENTAGE` creates points at the specified percentage interval 
e.g. 15 percent will be placed at 15, 30, 45, 60, 75, and 90 percent of 
the line length.  

Placement option `FIELD` creates points differently based 
on the field type and field value:

- Numeric fields are treated as being distances defined in the same units
  as the source feature class spatial reference. For example, a value of
  200 will be handled as 200 metres if the source feature class spatial
  reference is in metres.
- Text fields are treated as linear units and can contain one or more
  values separated by semicolons. If there is only one value in the text
  field, then it will be handled as an interval, for example, the string
  value '50 feet' will be used to repeat points along the linear feature
  at 50 ft intervals (e.g. 50, 100, ... 200, 250 ft, etc.)  If there are
  multiple values in the text field, then they will be treated as a list of
  specific distances, for example, the string value '50 feet;175 feet' will
  be used to place two points, one at 50 ft and the other at 175 ft.
- Units for text values can be mixed across features and within the same
  field. For example, the string value '50 feet;175 metres' will be used to
  place two points, one at 50 ft and the other at 175 metres.  If a unit
  value is missing, then it will be assumed to be in the same units as the
  source feature class spatial reference.


```python
from fudgeo import FeatureClass, GeoPackage
from spyops.management import generate_points_along_lines

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['transmission_l']

target = FeatureClass(geopackage=gpkg, name='transmission_p')
fc = generate_points_along_lines(source, target=target, placement='200 m', include_ends=True)
```

### `generate_rectangles_along_lines`
Create rectangles along lines (linear rings) at the specified intervals
based on the specified placement option.

Length and Width can be specified as a Linear Unit, Decimal Degrees, a
number, or a string.  For example, Metres(100), DecimalDegrees(0.001),
100, or '100 metres'.  The length of the rectangle in the direction of the
feature and width is perpendicular to the feature.

Placement option DISTANCE creates rectangles at the specified distance
interval, e.g. 100 metres will be placed at 200, 300, 400 metres, etc.

Placement option PERCENTAGE creates rectangles at the specified percentage
interval e.g. 15 percent will be placed at 15, 30, 45, 60, 75, and
90 percent of the line length.

Placement option FIELD creates rectangles differently based on the field
data type and field value.

- Numeric fields are treated as being distances defined in the same units
  as the source feature class spatial reference. For example, a value of
  200 will be handled as 200 metres if the source feature class spatial
  reference is in metres.
- Text fields are treated as linear units and can contain one or more
  values separated by semicolons. If there is only one value in the text
  field, then it will be handled as an interval, for example, the string
  value '50 feet' will be used to repeat rectangles along the linear feature
  at 50 ft intervals (e.g. 50, 100, ... 200, 250 ft, etc.)  If there are
  multiple values in the text field, then they will be treated as a list of
  specific distances, for example, the string value '50 feet;175 feet' will
  be used to place two rectangles, one at 50 ft and the other at 175 ft.
- Units for text values can be mixed across features and within the same
  field. For example, the string value '50 feet;175 metres' will be used to
  place two rectangles, one at 50 ft and the other at 175 metres.  If a unit
  value is missing, then it will be assumed to be in the same units as the
  source feature class spatial reference.


```python
from fudgeo import FeatureClass, GeoPackage
from spyops.management import generate_rectangles_along_lines

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['transmission_l']

target = FeatureClass(geopackage=gpkg, name='box_a')
fc = generate_rectangles_along_lines(
  source, target=target, placement='200 m', length='100 m', width='100 ft')
```

### `generate_transects_along_lines`
Create transects along lines (linear rings) at the specified intervals based
on the specified placement option.

Length can be specified as a Linear Unit, Decimal Degrees, a number,
or a string.  For example, Metres(100), DecimalDegrees(0.001), 100, or
'100 metres'.  The length represents the total length of the transect.

Placement option DISTANCE creates transects at the specified distance
interval, e.g. 100 metres will be placed at 200, 300, 400 metres, etc.

Placement option PERCENTAGE creates transects at the specified percentage
interval e.g. 15 percent will be placed at 15, 30, 45, 60, 75, and
90 percent of the line length.

Placement option FIELD creates transects differently based on the field
data type and field value.

- Numeric fields are treated as being distances defined in the same units
  as the source feature class spatial reference. For example, a value of
  200 will be handled as 200 metres if the source feature class spatial
  reference is in metres.
- Text fields are treated as linear units and can contain one or more
  values separated by semicolons. If there is only one value in the text
  field, then it will be handled as an interval, for example, the string
  value '50 feet' will be used to repeat transects along the linear feature
  at 50 ft intervals (e.g. 50, 100, ... 200, 250 ft, etc.)  If there are
  multiple values in the text field, then they will be treated as a list of
  specific distances, for example, the string value '50 feet;175 feet' will
  be used to place two transects, one at 50 ft and the other at 175 ft.
- Units for text values can be mixed across features and within the same
  field. For example, the string value '50 feet;175 metres' will be used to
  place two transects, one at 50 ft and the other at 175 metres.  If a unit
  value is missing, then it will be assumed to be in the same units as the
  source feature class spatial reference.


```python
from fudgeo import FeatureClass, GeoPackage
from spyops.management import generate_transects_along_lines

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['transmission_l']

target = FeatureClass(geopackage=gpkg, name='xsect_l')
fc = generate_transects_along_lines(source, target=target, placement='200 m', length='100 ft')
```

### `subset_features`
Copy a random subset of source features to the training feature class.
The size is an absolute feature count or a percentage of the source,
depending on the size option. If a testing feature class is specified, it
contains all remaining source features.


```python
from fudgeo import FeatureClass, GeoPackage
from spyops.management import SubsetSizeOption, subset_features

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['transmission_l']

target_training = FeatureClass(geopackage=gpkg, name='training_l')
fc, _ = subset_features(source, target_training=target_training, size=50, 
                        size_option=SubsetSizeOption.ABSOLUTE)
```

## Table
### `copy_rows`
Copy rows from a table using a where clause (optional) and 
write results to a target table.  

```python
from fudgeo import GeoPackage, Table
from spyops.management import copy_rows

gpkg = GeoPackage('/some/path/world_tables.gpkg')
source = gpkg['cities']

target = Table(geopackage=gpkg, name='cities_peru')
tbl = copy_rows(source, target=target, where_clause="""FIPS_CNTRY = 'PE'""")
```

### `create_table`
Creates a new table in the GeoPackage with the specified name and schema.
The function initializes an empty table with the provided schema definition. 
If no fields are specified the table will only contain primary key field.

```python
from fudgeo import Field, GeoPackage
from fudgeo.enumeration import FieldType
from spyops.management import create_table

gpkg = GeoPackage('/some/path/data.gpkg')

table = create_table(
    geopackage=gpkg, name='personnel', 
    fields=[
        Field(name='ID', data_type=FieldType.integer), 
        Field(name='FIRST_NAME', data_type=FieldType.text),
        Field(name='LAST_NAME', data_type=FieldType.text)
    ])
```

### `delete_rows`
Deletes rows from a table based on an optional where clause. If no where 
clause is provided, all rows will be deleted from the table while 
preserving the schema and structure. This function modifies the input 
table in place and returns the modified table object.

```python
from fudgeo import GeoPackage
from spyops.management import delete_rows

gpkg = GeoPackage('/some/path/world_tables.gpkg')
source = gpkg['admin']

delete_rows(source, where_clause="""ISO_CC = 'BR'""")
```

### `get_count`
Returns the number of rows in a table or feature class.

```python
from fudgeo import GeoPackage
from spyops.management import get_count

gpkg = GeoPackage('/some/path/ntdb_zm.gpkg')
source = gpkg['hydro_a']

count = get_count(source)
print(count)
# 12950
```

### `truncate_table`
Deletes all rows from a table while preserving the schema and structure. 
This function modifies the input table in place and returns the modified 
table object.

```python
from fudgeo import GeoPackage
from spyops.management import truncate_table

gpkg = GeoPackage('/some/path/world_tables.gpkg')
source = gpkg['admin']

truncate_table(source)
```

## Workspace
### `create_folder`
Creates a folder in the specified path.  If the folder already exists, it
will be overwritten if the overwrite flag is set to True.

```python
from spyops.management import create_folder

path = create_folder('/some/path/', 'new_folder')
```

### `create_sqlite_database`
Create a GeoPackage using the specified fully qualified path.  Aliased as `create_geopackage`.

```python
from spyops.management import create_sqlite_database

gpkg = create_sqlite_database('/some/path/new_workspace.gpkg')
```
