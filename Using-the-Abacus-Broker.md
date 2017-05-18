In order to use the service broker, you need to run the following commands:

1. `cf marketplace`  
This lists all the services available to your organization and space.

2. `cf create-service metering standard <myservice>`, where _myservice_ is the name of your service. The service name has to be unique for your space.   
With this step three empty plans will be created.

3. `cf bind-service <myapp> <myservice>`  
This bind the service instance to your application.
