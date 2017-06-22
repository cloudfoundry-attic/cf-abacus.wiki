Abacus is a distributed system built with micro-services. It accepts usage events as input, processes them, and generates reports and summaries upon request.

Resource providers are responsible for generating the usage events (documents) and submitting them to Abacus. Each usage document contains one or more measures.

[[/images/pipeline.png|Abacus pipeline]]

* **Usage Event Collector** receives and stores usage events.
* **Meter** applies metering formulas.
* **Accumulator** accumulates daily and monthly usage.
* **Aggregator** aggregates by organization, space, service, etc.
* The **Reporting micro-service** provides usage reports and summaries.

## Related Links

[Functions](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Functions)  
[Measures](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Measures)  
[Metrics](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Metrics)  
[Plans](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Plans)
[Time Windows](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Time-Windows)  
[Slack Window](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Slack-Window)
