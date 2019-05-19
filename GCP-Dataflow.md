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

# Concepts

The Google Dataflow model encourages users to ask four questions in order to understand the approach required when processing data: 
1. What are you computing? 
2. Where in event time? 
3. When in processing time? 
4. How do refinements relate?
[https://www.infoq.com/articles/dataflow-apache-beam](https://www.infoq.com/articles/dataflow-apache-beam)

## Out-of-Order Processing (OOP)

### Watermark

![](https://github.com/dennisholee/notes/blob/master/Dataflow%20-%20watermark.png)

* Watermark is a threshold to specify how long the system waits for late events.
* Constrain the system to prevent aggregates to be kept indefinitely, which causes the memory usage to grow to indefinitely
* Address the issue of late-arriving data. 
* When the data-processing system receives a watermark timestamp, it assumes that it is not going to see any message older than that timestamp.


Low Watermark
![](https://github.com/dennisholee/notes/blob/master/Dataflow%20-%20Low%20watermark.png)
Src: [https://www.youtube.com/watch?v=TWxSLmkWPm4](https://www.youtube.com/watch?v=TWxSLmkWPm4)

* Refer to the oldest work not complete i.e. "Oldest unprocessed data" point

* Input Low Watermark: oldest work not yet sent to the streaming stage
* Output Low Watermark: oldest work not yet completed by the streaming stage
![](https://github.com/dennisholee/notes/blob/master/Dataflow%20-%20watermark%20boundaries.png)

# Apache Beam

* Pipeline - encapsulates your entire data processing task, from start to finish
* PCollection - represents a distributed data set that your Beam pipeline operates on
* PTransform - epresents a data processing operation, or a step, in your pipeline
* ParDO - considers each element in the input PCollection, performs some processing function on that element, and emits zero, one, or multiple elements