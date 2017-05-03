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
