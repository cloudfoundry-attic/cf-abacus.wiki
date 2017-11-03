# Overview

Abacus follows the Cloud Foundry user authentication and authorization model. It uses _HTTPS_ to provide secure communication and then _OAuth_ to authorize.
Service providers need to generate tokens in order to send usage documents or to retrieve reports. There are two kinds of tokens: _resource token_ and a _service token_. Resource providers need to submit an _OAuth token_ with the usage data for any resource.

# Concepts

* [Usage](#usage)
* [Secure Communication](#secure-communication)
* [Design Constraints](#design-constraints)
* [Authentication and Authorization](#authentication-and-authorization)
   * [Resource tokens](#resource-tokens)
   * [System token](#system-token)
   * [Token issuer](#token-issuer)
   * [Token validation](#token-validation)
   * [Configuration](#configuration)

## Usage

With regards to the processing of submitted usage, the following rules apply:

* Only Resource Providers can submit usage. Resource Providers can submit usage only for their resources.
* In case of processing errors, only an authorized user can reprocess usage that has not been processed yet.
* Only authorized users can view usage reports. Authorized users can view only their usage reports.

## Secure Communication

Abacus uses HTTPS as a way to provide secure communication between:

* Resource Providers and Abacus, and
* internally, between its pipeline steps/components

## Design Constraints

* Follow Cloud Foundry user authentication and authorization model.
* Do not store user credentials and their roles locally.
* Do not ask for user credentials in order to perform the authorization.

# Related Links:

[Authentication and Authorization](Authentication-and-Authorization)
[Installing](Installation)  
[Submitting Usage](Submitting-Usage)  
[Creating a Resource Provider](Creating-a-Resource-Provider)