|   [Babylon Viz System](https://github.com/DataSystemsLab/GeoSpark/tree/master/babylon) |      Corresponding GeoSpark Core      | Need Explicit Babylon Import? |
|:----------:|:-------------:|:------:|
|0.2.0 or later|0.6.2 or later|Yes, Babylon and GeoSpark are published separately|
|0.1.1|0.6.1|Yes, Babylon and GeoSpark are published separately|
|Initial version|0.5.0 to 0.6.0|No, Babylon and GeoSpark are published together|

## Explicit Babylon Import
* Add Babylon Maven coordinate explicitly in your project dependencies
* Add Babylon Maven coordinate explicitly when you import packages for spark-shell

  Format:
  `
   ./bin/spark-shell --packages org.datasyslab:geospark:GEOSPARK_VERSION,org.datasyslab:babylon:BABYLON_VERSION
  `

