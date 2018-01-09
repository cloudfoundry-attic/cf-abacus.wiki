While the measures represent the raw data, **metrics** combine and derive value from that data.

As already mentioned, the raw data is submitted to Abacus. Once the data is submitted, Abacus is able to meter and aggregate the measures into metrics.

You can find several metrics in the Abacus example [object store](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/metering/basic-object-storage.js) metering plan:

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
},
{
 name: 'heavy_api_calls',
 unit: 'CALL',
 ...
}
```

The metrics above first convert the measures to gigabytes and thousands of calls, and then combine them in order to derive a quantifiable value.

The metrics can produce simple numbers or compound data structures if they need to keep state, or to perform some complex processing.

## Related Links

* [Measures](Measures)   
* [Metrics](Metrics)   
* [Metric Types](Metric-Types)   
