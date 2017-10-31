## Introduction

To address the problem of securing the REST services we could leverage the AWS API gateway to channel the requests and access the REST services without the added overhead of introducing security layer in the REST application.

* The Rest request from the client can be intercepted and modified to pass on the modified request to the service downstream
* AWS allows to leverage the security provided by IAM or also use the API key for additional security.

Following is the API key that is used to secure the REST API services, only PUT, UPDATE and CREATE operations are secured using the AWS API key in the header of HTTP request.

> **x-api-key: o3Of6qaM1k6m0DwfQTfT038PhNa5SW461c6hj6Pm**

The GET operation is unsecured and can be accessed directly via SWAGGER or rest clients.
### [>>DEMO<<](https://app.swaggerhub.com/apis/shourie/customer-application/1)

## Architecture in AWS API Gateway

![Architecture diagram](https://i.imgur.com/QnO6Q6F.png)

## Technology Stack

* AWS API gateway
* AWS DynamoDB
* Swagger 2.0

## Swagger Request GUI
The Amazon API gateway can be accessed by using the Swagger UI hosted on the Swagger hub. [>>Link<<](https://app.swaggerhub.com/apis/shourie/customer-application/1)

## Walkthrough using Swagger 2

Following is the API console UI for the GET operation to retrieve details of the customer

![GET API UI](https://i.imgur.com/5spqPzo.png)

Following is the response for the previous GET request on the AWS API GW

![GET Response](https://i.imgur.com/KsTdUO1.png)

**NOTE:** Use the API key above in the authorize window of Swagger for authenticating PUT, POST and DELETE requests.