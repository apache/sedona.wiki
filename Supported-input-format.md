# Supported data format
## Create Spatial RDDs from data
### Native input format support

Comma-Separated Values (**FileDataSplitter.CSV**), Tab-separated values (**FileDataSplitter.TSV**), Well-Known Text (**FileDataSplitter.WKT**), and  GeoJSON (**FileDataSplitter.GeoJSON**) as the input formats. Users only need to specify input format as Splitter and the start and end offset (if necessary) of spatial fields in one row when call Constructors.

### User-supplied input format mapper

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