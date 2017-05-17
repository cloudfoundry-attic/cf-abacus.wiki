In order to use the service broker, you need to run the following commands:

1. `cf marketplace` - this lists all the services available to your organization and space.

2. `cf create-service metering standard <service name>`, where _service name_ needs to be unique for your space. With this step three empty plans will be created.

3. `cf bind-service <application name> <service name>`
