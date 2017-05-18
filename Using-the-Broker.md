In order to use the service broker, you need to run the following commands:

* `cf marketplace`  
This lists all the services available to your organization and space.

* `cf create-service metering standard <myservice>`, where `<myservice>` is the name of your service. The service name has to be unique for your space.   
With this step three empty plans will be created.

* `cf bind-service <myapp> <myservice>`, where `<myapp>` is the name of your application.  
This bind the service instance to your application.

* `cf restart <myapp>`  
This enables your app to access the service instance.

* `cf unbind-service <myapp> <myservice>`   
Removes the credentials created for your application from the _VCAP_SERVICES_ environment variable.

* `cf delete-service metering standard <myservice>`  
Unbinds the service instance from all apps and deletes it.

