Warning: Python3 conflicts with the system python (python2) when submitting Spark jobs.  If you load a python3 package by default, you can unload it with "unuse".

To run Hail on the Intel/Spark cluster, simply add `/psych/genetics_data/working/cseed/bin` to your PATH and run:

```
$ hail args...
```

on one of the dataflowXX nodes, where `args...` is a list of hail commands and options.

To get a list of Hail commands, use `-h`.  To get documentation for a command, e.g., `read`, use `read -h`.

Note: all file names refer to the Hadoop filesystem.  To refer to a UNIX file, use `file:///path/to/file`.

The Hail jar is installed at `/psych/genetics_data/working/cseed/hail-all-spark.jar`.  The `hail` command uses the `spark-submit` command to submit a Spark job.  The recommended `spark-submit` command is:

```
$ spark-submit --conf spark.driver.maxResultSize=8g --driver-memory 25g --executor-memory 100g --num-executors 5 --executor-cores 45 --class org.broadinstitute.hail.driver.Main $JAR --master yarn-client args...
```
