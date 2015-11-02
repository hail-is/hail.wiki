The Hail jar is installed at `/psych/genetics_data/working/cseed/hail-all-spark.jar`.  To run Hail on the Intel/Spark cluster, you must use the `spark-submit` command from one of the dataflowXX nodes.  The basic format of the `spark-submit` command is:

```
$ spark-submit --conf spark.driver.maxResultSize=8g --driver-memory 25g --executor-memory 75g --num-executors 3 --executor-cores 46 --class org.broadinstitute.hail.driver.Main /psych/genetics_data/working/cseed/hail-all-spark.jar --master yarn-client args...
```

where `args...` is a list of hail commands and options.  To get a list of Hail commands, use `-h`.  To get documentation for a command, e.g., `read`, use `read -h`.

Note: all file names refer to the Hadoop filesystem.

Note: `variantqc` and `sampleqc` output are partitioned text files.  The output of `variantqc -o foo.tsv` will create a single-line `foo.tsv.header` header file, `foo.tsv` will be a number of files of the form `foo.tsv/part-XXXXX`.  To concatenate all the output files into a single Unix file (e.g. `foo.tsv`), you can run:

```
$ hdfs dfs -cat foo.tsv.header foo.tsv/part-* > foo.tsv
```
