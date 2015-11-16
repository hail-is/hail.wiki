The Intel/Spark cluster has 4 nodes: cloudera, dataflow01, dataflow02, dataflow03.  cloudera is a (small) control node, you shouldn't use it directly.  The dataflow nodes are the (big) worker nodes.  To work with Hadoop on the cluster you should log into one of the dataflow nodes. The dataflow nodes are only visible from the Broad or are using VPN.

Hadoop is a distributed file system that handles sharding across multiple computers automatically.  It has its own directory structure.  Your home directory on Hadoop is `/user/id`, where `id` is your Broad username.

Hail, as installed on the Intel/Spark cluster, by default interprets files as Hadoop files.  You can use the `hdfs` command to manipulate the Hadoop filesystem or move files between Unix and Hadoop.  Hadoop commands have the form `hdfs dfs -cmd args...`.  Commands `ls`, `mv`, `cp` and `rm` operate just like their Unix counterparts but arguments refer to Hadoop files.  E.g., you can run `hdfs dfs -ls /user/id` to see the contents of your home directory.

Use `hdfs dfs -get /hadoop/file /unix/file` to copy a file from Hadoop to Unix and, conversely, `hdfs dfs -put /unix/file /hadoop/file` to copy a file from Unix to Hadoop.

A full list of `hdfs dfs` commands can be found here: https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/FileSystemShell.html