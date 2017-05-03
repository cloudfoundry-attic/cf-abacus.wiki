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

# References

[1] Michell, J. (1999). Measurement in psychology: a critical history of a methodological concept. New York: Cambridge University Press.

[2] http://www.dictionary.com/browse/measure