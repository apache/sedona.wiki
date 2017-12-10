### ST_Distance (A:geometry, B:geometry)

Introduction:

*Return the Euclidean distance between A and B*

Spark SQL example:
```
select ST_Distance(polygondf.countyshape, polygondf.countyshape) from polygondf
```