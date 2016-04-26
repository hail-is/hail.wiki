What I'm doing on dataflow and the Cray.

```
$ find hail-inst -type f -print
hail-inst/lib/hail-all-spark-64fc6cc.jar
hail-inst/etc/jar.sh
hail-inst/bin/hail-vep
hail-inst/bin/hail
hail-inst/conf/vep.properties
```

`$ git rev-parse --verify --short HEAD`

```
$ cp build/libs/hail-all-spark.jar ~/hail-inst/lib/hail-all-spark-`git rev-parse --verify --short HEAD`.jar
```

release-test.sh (dataflow):

```
#!/bin/bash

gradle clean shadowJar shadowTestJar installDist

gradle test

# prepare to run tests on cluster
hdfs dfs -rm -r /user/cseed/src/test/resources
hdfs dfs -put src/test/resources /user/cseed/src/test
spark-submit --conf spark.driver.maxResultSize=4g --driver-memory 2g --executor-memory 4g --num-executors 2 --executor-cores 2 --class org.testng.TestNG ./build/libs/hail-all-spark-test.jar ./testng.xml
```

submitting on the Cray:

```spark-submit --conf spark.driver.maxResultSize=4g --driver-memory 4g --executor-memory 4g --total-executor-cores 8 --class org.testng.TestNG ./build/libs/hail-all-spark-test.jar ./testng.xml```
