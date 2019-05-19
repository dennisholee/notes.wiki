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
# Out-of-Order Processing (OOP)

## Watermark

![](https://github.com/dennisholee/notes/blob/master/Dataflow%20-%20watermark.png)

* Watermark is a threshold to specify how long the system waits for late events.
* Constrain the system to prevent aggregates to be kept indefinitely, which causes the memory usage to grow to indefinitely

Low Watermark
![](https://github.com/dennisholee/notes/blob/master/Dataflow%20-%20Low%20watermark.png)
Src: [https://www.youtube.com/watch?v=TWxSLmkWPm4](https://www.youtube.com/watch?v=TWxSLmkWPm4)

* Refer to the oldest work not complete i.e. "Oldest unprocessed data" point

* Input Low Watermark: oldest work not yet sent to the streaming stage
* Output Low Watermark: oldest work not yet completed by the streaming stage
![](https://github.com/dennisholee/notes/blob/master/Dataflow%20-%20watermark%20boundaries.png)
