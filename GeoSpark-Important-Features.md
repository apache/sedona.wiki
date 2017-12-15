## Spatial SQL
GeoSparkSQL fully supports Apache Spark SQL. Features are as follows:

  * Supports SQL/MM-Part3, Spatial SQL standard 
  * Supports pure Spark SQL statement. No DSL style any more!
  * Supports Spark query optimizer: the beloved GeoSpark Spatial Join / predicate pushdown!
  * Supports multiple GeoSpark parameters: take the control of your own program!
  * Supports constructors, functions, aggregate functions, and predicates!

## Spatial Resilient Distributed Datasets (SRDDs)
Supported typed Spatial RDDs: PointRDD, RectangleRDD, PolygonRDD, LineStringRDD

The generic SpatialRDD supports heterogenous geometries:

* Point
* Polygon
* Line string
* Multi-point
* Multi-polygon
* Multi-line string
* GeometryCollection
* Circle


## Supported input data format

**Native input format support**: 

* CSV
* TSV
* WKT
* GeoJSON (single-line compact format)
* NASA Earth Data NetCDF/HDF
* ESRI ShapeFile(.shp, .shx, .dbf)

**User-supplied input format mapper**: Any single-line input formats

## Spatial Partitioning
Supported Spatial Partitioning techniques: Quad-Tree (recommend), KDB-Tree (recommend), R-Tree, Voronoi diagram, Uniform grids (Experimental), Hilbert Curve (Experimental)

## Spatial Index
Supported Spatial Indexes: Quad-Tree and R-Tree. R-Tree supports Spatial K Nearest Neighbors query.

## Geometrical operation
DatasetBoundary, Minimum Bounding Rectangle, Polygon Union

## Spatial Operation
Spatial Range Query, Distance Join Query, Spatial Join Query (Inside and Overlap), and Spatial K Nearest Neighbors Query.

## Coordinate Reference System (CRS) Transformation (aka. Coordinate projection)

GeoSpark allows users to transform the original CRS (e.g., degree based coordinates such as EPSG:4326 and WGS84) to any other CRS (e.g., meter based coordinates such as EPSG:3857) so that it can accurately process both geographic data and geometrical data. Please specify your desired CRS in GeoSpark Spatial RDD constructor ([Example](https://github.com/DataSystemsLab/GeoSpark/blob/master/core/src/main/scala/org/datasyslab/geospark/showcase/ScalaExample.scala#L221)).
