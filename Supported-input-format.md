# Supported data format
## Create Spatial RDDs from data
### Native input format support
* Comma-Separated Values (**FileDataSplitter.CSV**)
* Tab-separated Values (**FileDataSplitter.TSV**)
* Well-Known Text (**FileDataSplitter.WKT**)
* Single-line compact GeoJSON (**FileDataSplitter.GeoJSON**)
* NASA Earth Data NetCDF/HDF ([Scala Example](https://github.com/DataSystemsLab/GeoSpark/tree/master/core/src/main/scala/org/datasyslab/geospark/showcase),[Java Example](https://github.com/DataSystemsLab/GeoSpark/tree/master/core/src/main/java/org/datasyslab/geospark/showcase))
* ESRI ShapeFile(.shp, .shx, .dbf) ([Scala Example](https://github.com/DataSystemsLab/GeoSpark/tree/master/core/src/main/scala/org/datasyslab/geospark/showcase),[Java Example](https://github.com/DataSystemsLab/GeoSpark/tree/master/core/src/main/java/org/datasyslab/geospark/showcase))

For the format that uses FileDataSplitter, users only need to specify input format as Splitter and the start and end offset (if necessary) of spatial fields in one row when call Constructors.

### User-supplied input format mapper

Note: GeoSpark 0.8.0 and later uses new APIs to support these customized format mapper. For those who use mappers for old GeoSpark versions, you just need to add an additional loop in your mapper. Please refer to the latest Java Mapper examples.

Examples: 
* [Java user-supplied input format mapper (Point, LineString, Polygon)](https://github.com/DataSystemsLab/GeoSpark/tree/master/core/src/main/java/org/datasyslab/geospark/showcase)
* [Scala user-supplied input format mapper (Polygon)](https://github.com/geoHeil/geoSparkScalaSample/blob/master/src/main/scala/myOrg/CustomInputMapperWKT.scala)

You can load your mapper like this:

```
mySpatialRDD = PointRDD(sparkContext, InputLocation, userSuppliedMapper);
mySpatialRDD = PointRDD(sparkContext, InputLocation, PartitionNum, userSuppliedMapper);

mySpatialRDD = LineStringRDD(sparkContext, InputLocation, userSuppliedMapper);
mySpatialRDD = LineStringRDD(sparkContext, InputLocation, PartitionNum, userSuppliedMapper);
...

```
## Create Spatial RDDs from another RDD
```
mySpatialRDD = PointRDD(RDD<Point> anotherRDD, StorageLevel newLevel);
mySpatialRDD = PolygonRDD(RDD<Polygon> anotherRDD, StorageLevel newLevel);
```