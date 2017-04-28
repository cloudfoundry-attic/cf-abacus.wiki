Abacus is a distributed system built with micro-services. It accepts usage events as input, processes them, and generates reports and summaries upon request. 

Resource providers are responsible for generating the usage events (documents) and submitting them to Abacus. Each usage document contains one or more measures.

# Measure

Measure can be defined as "the determination or estimation of ratios of quantities" [1] or "the extent, dimensions, quantity, etc., of something, ascertained especially by comparison with a standard" [2]

Measures are the raw data you submit to Abacus. Each measure consists of multiple entries, each one of them associated with a name and a unit.

You can see the Abacus project [object store example](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/metering/basic-object-storage.js) whereseveral measures can be found. You can submit to Abacus a measure that has up to 10 storage units (bytes) and 5 light API calls.

```js
{
  name: 'storage',
  unit: 'BYTE'
},
{
  name: 'light_api_calls',
  unit: 'CALL'
}
```

# Metric

While the measures represent the raw data, the metrics combine and derive something out of the data.

As mentioned above, the raw data is submitted to Abacus so that it can meter and aggregate the measures into metrics.

You can find several metrics in the [object store example](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/metering/basic-object-storage.js):

```js
{
  name: 'storage',
  unit: 'GIGABYTE',
  ....
},
{
  name: 'thousand_light_api_calls',
  unit: 'THOUSAND_CALLS',
  ...
}
```

The metrics above first convert the measures to gigabytes and thousands of calls, and then combine them in order to derive a quantifiable value.

The metrics can produce simple numbers or compound data structures if they need to keep state, or to perform some complex processing.

# References

[1] Michell, J. (1999). Measurement in psychology: a critical history of a methodological concept. New York: Cambridge University Press.

[2] http://www.dictionary.com/browse/measure