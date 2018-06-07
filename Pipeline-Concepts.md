Abacus is a distributed system built with micro-services. It accepts usage events as input, processes them, and generates reports and summaries upon request.

Resource providers are responsible for generating the usage events (documents) and submitting them to Abacus. Each usage document contains one or more measures.

[[/images/pipeline.png|Abacus pipeline]]

* **Usage Event Collector** receives and forward usage events to the asynchronous pipeline.
* **Meter** applies metering formulas.
* **Accumulator** accumulates daily and monthly usage.
* **Aggregator** aggregates by organization, space, service, and so on.
* The **Reporting micro-service** provides usage reports and summaries.

## Related Links

* [Functions](Functions)  
* [Measures](Measures)  
* [Metrics](Metrics)  
* [Plans](Plans)
* [Time Windows](Time-Windows)  
* [Slack Window](Slack-Window)
