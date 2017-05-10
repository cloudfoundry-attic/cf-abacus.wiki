In order to submit a usage document use the [insert method](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/api.md#method-insert), described in the API doc with the URL of the Abacus usage collector.

The collector is usually accessed via `https://abacus-usage-collector.<cf-domain>`. Contact your Abacus Integrator to obtain the exact URL.

## Security

Abacus can work in secured and non-secured modes. Please contact your Abacus integrator to check if Abacus is secured.

Secured Abacus would require [resource token](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/security.md#resource-tokens) for the submission of every usage document. We can obtain the token from [token issuer](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/security.md#token-issuer).

*Note:* Abacus provides the [oauth module](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/utils/oauth) to help you obtain the needed token. For more information about how to use it, see the [Demo client](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/demo/client/src/test/test.js) example.

## Examples
Abacus provides several examples on how to submit usage:
* [Post usage](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/demo/client/src/test/post.js)

   Submits usage to non-secured Abacus.

* [Demo client](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/demo/client/src/test/test.js)

   Simulates a Service Provider and Report Consumer. Submits usage and verifies the submission by retrieving a usage report. Works with secured Abacus.

We can run Post example with:

```bash
cd ~/workspace/cf-abacus
npm restart
cd node_modules/abacus-demo-client && node src/test/report.js
```

To run the demo client:

```bash
cd ~/workspace/cf-abacus
npm restart
npm run demo
```

## Creating a Resource Provider

To create a resource provider you need to define the following Abacus entities:

* [measures](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/resource-provider-guide.md#measure)
* [metrics](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/resource-provider-guide.md#metric)
* [plans](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/resource-provider-guide.md#plan)

We should start with the measures, then define the metrics and finally decide on what type of plans to use. Once all of the above is defined we can create plans. 

Abacus provides an example implementations of the [provisioning](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/plugins/provisioning) and [account](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/plugins/account) plugins for demo and test purposes. Abacus Integrators must replace this implementations with custom code to satisfy the requirements, processes and product standards in your organization. 

Check with your [Abacus Integrator](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/resource-provider-guide.md#abacus-integrator) on how to create a plan. 

If you want to experiment with the example provisioning and account plugins for local development follow these steps: 

* add the metering, rating and pricing plan files under [plans directory](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/plugins/provisioning/src/plans)
* change the [plan mappings](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/config/mappings/src/plans) for the three plans
* rebuild the project with:

   ```bash
   cd ~/workspace/cf-abacus
   npm run rebuild
   npm start
   ```

The example provisioning plugin will return `404` with `"x-app-name":"abacus-provisioning-plugin"` in case it cannot find a plan by `resource_type` and provisioning `plan_id`:

```
{
  "message": {
    "statusCode": 404,
    "headers": {
      ... headers ...
      "x-app-name": "abacus-provisioning-plugin",
      ... more headers ...
    }
  },
  "statusCode": 404,
  "headers": {
    ... headers ...
    "x-app-name": "abacus-provisioning-plugin",
    ... more headers ...
  }
}
```

Please check the [network issues](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/resource-provider-guide.md#dealing-with-network-issues) section for hints on how to implement the network connectivity to Abacus.
