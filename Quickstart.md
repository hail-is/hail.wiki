1. Log into one of the Spark/Intel cluster nodes dataflow01-05:

```
$ ssh dataflow04
```

2. Add `/psych/genetics_data/working/cseed` to your path:

```
$ export PATH=$PATH:/psych/genetics_data/working/cseed
```

You should now be able to run Hail:

```
$ hail -h
```

3. Copy your VCF to HDFS (the Hadoop Filesystem):

```
$ hdfs dfs -put /path/to/file.vcf.gz /user/me/file.vcf.bgz
```

Replace `me` with your username.  The first path is the UNIX path of the source VCF file.  The second path is the HDFS destination path.  Note: Hail expects bgzip-compressed files to end in .bgz, not .gz.

For more information on the Hadoop filesystem, see [[Interacting with Hadoop on the Intel Spark cluster]].

4.  Convert your VCF to a VDS, Hail's preferred format:

```
$ hail import -i /user/me/file.vcf.bgz splitmulti write -o /user/me/file.vds
```

5.  Use Hail!  A trivial example:

```
$ hail read -i /user/me/file.vds count
```

For more on running Hail on the Spark/Intel cluster, see [[Running Hail on the Intel Spark cluster]] and the [Hail README](https://github.com/broadinstitute/hail/blob/master/README.md).