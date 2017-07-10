Submitting usage documents or getting usage reports involves network operations. As with every network, failure is inevitable and the Resource Provider needs to take care of all network issues.

In this section, you can find several ways to deal with an unreliable network (circuit breaker, retry) and bandwidth, and latency problems (batching, throttling).

* [Retrying requests](#retrying-requests)  
* [Circuit breakers](#circuit-breakers)  
* [Batching requests](#batching-requests)  
* [Throttling requests](#throttling-requests)  
* [Chaining modules](#chaining-modules)  

# Retrying requests

Retrying a failed request is the easiest way to deal with network problems.

It is mandatory for Resource Providers to implement retry since reporting usage might rather fail than succeed due to a number of reasons (including but not limited to network and hardware issues, Abacus problems, CloudOps & DevOps updates).

Retrying a report puts some requirements on the Resource Providers. They need to persistently store the usage that was not successfully reported to guarantee that it is not lost.

However, not all the requests can be retried. For example, response _409/Conflict_ most commonly means:

* you have already submitted that usage
* you are trying to submit usage outside of the slack window

Another example, where you cannot simply retry, is the _404_ error code. It usually means that Abacus does not know about a certain entity and retrying won't help in resolving the issue.

Abacus has the [retry module](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/utils/retry) that can help us with the retry task.

# Circuit breakers

Making a Resource Provider resilient requires you to isolate parts of your Resource Provider, to isolate from failing Abacus installation or to simply avoid failure cascades in a graph of function calls.

You can do that with the help of the [breaker module](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/utils/breaker). Java-based Resource providers can use the [Hystrix library](https://github.com/Netflix/Hystrix).

Abacus itself provides hystrix compatible streams for all its micro-services built with the help of [perf](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/utils/perf) and [hystrix](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/utils/hystrix) modules.

# Batching requests

If a Resource provider is submitting a lot of usage documents, the [batch module](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/utils/batch) can be used to wrap all requests into a batch (very similar to the way DBs use batching).

This technique allows for the reduction of the bandwidth and the latency, compared to using hundreds or thousands of single usage requests.

# Throttling requests

Even with batching, the number of requests is not limited and it can grow beyond the capabilities of the physical machine. This, in turn, results in network failures or VM/engine errors and crashes, depending on the used stack.

You can use connection pools, a dedicated client (that basically does the pooling) or with Node.js you can use the [throttle module](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/utils/throttle).

# Chaining modules

Abacus modules can be chained. For example, in order to get a request that is throttled, retries, has breaker and batches, simply use:

```javascript
const batch = require('abacus-batch');
const retry = require('abacus-retry');
const breaker = require('abacus-breaker');
const throttle = require('abacus-throttle');
const request = require('abacus-request');

const reliableRequest = throttle(retry(breaker(batch(request))));
````