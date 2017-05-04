In order to combine the measures into metrics, a resource provider can define six JavaScript functions: `meter`, `accumulate`, `aggregate`, `rate`, `summarize`, and `charge`.

The Abacus processing pipeline is a simple composition that can be expressed as follows:

`charge(…, summarize(…, rate(aggregate(..., accumulate(..., meter(usage)))))))`

The functions work with [Math global object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math) and [BigNumber.js](https://github.com/MikeMcl/bignumber.js) to allow higher precision of the result.

The six functions are as follows:

* [meter](#meter)
* [accumulate](#accumulate)
* [aggregate](#aggregate)
* [rate](#rate)
* [summarize](#summarize)
* [charge](#charge)

# <a name="meter"></a>meter

_Meter_ is a "map" function, responsible for transforming raw measures into the units used for metering. In addition, the function often performs rounding or similar operations.

* input arguments:
  * `m`: submitted measure

The return value consists of the metered measure.

In this example, we want to meter thousands of API calls so the _meter_ function will map the measure `x` to `x / 1000`:

```js
(m) => new BigNumber(m.storage).div(1073741824).toNumber()).toString()
```

# <a name="accumulate"></a>accumulate

_Accumulate_ is a "reduce" function, responsible for accumulating metered usage over time.

The input arguments are as follows:
* `a`: accumulated result so far
* `qty`: current measure
* `start`: start time of the resource usage
* `end`: end time of the resource usage
* `from`: the last time when the resource instance usage was accumulated. It remains undefined if there is no previous accumulated usage for the resource instance by a specific consumer
* `to`: the time to which the resource instance usage must be accumulated
* `twCell`: time-window cell

The return value consists of the new accumulated result, and a typical use case is the sum of all metered usage for a given resource instance over time.

The function is often implemented as a maximum value over a given period of time. For example, the object store finds the maximum memory used by the storage, as shown below:

```js
((a, qty, start, end, from, to, twCell) => end < from || end >= to ? null : Math.max(a, qty)).toString()
```

An "average" function can be realized with the help of a compound object as follows:

```js
(a, c) => a ? { sum: a.sum + c, count: a.count + 1,avg: (a.sum + c) / (a.count + 1) } : { sum: c, count: 1, avg: c } }
```
Note that not use all input arguments are used in the examples above.

# <a name="aggregate"></a>aggregate

_Aggregate_ is a "reduce" function responsible for aggregating usage in Cloud Foundry entities (spaces and organizations).

The input arguments are as follows:

* `a`: aggregateed result so far. It is undefined if here is no usage
* `prev`: previous aggregateed result
* `curr`: current measure. It is undefined if the usage was rejected by _accumulate_
* `aggTwCell`: aggregation time-window cell
* `accuTwCell`: accumulation time-window cell

The return value is the new aggregated result.

Usually, the function is used to add up usage from:

* different service instances under a service
* all the service instances under a space/app/org, etc.

Most commonly, the function is used to sum up the measures, as shown in our object store example below:

```js
((a, prev, curr, aggTwCell, accTwCell) => new BigNumber(a || 0).add(curr).sub(prev).toNumber()).toString()
```

# <a name="rate"></a>rate

_Rate_ is a simple "map" function, responsible for converting aggregated usage into cost. This can be done at various levels: service instance, plan, app, space, org, etc.

The input argument are as follows:

* `price`: price of the usage
* `qty`: aggregated usage quantity

The return value represents the cost.

A typical _rate_ function will multiply the metered usage by a given price in order to get the cost, but you can also use more sophisticated rate functions for clip levels, pro-rating, etc.

The [object store rating plan](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/rating/object-rating-plan.js) uses simple multiplication to get the cost:

```js
((price, qty) => new BigNumber(qty).mul(price || 0).toNumber()).toString()
```
# <a name="summarize"></a>summarize

_Summarize_ is a "reduce" function, responsible for summarizing the different types of usage.

It uses the following input arguments:

* `t`: summary so far
* `qty`: undefined if there is no usage
* `from`: the last time when the resource instance usage was summarized. It is undefined if there is no previous summary for the resource instance by a specific consumer
* `to`: the time to which the resource instance usage must be summarized

The return value shows the summarized usage.

# <a name="charge"></a>charge

_Charge_ is a "reduce" function, responsible for charging at various levels: service instance, plan, app, space, org, etc.

Its input arguments are as follows:

* `t`: charges so far
* `cost`: cost (from the rate function)
* `from`: the last time when the resource instance usage was charged. It is undefined if there is no previous charge for the resource instance by a specific consumer
* `to`: the time to which the resource instance usage must be charged

The return value is the charge.

The [rating plan](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/rating/object-rating-plan.js )rating plan uses the cost as charge:

```js
((t, cost, from, to) => cost ? cost : 0).toString()
```

