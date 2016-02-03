First, run the tests locally on your development machine.

```
$ gradle clean && gradle test
```

Second, test against a standalone cluster on your development machine, assuming the standalone cluster's master's URL is `spark://localhost:7077`.

```
$ gradle shadowTestJar
$ spark-submit --master spark://localhost:7077 --class org.testng.TestNG ./build/libs/hail-all-spark-test.jar ./testng.xml
```

Third, run the tests locally on the Intel/Spark cluster.

```
$ gradle clean && gradle test
```

Fourth, run the tests against the Intel/Spark cluster.

```
$ dfs -rm -r /user/cseed/src/test/resources
$ hdfs dfs -put src/test/resources /user/cseed/src/test
$ gradle shadowTestJar
$ spark-submit --conf spark.driver.maxResultSize=8g --driver-memory 25g --executor-memory 100g --num-executors 5 --executor-cores 45 --class org.testng.TestNG ./build/libs/hail-all-spark-test.jar ./testng.xml
```

Finally, build the shadowJar and install it.

```
$ gradle shadowJar
$ cp ./hail/build/libs/hail-all-spark.jar /psych/genetics_data/working/cseed
```
