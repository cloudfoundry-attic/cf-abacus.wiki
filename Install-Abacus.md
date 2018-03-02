Abacus runs as a set of applications deployed to Cloud Foundry. Each application is configured to run in multiple instances for availability and performance. Service usage data is stored in CouchDB or MongoDB databases.

# Creating a Billing epoch and Abacus CF bridges

Before starting Abacus for the first time you need to [create your billing epoch](https://docs.cloudfoundry.org/running/managing-cf/usage-events.html#creating-your-billing-epoch). 
Abacus comes with a CF [app bridge](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/cf/applications) and [services bridge](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/cf/services) that act as Resource providers for Cloud Foundry app and service runtime usage. They read Cloud Foundry [usage events](https://docs.cloudfoundry.org/running/managing-cf/usage-events.html) using Cloud Controller [API](http://apidocs.cloudfoundry.org/280/) and report usage to the [Abacus usage collector](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/metering/collector). The Abacus CF bridges enables you to see runtime usage reports for the apps and services, running on your Cloud Foundry instance. 
In order to start Abacus with its CF bridges, you should execute the [purge-events script](https://github.com/cloudfoundry-incubator/cf-abacus/blob/7c63535bb0ae4d28a6fdf974c99ff8de5e30557c/etc/concourse/scripts/purge-events) for your system once. Make sure you have exported the right environment variables and that you have the right [UAA clients](Install-Abacus#uaa-clients) created.
To start the bridges, use the `cf` profile in the following way:

```
npm start -- cf
```

# Local Development

## Deploying Abacus

The following steps assume a local Cloud Foundry deployment created using Bosh-Lite, running on the default local IP assigned by the Bosh-Lite CF installation script. 

```sh
cd cf-abacus

# Point CF CLI to your local Cloud Foundry deployment
# Create a CF security group for the Abacus apps
bin/cfsetup

# Run cf push on the Abacus apps to deploy them to Cloud Foundry
npm run cfpush

# Check the state of the Abacus apps
cf app
```

## Running the Demo

The Abacus demo runs a simple test program that simulates the submission of usage by a Cloud service provider, then gets a daily report for the usage aggregated within a Cloud Foundry organization.

The demo data is stored in a small in-memory [PouchDB](https://pouchdb.com/) test database so the demo is self-contained and you don't need to set up a real CouchDB database in order to run it.

Once the Abacus apps are running on your Cloud Foundry deployment, proceed as follows:
```sh
cd cf-abacus

# Run the demo script
npm run demo -- \
  --collector https://abacus-usage-collector.both-lite.com \
  --reporting https://abacus-usage-reporting.both-lite.com

# You should see usage being submitted and a usage report for the demo organization
```

# Cloud Foundry

## Application Manifests

All application manifests should be customized to reflect the setup of the Cloud Foundry landscape you are using.

### Environment variables

The environment variables that should be set can be divided into the following groups:

<details>
<summary><b>CF-specific</b></summary>

These variables can be obtained from your deployment manifest or the CF CLI target.

````
API: https://api.<domain>:443
AUTH_SERVER: https://api.<domain>:443
JWTALGO: RS256
JWTKEY: -----BEGIN PUBLIC KEY-----
<  UAA public key >
-----END PUBLIC KEY-----
````
</details>

<details>
<summary><b>Abacus landscape</b></summary>

These include installation-specific variables: _UAA client IDs_, _secrets_, and _application names_.

````
CF_CLIENT_ID: abacus-cf-bridge
CF_CLIENT_SECRET: <secret>
CLIENT_ID: abacus-linux-container
CLIENT_SECRET: <secret>
COLLECTOR: abacus-usage-collector
EUREKA: abacus-eureka-plugin
EUREKA_USER: abacus-hystrix
EUREKA_PASSWORD: <secret>
SECURED: true
````
</details>

<details>
<summary><b>Abacus-specific</b></summary>

These include variables related to _scaling_, _debugging_, and _plan handling_.

````
EVAL_VMTYPE: vm
DEBUG: e-abacus-*
NODE_MODULES_CACHE: false
NODE_OPTS: --max_old_space_size=256
BATCH_SIZE: 50
THROTTLE: 100
````
</details>

<details>
<summary><b>DB</b></summary>

These allow you to specify what _DB_ should be used (service or external URL), _type of database_, and finally, specify app-level sharding if needed.

````
DBALIAS: db-common
DBCLIENT: abacus-mongoclient
````
</details>

### Example manifests

<details>
<summary><b>Applications bridge</b></summary>

````
### CF installation ###
API: https://api.<domain>:443
AUTH_SERVER: https://api.<domain>:443
JWTALGO: RS256
JWTKEY: -----BEGIN PUBLIC KEY-----
<  UAA public key >
-----END PUBLIC KEY-----

PRIMARY_DOMAIN: <domain>

### Abacus landscape ###
CF_CLIENT_ID: abacus-cf-bridge
CF_CLIENT_SECRET: <secret>
CLIENT_ID: abacus-linux-container
CLIENT_SECRET: <secret>
COLLECTOR: abacus-usage-collector
EUREKA: abacus-eureka-plugin
EUREKA_USER: abacus-hystrix
EUREKA_PASSWORD: <secret>
SECURED: true

### Abacus specific ###
EVAL_VMTYPE: vm
DEBUG: e-abacus-*
NODE_MODULES_CACHE: false
NODE_OPTS: --max_old_space_size=256
BATCH_SIZE: 50
THROTTLE: 100

### DB ###
DBALIAS: db-common
DBCLIENT: abacus-mongoclient
````

</details>

<details>
<summary><b>Accumulator</b></summary>

The accumulators use the following set of variables:

```
ACCOUNT: abacus-account-plugin
AGGREGATOR: abacus-usage-aggregator
API: https://api.<domain>:443
AUTH_SERVER: https://api.<domain>:443
BATCH_SIZE: 50
CLIENT_ID: abacus
CLIENT_SECRET: <secret>
CONF: large
DBALIAS: db-common
DBCLIENT: abacus-mongoclient
DEBUG: e-abacus-*
EUREKA: abacus-eureka-plugin
EUREKA_USER: abacus-hystrix
EUREKA_PASSWORD: <secret>
EVAL_TIMEOUT: 800
EVAL_VMTYPE: vm
JWTALGO: RS256
JWTKEY: -----BEGIN PUBLIC KEY-----
<UAA public key>
-----END PUBLIC KEY-----

NODE_MODULES_CACHE: false
NODE_OPTS: --max_old_space_size=256
PRIMARY_DOMAIN: <domain>
PROVISIONING: abacus-provisioning-plugin
REPLAY: 1800000
SAMPLING: 1h
SECURED: true
SLACK: 5D
THROTTLE: 100
```

Note that we have `SAMPLING` above, that means accumulator will create a new accumulated data document every hour. This reduces the amount of data in the DB, but also means we can lose 1h of data in case of crash, corrupted database, and so forth.

Also we do a replay of our input DB to guarantee no data is stuck in our input DBs by supplying `REPLAY` with a value of 30 minutes. In this way we allow our applications to be down for updates for up to 30 minutes.
</details>

## UAA Clients

There are several UAA clients that Abacus needs to function correctly in secured mode. In case you use the application and service bridges, you need to create UAA clients to fetch usage events from Cloud Controller. All of these are created by our [Concourse pipeline](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/etc/concourse).

Additionally each [Resource Provider](Roles#resource-provider) needs to authenticate via token. We automate this via [Abacus broker](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/cf/broker).

All UAA client IDs and secrets can be changed, but they should contain the right scopes that Abacus uses for authentication/authorization of Resource Providers.

## Database

Abacus requires CouchDB or MongoDB databases. [Abacus Integrators](Roles#abacus-integrator) can:
* use Cloud Foundry service broker providing a database instance   
* use user-provided services
* specify DB URL directly with `DB` environment variable in application manifests

To use the last two approaches you should set `create-db-service: false` in our Concourse pipeline, as you don't need a DB service instance to be created in this case.

| [<< Abacus Integrator Tutorial](Abacus-Integrator-Tutorial) | [Set up Concourse >>](Set-up-Concourse)|
 :--------------| ----------------: 

# Related Links:

* [Roles](Roles)
* [Secure Abacus](Secure-Abacus) 
* [Scale Abacus](Scale-Abacus)