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