```
sudo apt-get update
sudo apt-get -y install git-all
sudo apt-get -y install openjdk-8-jdk
sudo apt-get -y install g++
sudo apt-get -y install cmake
sudo apt-get -y install libatlas-base-dev
wget http://d3kbcqa49mib13.cloudfront.net/spark-2.0.2-bin-hadoop2.7.tgz && tar --get -f spark-2.0.2-bin-hadoop2.7.tgz 
wget https://storage.googleapis.com/hail-tutorial/Hail_Tutorial_Data-v1.tgz && tar --get -f Hail_Tutorial_Data-v1.tgz --strip 1
wget https://repo.continuum.io/archive/Anaconda2-4.2.0-Linux-x86_64.sh && bash Anaconda2-4.2.0-Linux-x86_64.sh
git clone https://github.com/hail-is/hail.git && cd hail && ./gradlew shadowJar && cd ..
export HAIL_HOME=~/hail  # or wherever you cloned Hail
export SPARK_HOME=~/spark-2.0.2-bin-hadoop2.7  # or wherever you unzipped Spark
export PYTHONPATH=$PYTHONPATH:$HAIL_HOME/python:$SPARK_HOME/python:$SPARK_HOME/python/lib/py4j-0.10.3-src.zip
export SPARK_CLASSPATH=$HAIL_HOME/build/libs/hail-all-spark.jar
```