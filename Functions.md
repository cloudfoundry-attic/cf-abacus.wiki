In order to combine the measures into metrics, a resource provider can define six JavaScript functions: `meter`, `accumulate`, `aggregate`, `rate`, `summarize`, and `charge`.

The Abacus processing pipeline is a simple composition that can be expressed as follows:

`charge(…, summarize(…, rate(aggregate(..., accumulate(..., meter(usage)))))))`

The functions work with [Math global object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math) and [BigNumber.js](https://github.com/MikeMcl/bignumber.js) to allow higher precision of the result.

* [meter](#meter)
* [accumulate](#accumulate)
* [aggregate](#aggregate)
* [rate](#rate)
* [summarize](#summarize)
* [charge](#charge)

# <a name="meter"></a>meter

_Meter_ is a "map" function, responsible for transforming a raw measure into the unit used for metering. In addition, the function often performs rounding or similar operations.

* input arguments:
  * `m`: submitted measure
* return value: metered measure

In this example, we want to meter thousands of API calls so our meter function will map the measure `x` to `x / 1000`:

```xml
    (m) => new BigNumber(m.storage).div(1073741824).toNumber()).toString()
```