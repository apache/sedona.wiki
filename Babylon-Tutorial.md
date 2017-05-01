## How to get started (For Babylon Scala and Java developers)


### Prerequisites

1. Apache Spark 2.X releases (Apache Spark 1.X releases support available in GeoSpark for Spark 1.X branch)
2. JDK 1.7 or later
3. Find a proper GeoSpark version. ([Click here](https://github.com/DataSystemsLab/GeoSpark/wiki/Babylon-GeoSpark-compatibility))
4. You might need to modify the dependencies in "POM.xml" and make it consistent with your environment.

Note: GeoSpark Master branch supports Apache Spark 2.X releases and GeoSpark for Spark 1.X branch supports Apache Spark 1.X releases. Please refer to the proper branch you need.

### How to use Babylon APIs in an interactive Spark shell (Scala)

1. Have your Spark cluster ready.

2. Run Spark shell with [Babylon Maven Coordinate](https://github.com/DataSystemsLab/GeoSpark/wiki/Babylon-Maven-Central-Coordinates). Spark will automatically download GeoSpark and Babylon from Maven Central.

  Format:
  `
   ./bin/spark-shell --packages org.datasyslab:geospark:GEOSPARK_VERSION,org.datasyslab:babylon:BABYLON_VERSION
  `

  Example:
  `
   ./bin/spark-shell --packages org.datasyslab:geospark:0.6.1,org.datasyslab:babylon:0.1.1
  `
  
  Note that sometimes you need to specify Spark Master IP:
  
  ```
     ./bin/spark-shell --master spark://localhost:7077 --packages org.datasyslab:geospark:0.6.1,org.datasyslab:babylon:0.1.1
  ```
  
3. That's it! You can now call Babylon APIs directly in your Spark shell!

PS: You also can compile/modify Babylon by yourself and load it into Spark Scala shell.

  `
  ./bin/spark-shell --jars GeoSpark_COMPILED.jar,Babylon_COMPILED.jar
  `

[Pre-compiled GeoSpark/Babylon jar](https://github.com/DataSystemsLab/GeoSpark/releases) is under "Release" tag.

### How to use Babylon APIs in a self-contained Spark application (Scala and Java)

1. Create your own Apache Spark project in Scala or Java
2. Add GeoSpark and Babylon Maven coordinates into your project dependencies.
4. You can now use Babylon APIs in your Spark program!
5. Use spark-submit to submit your compiled self-contained Spark program.

### Babylon Programming Examples (Scala)
[Babylon Scala Runnable Example for the latest release](https://github.com/DataSystemsLab/GeoSpark/tree/master/babylon/src/main/scala/org/datasyslab/geospark/showcase)

[Babylon Scala Example for Babylon 0.1.1 or later](https://gist.github.com/jiayuasu/fa009ed27c0f363572d9a4282257b651)

[Test Data](https://github.com/DataSystemsLab/GeoSpark/tree/master/babylon/src/test/resources)

### Babylon Programming Examples (Java)
[Babylon Java Runnable Example for the latest release](https://github.com/DataSystemsLab/GeoSpark/tree/master/babylon/src/main/java/org/datasyslab/babylon/showcase)

[Babylon Java Example for Babylon 0.1.1 or later](https://github.com/DataSystemsLab/GeoSpark/blob/master/babylon/src/main/java/org/datasyslab/babylon/showcase/Example.java)

[Test Data](https://github.com/DataSystemsLab/GeoSpark/tree/master/babylon/src/test/resources)



