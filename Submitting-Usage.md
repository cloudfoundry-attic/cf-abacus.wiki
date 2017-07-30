In order to submit a usage document, use the [insert method](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/api.md#method-insert), described in the API doc with the URL of the Abacus usage collector. You can see the structure of the data which is to be sent through a Usage Document [here](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/api.md#json-representation).

The collector is usually accessed via `https://abacus-usage-collector.<cf-domain>`. Contact your Abacus Integrator to obtain the exact URL.

## Security

Abacus can work in secured and non-secured modes. Please contact your Abacus integrator to check if Abacus is secured.

A secured Abacus would require [resource token](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/security.md#resource-tokens) for the submission of every usage document. The token can be obtained from [token issuer](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/security.md#token-issuer).

**_Note:_** Abacus provides the [oauth module](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/utils/oauth) to help with obtaining the needed token. For more information about how to use it, see the [Demo client](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/demo/client/src/test/test.js) example.

## Examples

Abacus provides several examples on how to submit usage:

* [Post usage](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/demo/client/src/test/post.js)

   Submits usage to non-secured Abacus.

* [Demo client](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/demo/client/src/test/test.js)

   Simulates a Service Provider and Report Consumer. Submits usage and verifies the submission by retrieving a usage report. Works with secured Abacus.

To run _Post_ example:

```bash
cd ~/workspace/cf-abacus
npm restart
cd node_modules/abacus-demo-client && node src/test/report.js
```

To run demo client:

```bash
cd ~/workspace/cf-abacus
npm restart
npm run demo
```

## Possible Response Codes When Submitting Usage:

| Code       | Description | 
| ------------- |:-------------:| 
|201 |          Successful submission of the usage document with no response body|
|409 |          The submitted usage document has a timestamp older than the slack window or the submitted usage is duplicate (where all the IDs are the same, and metric may or may not be the same) with that of an already accepted document|
|400 |        A field in the usage document is missing, i.e the organization field is missing. The response body will have a `JSON` object mentioning the missing field |
|404 |         A value in one of the ID fields is invalid or is missing|
|403  |         Insufficient scope error, encountered when the `resource_id` value is invalid|
|500  |         Server Error |

## Related Links
 
[Creating a Resource Provider](Creating-a-Resource-Provider)  
[Security](Security)