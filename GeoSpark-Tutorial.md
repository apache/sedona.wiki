## How to get started (For GeoSpark Scala and Java developers)


### Prerequisites

1. Apache Spark 2.X releases (Apache Spark 1.X releases support available in GeoSpark for Spark 1.X branch)
2. JDK 1.8 or later
3. You might need to modify the dependencies in "POM.xml" and make it consistent with your environment.

Note: GeoSpark Master branch supports Apache Spark 2.X releases and GeoSpark for Spark 1.X branch supports Apache Spark 1.X releases. Please refer to the proper branch you need.

### How to use GeoSpark APIs in an interactive Spark shell (Scala)

1. Have your Spark cluster ready.

2. Run Spark shell with [GeoSpark Maven Coordinate](https://github.com/DataSystemsLab/GeoSpark/wiki/GeoSpark-Maven-Central-Coordinates). Spark will automatically download GeoSpark from Maven Central.

  Format:
  `
   ./bin/spark-shell --packages org.datasyslab:geospark:GEOSPARK_VERSION
  `

  Example:
  `
   ./bin/spark-shell --packages org.datasyslab:geospark:0.5.2
  `
  
  Note that sometimes you need to specify Spark Master IP:
  
  ```
     ./bin/spark-shell --master spark://localhost:7077 --packages org.datasyslab:geospark:0.5.2
  ```
  
3. That's it! You can now call GeoSpark APIs directly in your Spark shell!

PS: You also can compile/modify GeoSpark by yourself and load it into Spark Scala shell.

  `
  ./bin/spark-shell --jars GeoSpark_COMPILED.jar
  `

[Pre-compiled GeoSpark jar](https://github.com/DataSystemsLab/GeoSpark/releases) is under "Release" tag.

### How to use GeoSpark APIs in a self-contained Spark application (Scala and Java)

1. Create your own Apache Spark project in Scala or Java
2. Add GeoSpark Maven coordinates into your project dependencies.
4. You can now use GeoSpark APIs in your Spark program!
5. Use spark-submit to submit your compiled self-contained Spark program.

### GeoSpark Programming Examples (Scala)
[GeoSpark Scala Runnable Example for the latest release](https://github.com/DataSystemsLab/GeoSpark/tree/master/core/src/main/scala/org/datasyslab/geospark/showcase)

[GeoSpark Scala Example for GeoSpark 0.6 or later](https://gist.github.com/jiayuasu/84029bc9877804b876d209936e5b757c)

[GeoSpark Scala Example for GeoSpark 0.4 and 0.5](https://gist.github.com/jiayuasu/e3571e982c518bb522e6c6c962207255)

[GeoSpark Scala Example for GeoSpark 0.3.x](https://gist.github.com/jiayuasu/bcecaa2e9e6f280a0f9a72bb7549ffaa)

[Test Data](https://github.com/DataSystemsLab/GeoSpark/tree/master/core/src/test/resources)

### GeoSpark Programming Examples (Latest GeoSpark version, Java)

[GeoSpark Java Example](https://github.com/DataSystemsLab/GeoSpark/blob/master/core/src/main/java/org/datasyslab/geospark/showcase/Example.java)

[Test Data](https://github.com/DataSystemsLab/GeoSpark/tree/master/core/src/test/resources)



