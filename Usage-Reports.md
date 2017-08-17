By using `get` methods a Report Consumer can obtain the following:

* [Usage Summary Report](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/api.md#usage-summary-report) - this report provides a summary of aggregated cloud resource consumption, specific to an organization at a specific time period. On [secured](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Security) Abacus the scope of the OAuth token determines the response. If a system token is used an aggregated report contining all consumed resources for the specified organization will be returned. When resource token is used than the report will contain only the resource that is part from the token scope.
* [Resource Instance Report](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/api.md#resource-instance-usage-summary-report) - this report provides a summary of aggregated cloud resource usage incurred by a specific resource instance within an organization and specific plans at a particular time.
* [Aggregated Usage Report](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/api.md#graphql-usage-query) - this report provides a summary of cloud resource usage. This information can be queried by using GraphQL query language.

All reports are requested from the _Reporting_ micro-service, with a URL in the following format `https://abacus-usage-reporting.<cf domain>`. Contact your Abacus Integrator for the exact URL.

## GraphQL

[GraphQL](https://github.com/facebook/graphql) is a query language used by Abacus to allow users to navigate and query the graph of aggregated usage.

There are [several examples](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/api.md#graphql-usage-query) in the Abacus [API doc](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/api.md) on how to use GraphQL. [GraphiQL IDE](https://github.com/graphql/graphiql) can help when designing new queries.

## Examples

Abacus provides several examples on how to submit usage:

<details>
<summary><b>Usage report</b></summary>

   The [Usage report](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/demo/client/src/test/report.js) obtains _summary usage report_ for an organization.

   Run the report example with:

   ```bash
   cd ~/workspace/cf-abacus
   npm restart
   cd node_modules/abacus-demo-client && node src/test/report.js
   ```
</details>

<details>
<summary><b>GraphQL</b></summary>

   The [GraphQL](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/demo/client/src/test/post.js) submits usage to a non-secured Abacus.

   Run the GraphQL example with:

   ```bash
   cd ~/workspace/cf-abacus
   npm restart
   cd node_modules/abacus-demo-client && node src/test/graphql.js
   ```
</details>

<details>
<summary><b>Demo client</b></summary>

The [Demo client](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/demo/client/src/test/test.js) simulates a Service Provider and a Report Consumer. Submits usage and verifies the submission by retrieving a usage report. Works with a secured Abacus.

   To run the demo client:

   ```bash
   cd ~/workspace/cf-abacus
   npm restart
   npm run demo
   ```
</details>

## Possible error codes when retrieving reports:

| Code       | Description |
| ------------- |:-------------:|
|200  |         Report has been successfully obtained. The response body will contain a `JSON` object containing details of the report as mentioned in the Abacus documentation |
404      |       Usage is not found |
403     |        Insufficient scope error encountered when the `resource_id` value is invalid |
500     |        Internal server error |
