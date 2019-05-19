Upgrade packages and install Apache Beam

```console
sudo apt-get install python-pip -y

pip install apache-beam[gcp] oauth2client==3.0.0
# downgrade as 1.11 breaks apitools
sudo pip install --force six==1.10
pip install -U pip
pip -V
sudo pip install apache_beam
```

DirectRunner

```shell
--DataFlowRunner
```

# Watermark

![](https://github.com/dennisholee/notes/blob/master/Dataflow%20-%20watermark.png)

Watermark is a threshold to specify how long the system waits for late events
