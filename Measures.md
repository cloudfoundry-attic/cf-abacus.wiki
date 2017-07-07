_Measure_ can be defined as "the determination or estimation of ratios of quantities" [1] or "the extent, dimensions, quantity, etc., of something, ascertained especially by comparison with a standard" [2]

Measures are the raw data that Resource Providers submit to Abacus. Each measure consists of multiple entries, each of them associated with a name and unit.

You can consider the Abacus [object store example](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/metering/basic-object-storage.js) metering plan where several measures can be found.

```js
{
  name: 'storage',
  unit: 'BYTE'
},
{
  name: 'light_api_calls',
  unit: 'CALL'
},
{
  name: 'heavy_api_calls',
  unit: 'CALL'
}
```

## References

[1] Michell, J. (1999). Measurement in psychology: a critical history of a methodological concept. New York: Cambridge University Press.

[2] http://www.dictionary.com/browse/measure