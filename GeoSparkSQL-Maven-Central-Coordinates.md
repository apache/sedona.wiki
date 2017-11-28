The following version supports Apache Spark 2.X versions:

```
groupId: org.datasyslab
artifactId: geospark-sql
version: 0.9.1
```
GeoSpark SQL requires GeoSpark core. Click here: [GeoSpark core Maven Central coordinate](https://github.com/DataSystemsLab/GeoSpark/wiki/GeoSpark-Maven-Central-Coordinates).


---
Sometimes GeoSpark SQL has a SNAPSHOT version for the upcoming release. "SNAPSHOT" is in uppercase.
```
groupId: org.datasyslab
artifactId: geospark-sql
version: 1.0.0-SNAPSHOT
```
In order to download SNAPSHOTs, you need to add the following repositories in your POM.XML or build.sbt
### build.sbt
resolvers +=
  "Sonatype OSS Snapshots" at "https://oss.sonatype.org/content/repositories/snapshots"
### POM.XML
    <profiles>
        <profile>
            <id>allow-snapshots</id>
            <activation><activeByDefault>true</activeByDefault></activation>
            <repositories>
                <repository>
                    <id>snapshots-repo</id>
                    <url>https://oss.sonatype.org/content/repositories/snapshots</url>
                    <releases><enabled>false</enabled></releases>
                    <snapshots><enabled>true</enabled></snapshots>
                </repository>
            </repositories>
        </profile>
    </profiles>