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

### MetricReportor  
`public interface MetricReport { `  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`void emit(List<Metric> list);`  
`}`  

### MetricManager
`public class MetricManager { `  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`void register(String name, MetricReport report);`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`void unregister(String name);`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`MetricReportor getRegisteredReportor(MetricReportorType type);`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`void emit(List<Metric> list);`  
`}`  

### MetricReportorFactory
`public class MetricReportorFactory { `  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`public MetricReportor static getReportor(MetricReportorType type,                   String ... args);`  
`}`  