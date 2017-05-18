The steps below describe the procedure for deploying the Abacus Broker.

1. The following variables need to be changed in the `manifest.yml` with the proper values.

```
    CF_API: https://api
    UAA_SERVER: https://uaa
    PROVISIONING: https://abacus-provisioning-plugin
    COLLECTOR: https://abacus-usage-collector
    BROKER_USER: user
    BROKER_PASSWORD: pass
```

2. Create a security group (_if needed_)

  a. The broker requires access to Cloud Foundry API. **If your Cloud Foundry deployment is not using LB, but rather 
  ha_proxy with a floating IP from a private network** you would need to allow access to it. This can be configured in a 
  security group specified in `groups.json` file.

```
[
    {
    "destination": "<floating_ip_address>",
    "ports": "443",
    "protocol": "tcp"
    }
]
```

2. Execute the following commands:

```js
cf create-security-group cf-api-access groups.json
cf bind-security-group cf-api-access <abacus-ext-cf-broker-org> <abacus-ext-cf-broker-space>
```

where `abacus-ext-cf-broker-org` and `abacus-ext-cf-broker-space` are the organization and space, where you are going to push the application.

3. Run the following commands:

```js
cd lib/cf/broker
npm run cfpack
npm run cfpush

cf start abacus-ext-cf-broker
cf create-service-broker abacus-ext-cf-broker $BROKER_USER $BROKER_PASSWORD https://abacus-ext-cf-broker.<domain>
cf enable-service-access metering
```

where `$BROKER_USER` and `$BROKER_PASSWORD` are defined in the [manifest.yml](https://github.com/cloudfoundry-incubator/cf-abacus-broker/blob/mappings/lib/cf/broker/manifest.yml) and `<domain>` is the landscape apps domain.

# Next Step

[Using the Broker](https://github.com/SAP/cf-abacus/wiki/Using-the-Broker)
