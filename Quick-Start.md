## Prerequisites:   
- Your Cloud Foundry Platform has Abacus and [Abacus Broker](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/cf/broker) installed
- You have downloaded and installed [Cloud Foundry Command Line Interface](https://docs.cloudfoundry.org/cf-cli/install-go-cli.html)
- You have downloaded and installed [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- You have a SAP global account with enabled SpaceDeveloper role for your Cloud Foundry space.
- You have logged on to the Cloud Foundry instance using the [Command Line Interface](https://docs.cloudfoundry.org/cf-cli/getting-started.html#login)

## Procedure:

### 1. Create metering service instance
```sh
cf create-service metering standard abacus
```

### 2. Deploy and bind the demo application
```bash
git clone git clone https://github.com/cloudfoundry-incubator/cf-abacus.git
cd cf-abacus/test/broker/src/test/apps/test-app/
cf push --no-start --random-route
cf bind-service abacus-broker-test-app abacus
cf start abacus-broker-test-app
```

### 3. Find Abacus Dashboard URL
Search for dashboard URL in `cf service abacus` output:
```sh
Showing info of service abacus in org <org> / space <space> as <user>...

name:            abacus
service:         metering
bound apps:      abacus-broker-test-app
tags:
plan:            standard
description:     Resource consumption service based on cf-abacus
documentation:
dashboard:       https://abacus-service-dashboard.<domain>/manage/instances/6d79654d-8344-4c08-8117-7f5157d50b2e
```

### 4. Submit usage document
Open the Dashboard URL (found in step #3) in a Web browser, login, and select "Submit usage document" from the Action column. Submit the document.

:exclamation:In order to log in to the Dashboard you should have a **SpaceDeveloper** role assigned to your global account.

### 5. Find application URL
```sh
cf app abacus-broker-test-app
Showing health and status for app abacus-broker-test-app in org <org> / space <space> as <user>...

name:              abacus-broker-test-app
requested state:   started
instances:         1/1
usage:             128M x 1 instances
routes:            abacus-broker-test-app.<domain>
<...>
```

### 6. Get report
In your browser open the app route followed by `/summary/idz:sampleIdentityZoneId`. 

This should look like: `https://abacus-broker-test-app.<domain>/summary/idz:sampleIdentityZoneId`

### 7. Check the report
The `resources/0/plans/0/aggregated_usage/0/windows/4/0` node should contain `quantity: 100` and `summary: 100`.

| [<< Resource Provider Tutorial](Resource-Provider-Tutorial) | [Under the Hood >>](Under-the-Hood)|
 :--------------| ----------------: 

### Related Links:

* [Measures](Measures)
* [Metrics](Metrics)
* [Submit Usage](Submit-Usage)
* [Resource Usage Document](Resource-Usage-Document)
* [Usage Reports](Usage-Reports)