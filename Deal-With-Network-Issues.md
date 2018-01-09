Submitting usage documents or getting usage reports involves network operations. As with every network, failure is inevitable and the [Resource Provider](Roles#resource-provider) needs to take care of all network issues.

In this section, you can find several ways to deal with an unreliable network (circuit breaker, retry) and bandwidth, and latency problems (batching, throttling).

* [Retrying requests](#retrying-requests)  
* [Circuit breakers](#circuit-breakers)  
* [Batching requests](#batching-requests)  
* [Throttling requests](#throttling-requests)  
* [Chaining modules](#chaining-modules)  

## Retrying Requests

Retrying a failed request is the easiest way to deal with network problems.

It is mandatory for Resource Providers to implement retry since reporting usage might rather fail than succeed due to a number of reasons (including but not limited to network and hardware issues, Abacus problems, CloudOps & DevOps updates).

Retrying a report puts some requirements on the Resource Providers. They need to persistently store the usage that was not successfully reported to guarantee that it is not lost.

However, not all the requests can be retried. For example, response _409/Conflict_ most commonly means:

* you have already submitted that usage
* you are trying to submit usage outside of the slack window

Another example, where you cannot simply retry, is the _404_ error code. It usually means that Abacus does not know about a certain entity and retrying won't help in resolving the issue.

Abacus has the [retry module](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/utils/retry) that can help us with the retry task.

## Circuit Breakers

Making a Resource Provider resilient requires you to isolate parts of your Resource Provider, to isolate from failing Abacus installation or to simply avoid failure cascades in a graph of function calls.

You can do that with the help of the [breaker module](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/utils/breaker). Java-based Resource providers can use the [Hystrix library](https://github.com/Netflix/Hystrix).

Abacus itself provides hystrix compatible streams for all its micro-services built with the help of [perf](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/utils/perf) and [hystrix](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/utils/hystrix) modules.

## Batching Requests

If you are submitting a lot of usage documents, you can make use of the [batch module](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/utils/batch) that will wrap all requests into a batch (very similar to the way DBs use batching).

This technique allows you to reduce the bandwidth and the latency, compared to using hundreds or thousands of single usage requests.

If you use Node.js you can combine our [`abacus-request`](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/utils/request) and [`abacus-batch`](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/utils/batch
) modules like this: `batch(request)`

Or you can POST to the `/batch` endpoint of collector (https://abacus-usage-collector.<domain>/batch) with an array of requests.

<details>
<summary>Sample batch request</summary>

```json
[{ 
   "uri": "/v1/metering/collected/usage",
   "method": "POST",
   "headers": { 
      "Content-Type": "application/json"
   },
   "body": { 
      "org": "us-south:a3d7fe4d-3cb1-4cc3-a831-ffe98e20cf29",
      "resource": "object-storage",
      "plan": "basic/basic-object-storage/object-rating-plan/object-pricing-basic",
      "timestamp": 1493279999999,
      "usage": [ 
         { 
            "metric": "storage",
            "day": 1,
            "month": 1
         },
         { 
            "metric": "thousand_light_api_calls",
            "day": 3,
            "month": 3
         },
         { 
            "metric": "heavy_api_calls",
            "day": 300,
            "month": 300
         }
      ]
   }
},
{ 
   "uri": "/v1/metering/collected/usage",
   "method": "POST",
   "headers": { 
      "Content-Type": "application/json"
   },
   "body": { 
      "org": "us-south:a3d7fe4d-3cb1-4cc3-a831-ffe98e20cf29",
      "resource": "object-storage",
      "plan": "basic/basic-object-storage/object-rating-plan/object-pricing-basic",
      "timestamp": 1494279999999,
      "usage": [ 
         { 
            "metric": "storage",
            "day": 1,
            "month": 1
         },
         { 
            "metric": "thousand_light_api_calls",
            "day": 3,
            "month": 3
         },
         { 
            "metric": "heavy_api_calls",
            "day": 300,
            "month": 300
         }
      ]
   }
}]
```
</details>


The API is not transactional, meaning that some operations might succeed, others might fail and there is no rollback of the already processed data. Clients have to scan the result and decide which records to re-post.

We recommend to use smaller batch size to improve the load distribution across the Abacus micro-services. A good starting point is to have 20 requests.

Here are the response codes and the recommended action you should take:

|**Response code**| **Recommended Action**|
| :-------------| :-------------------|
| 201 with no error field in body: success| do not retry|
| 201 with error field in body: failed| do not retry - usually problem with the plan|
| 409: conflict| do not retry|
|other 4x| do not retry|
|other 5x| retry|

## Throttling Requests

Even with batching, the number of requests is not limited and it can grow beyond the capabilities of the physical machine. This, in turn, results in network failures or VM/engine errors and crashes, depending on the used stack.

You can use connection pools, a dedicated client (that basically does the pooling), or the [throttle module](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/utils/throttle) with Node.js.

## Chaining Modules

Abacus modules can be chained. For example, in order to get a request that is throttled, retries, has breaker and batches, simply use:

```javascript
const batch = require('abacus-batch');
const retry = require('abacus-retry');
const breaker = require('abacus-breaker');
const throttle = require('abacus-throttle');
const request = require('abacus-request');

const reliableRequest = throttle(retry(breaker(batch(request))));
````

| [<< Submit Usage](Submit-Usage) | [Best Practices >>](Best-Practices)|
 :--------------| ----------------: 

## Related links:

* [Possible Response Codes When Submitting Usage](Submit-Usage#possible-response-codes-when-submitting-usage)
* [Possible Response Codes When Retrieving Reports](Usage-Reports#possible-response-codes-when-retrieving-reports)