# Eagle Metric Framework Draft Design

## User Case
[EAGLE-6] (https://issues.apache.org/jira/browse/EAGLE-6)  
[EAGLE-24] (https://issues.apache.org/jira/browse/EAGLE-24)  

## Metric Framework General Design

### MetricOperator 
`public interface MetricOperator {`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`double update(double value);`   
`}`  

### Metric
`public abstract class Metric implements MetricOperator {`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`protected final long timestamp;`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`protected final Map<String, String> dimensions;`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`protected final String metricName;`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`protected final AtomicDouble value;`  
`}`  

### Metric
`public abstract class Metric implements MetricOperator {`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`protected final long timestamp;`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`protected final Map<String, String> dimensions;`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`protected final String metricName;`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`protected final AtomicDouble value;`  
`}`  

### Counting Metric
`public class CountingMetric extends Metric {`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`@Override`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`public double update(double delta) {`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`return value.addAndGet(delta);`  
&nbsp;&nbsp;&nbsp;&nbsp;`}`      
`}`  

### MetricReportor  
`public interface MetricReport { `  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`void emit(List<Metric> list);`  
`}`  

### MetricReportorFactory
`public class MetricReportorFactory { `  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`public MetricReportor static getReportor(MetricReportorType type,                   String ... args);`  
`}`  


### MetricManager
`public class MetricManager { `  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`void register(String name, MetricReport report);`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Map<String, MetricReportor> getRegisteredReportors();`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`void emit(List<Metric> list);`  
`}`  

## [EAGLE-6] (https://issues.apache.org/jira/browse/EAGLE-6) Metric Collector  

The steps of generate & store gap metric are  
1. Get current consumed offset from zookeeper using CuratorFramework  
&nbsp;&nbsp;&nbsp;&nbsp;zknodes: /consumers/hdfs_audit_log/eagle.hdfsaudit.consumer/partition_0  
2. Get total offset of kafka topic using kafka-run-class.sh  
&nbsp;&nbsp;&nbsp;&nbsp;(bin/kafka-run-class.sh kafka.tools.GetOffsetShell --broker-list xxx --topic xxx--time -1)  
&nbsp;&nbsp;&nbsp;&nbsp;ssh to host, exec shell and get output  
&nbsp;&nbsp;&nbsp;&nbsp;A good ssh library under apache license 2.0: [SSHJ](https://github.com/hierynomus/sshj)  
3. Calculate the gap metrics  
4. create a EagleServiceMetricReportor instance, register it into MetricManager  
&nbsp;&nbsp;&nbsp;&nbsp;(EagleServiceMetricReportor receive Metric, convert to GenericMetricEntity and flush  
&nbsp;&nbsp;&nbsp;&nbsp;Flush may be done at a fixed interval or a threashold metric count reached)  
5. send the gap metric to EagleManager  

## [EAGLE-24] (https://issues.apache.org/jira/browse/EAGLE-6) Metric Collector  

