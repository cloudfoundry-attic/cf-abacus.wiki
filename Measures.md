_Measure_ can be defined as "the determination or estimation of ratios of quantities<sup>[1](#footnote1)</sup> or "the extent, dimensions, quantity, etc., of something, ascertained especially by comparison with a standard<sup>[2](#footnote1)</sup>.

Measures are the raw data that Resource Providers submit to Abacus. Each measure consists of multiple entries, each of them associated with a name and unit.

You can consider the Abacus project [object store example](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/metering/basic-object-storage.js) where several measures can be found.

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

For example, it is possible to submit to Abacus a measure that has 10 storage units (bytes) and 5 light API calls.

## References

<a name="footnote1">1</a>. Michell, J. (1999). Measurement in psychology: a critical history of a methodological concept. New York: Cambridge University Press.  

<a name="footnote2">2</a>. http://www.dictionary.com/browse/measure