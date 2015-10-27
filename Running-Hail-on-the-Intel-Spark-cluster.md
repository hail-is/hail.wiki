The Hail jar is installed at `/psych/genetics_data/working/cseed/k3-all-spark.jar`.  To run Hail on the Intel/Spark cluster, you must use the `spark-submit` command from one of the dataflowXX nodes.  The basic format of the `spark-submit` command is:

```
$ spark-submit --executor-memory 15g --num-executors 3 --executor-cores 46 --class org.broadinstitute.k3.driver.Main /psych/genetics_data/working/cseed/k3-all-spark.jar --master yarn-client args...
```

where `args...` is a list of hail commands and options.  To get a list of Hail commands, use `-h`.  To get documentation for a command, e.g., `read`, use `read -h`.

Note: all file names refer to the Hadoop filesystem.
