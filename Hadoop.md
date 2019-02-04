# Pseudo Distribute Installation (all in one setup)
[https://hadoop.apache.org/docs/r2.9.2/hadoop-project-dist/hadoop-common/SingleCluster.html](https://hadoop.apache.org/docs/r2.9.2/hadoop-project-dist/hadoop-common/SingleCluster.html)

1. Install JDK
2. Setup  SSH public-key authentication 
```
# Generate key-pair using default values
ssh-keygen

# Append public key to authorized keys file
cd .ssh
cat id_rsa.pub >> authorized_keys
```
Confirm ssh via key is successful
```
ssh localhost
```
3. Download Hadoop installation file
```
# https://hadoop.apache.org/releases.html
curl -O http://apache.website-solution.net/hadoop/common/hadoop-2.9.2/hadoop-2.9.2.tar.gz

# Unzip the bundle
tar xvf hadoop-2.9.2/hadoop-2.9.2.tar.gz
```
4. Set JAVA_HOME
```
# Trace JRE HOME ...
which java # etc.
```
Update bash profile `vim ~/.bash_profile`
```
# Add JAVA_HOME
export JAVA_HOME={JRE_PATH}
```
5. Update etc/hadoop/core-site.xml
```
<configuration>
    <property>
        <name>fs.defaultFS</name>
        <value>hdfs://localhost:9000</value>
    </property>
</configuration>
```
6. Update etc/hadoop/hdfs-site.xml:
```
<configuration>
    <property>
        <name>dfs.replication</name>
        <value>1</value>
    </property>
</configuration>
```
7. Format the filesystem:
```
./bin/hdfs namenode -format
```
8.Start NameNode daemon and DataNode daemon:
```
./sbin/start-dfs.sh
```

# Spark Installation
1. Download Spark
```
# Download site: https://spark.apache.org/downloads.html
curl -O http://apache.01link.hk/spark/spark-2.4.0/spark-2.4.0-bin-hadoop2.7.tgz
```
2. Update environment variables `vi ~/.bash_profile`
```
export HADOOP_CONF_DIR=/home/{user}/hadoop/etc/hadoop
export SPARK_HOME=/home/{user}/spark
export LD_LIBRARY_PATH=/home/{user}/hadoop/lib/native:$LD_LIBRARY_PATH
```
3. Update Spark configuration
```
cd ${SPARK_HOME}/conf
cp spark-defaults.conf.template spark-defaults.conf
```
Update configuration
${SPARK_HOME}/conf/spark-defaults.conf
```
spark.master    yarn
```

## Installation Errors

### Error: java.net.BindException: Cannot assign requested address: Service 'sparkDriver' failed after 16 retries (on a random free port)! Consider explicitly setting the appropriate binding address for the service 'sparkDriver' (for example spark.driver.bindAddress for SparkDriver) to the correct binding address.

```
cd ${SPARK_HOME}/conf
cp spark-env.sh.template spark-env.sh

# Update file spark-env.sh
SPARK_LOCAL_IP=127.0.0.1
```




# Common Usage

## HDFS

* Start DFS `./sbin/start-dfs.sh`

* List DFS files `./bin/hdfs dfs -ls`

## YARN

* Start YARN `./sbin/start-yarn.sh`
Default URL: http://localhost:8088

* Execute Map Reduce job 
```
./bin/yarn jar {JAR_PATH} {app} ...

# Example word mean ...
./bin/yarn jar share/hadoop/mapreduce/hadoop-mapreduce-examples-2.9.2.jar wordmean LICENSE.txt license_avg_count

```

# Sample Map Reduce Tools

## Library "hadoop-mapreduce-examples-2.9.2.jar"
```
./bin/hadoop jar share/hadoop/mapreduce/hadoop-mapreduce-examples-2.9.2.jar 
An example program must be given as the first argument.
Valid program names are:
  aggregatewordcount: An Aggregate based map/reduce program that counts the words in the input files.
  aggregatewordhist: An Aggregate based map/reduce program that computes the histogram of the words in the input files.
  bbp: A map/reduce program that uses Bailey-Borwein-Plouffe to compute exact digits of Pi.
  dbcount: An example job that count the pageview counts from a database.
  distbbp: A map/reduce program that uses a BBP-type formula to compute exact bits of Pi.
  grep: A map/reduce program that counts the matches of a regex in the input.
  join: A job that effects a join over sorted, equally partitioned datasets
  multifilewc: A job that counts words from several files.
  pentomino: A map/reduce tile laying program to find solutions to pentomino problems.
  pi: A map/reduce program that estimates Pi using a quasi-Monte Carlo method.
  randomtextwriter: A map/reduce program that writes 10GB of random textual data per node.
  randomwriter: A map/reduce program that writes 10GB of random data per node.
  secondarysort: An example defining a secondary sort to the reduce.
  sort: A map/reduce program that sorts the data written by the random writer.
  sudoku: A sudoku solver.
  teragen: Generate data for the terasort
  terasort: Run the terasort
  teravalidate: Checking results of terasort
  wordcount: A map/reduce program that counts the words in the input files.
  wordmean: A map/reduce program that counts the average length of the words in the input files.
  wordmedian: A map/reduce program that counts the median length of the words in the input files.
  wordstandarddeviation: A map/reduce program that counts the standard deviation of the length of the words in the input files.
```