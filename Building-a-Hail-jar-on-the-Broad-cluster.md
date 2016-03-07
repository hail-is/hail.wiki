Home directories on the Broad cluster are very small, so you should work in a large volume like `psych`.  I (Cotton) work in `/psych/genetics_data/working/cseed`, for example.

Here are the steps to build Hail on the Broad cluster.

* I installed gradle at `/psych/genetics_data/working/cseed/gradle-2.4`.  You need to add this to your path:

```
$ export PATH=$PATH:/psych/genetics_data/working/cseed/gradle-2.4/bin
```

You might want to do this permanently by editing the appropriate dot files.

* Clone the repository:

```
$ git clone git@github.com:broadinstitute/hail.git
$ cd hail
```

Checkout the branch of interest. Make sure you are using Java 1.8 (on the Broad cluster, type `use Java-1.8`).

* Build the Hail jar (from inside the `hail` directory):

```
$ gradle shadowJar
```

This will build the jar `hail/build/libs/hail-all-spark.jar`.  You can now use this with `spark-submit`, etc.
