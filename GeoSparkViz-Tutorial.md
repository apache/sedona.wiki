## How to get started (For GeoSparkViz Scala and Java developers)


### Prerequisites

1. Apache Spark 2.X releases (Apache Spark 1.X releases support available in GeoSpark for Spark 1.X branch)
2. JDK 1.8 or later
3. You might need to modify the dependencies in "POM.xml" and make it consistent with your environment.

Note: GeoSpark Master branch supports Apache Spark 2.X releases and GeoSpark for Spark 1.X branch supports Apache Spark 1.X releases. Please refer to the proper branch you need.

### How to use GeoSparkViz APIs in an interactive Spark shell (Scala)

1. Have your Spark cluster ready.

2. Run Spark shell with [GeoSpark Maven Coordinate](https://github.com/DataSystemsLab/GeoSpark/wiki/GeoSpark-All-Modules-Maven-Central-Coordinates). Spark will automatically download GeoSpark and GeoSparkViz from Maven Central.

  Format:
  `
   ./bin/spark-shell --packages org.datasyslab:geospark:GEOSPARK_VERSION,org.datasyslab:geospark-viz:GEOSPARK_VERSION
  `

  Example:
  `
   ./bin/spark-shell --packages org.datasyslab:geospark:1.0.0,org.datasyslab:geospark-viz:1.0.0
  `
  
  Note that sometimes you need to specify Spark Master IP:
  
  ```
     ./bin/spark-shell --master spark://localhost:7077 --packages org.datasyslab:geospark:1.0.0,org.datasyslab:geospark-viz:1.0.0
  ```
  
3. That's it! You can now call GeoSparkViz APIs directly in your Spark shell!

PS: You also can compile/modify GeoSparkViz by yourself and load it into Spark Scala shell.

  `
  ./bin/spark-shell --jars GeoSpark_COMPILED.jar,GeoSparkViz_COMPILED.jar
  `

[Pre-compiled GeoSpark/GeoSparkViz jar](https://github.com/DataSystemsLab/GeoSpark/releases) is under "Release" tag.

### How to use GeoSparkViz APIs in a self-contained Spark application (Scala and Java)

1. Create your own Apache Spark project in Scala or Java
2. Add GeoSpark and GeoSparkViz Maven coordinates into your project dependencies.
4. You can now use GeoSparkViz APIs in your Spark program!
5. Use spark-submit to submit your compiled self-contained Spark program.


