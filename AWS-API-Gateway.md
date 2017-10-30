To address the problem of securing the REST services we could leverage the AWS API gateway to channel the requests and access the REST services without the added overhead of introducing security layer in the REST application.

* The Rest request from the client can be intercepted and modified to pass on the modified request to the service downstream
* AWS allows to leverage the security provided by IAM or also use the API key for additional security.

Following is the API key that is used to secure the REST API services, only PUT, UPDATE and CREATE operations are secured using the AWS API key in the header of HTTP request.

> x-api-key = o3Of6qaM1k6m0DwfQTfT038PhNa5SW461c6hj6Pm

The GET operation is unsecured and can be accessed directly via SWAGGER or rest clients.