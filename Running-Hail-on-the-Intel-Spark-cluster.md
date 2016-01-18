Warning: Python3 conflicts with the system python (python2) when submitting Spark jobs.  If you load a python3 package by default, you can unload it with "unuse".

To run Hail on the Intel/Spark cluster, simply add `/psych/genetics_data/working/cseed` to your PATH and run:

```
$ hail args...
```

on one of the dataflowXX nodes, where `args...` is a list of hail commands and options.

Note: there is a problem with dataflow04-05, so run hail from dataflow01-03.

To get a list of Hail commands, use `-h`.  To get documentation for a command, e.g., `read`, use `read -h`.

Note: all file names refer to the Hadoop filesystem.

Note: `variantqc` and `sampleqc` output are partitioned text files.  The output of `variantqc -o foo.tsv` will create a single-line `foo.tsv.header` header file, `foo.tsv` will be a number of files of the form `foo.tsv/part-XXXXX`.  To concatenate all the output files into a single Unix file (e.g. `foo.tsv`), you can run:

```
$ hdfs dfs -cat foo.tsv.header foo.tsv/part-* > foo.tsv
```

The Hail jar is installed at `/psych/genetics_data/working/cseed/hail-all-spark.jar`.  The `hail` uses the `spark-submit` command to submit a Spark job.  The recommended `spark-submit` command is:

```
$ spark-submit --conf spark.driver.maxResultSize=8g --driver-memory 25g --executor-memory 75g --num-executors 5 --executor-cores 44 --class org.broadinstitute.hail.driver.Main /psych/genetics_data/working/cseed/hail-all-spark.jar --master yarn-client args...
```
