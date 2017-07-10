By using `get` methods a Report Consumer can obtain the following:

* [summary usage report](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/api.md#usage-summary-report)
* [resource instance report](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/api.md#resource-instance-usage-summary-report)
* [aggregated usage report](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/api.md#graphql-usage-query)

All reports are requested from the _Abacus Usage Reporting_ micro-service, with a URL in the following format `https://abacus-usage-reporting.<cf domain>`. Contact your Abacus Integrator for the exact URL.

## GraphQL

[GraphQL](https://github.com/facebook/graphql) is a query language used by Abacus to allow users to navigate and query the graph of aggregated usage.

There are [several examples](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/api.md#graphql-usage-query) in the Abacus [API doc](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/api.md) on how to use GraphQL. [GraphiQL IDE](https://github.com/graphql/graphiql) can help when designing new queries.

## Examples

Abacus provides several examples on how to submit usage:

* [Usage report](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/demo/client/src/test/report.js)

   Obtains _summary usage report_ for an organization.

   Run the report example with:

   ```bash
   cd ~/workspace/cf-abacus
   npm restart
   cd node_modules/abacus-demo-client && node src/test/report.js
   ```

* [GraphQL](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/demo/client/src/test/post.js)

   Submits usage to a non-secured Abacus.

   Run the GraphQL example with:

   ```bash
   cd ~/workspace/cf-abacus
   npm restart
   cd node_modules/abacus-demo-client && node src/test/graphql.js
   ```

* [Demo client](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/demo/client/src/test/test.js)

   Simulates a Service Provider and a Report Consumer. Submits usage and verifies the submission by retrieving a usage report. Works with a secured Abacus.

   To run the demo client:

   ```bash
   cd ~/workspace/cf-abacus
   npm restart
   npm run demo
   ```
