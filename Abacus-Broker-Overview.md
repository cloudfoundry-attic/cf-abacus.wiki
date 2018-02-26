# Overview

Abacus provides usage metering and aggregation for Cloud Foundry (CF) services. Refer to the [documentation](https://github.com/cloudfoundry-incubator/cf-abacus/wiki) for an overview of Abacus and to familiarize yourself with the required concepts. 

As with other CF Services, you can find the Abacus service in the Service Marketplace. 

You need to create an instance of the Abacus service and bind the resource provider application to this instance. The Abacus broker then creates a template Abacus plan and UAA clients.

The Abacus Service dashboard provides user interface to define and manage the resource provider plans.

# Limitations

The current implementation of the broker supports only secured Abacus installations.

# Next Steps:

[Deploying the Broker](../wiki/Deploying)  
[Development Tutorial](../wiki/Development-Tutorial)  
[Endpoints](../wiki/Endpoints)
