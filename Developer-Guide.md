



# Architecture
## AWS services 
This section explains the key decisions regarding the used AWS services in our application.

[[/diagrams/findMe_aws_architecture.drawio.png]]

### AWS Lambda

 **Two Microservices.** We decided to divide our backend into two microservices; the **location-riddle-service** and the **user-service.** The location-riddle-service covers all the game/guessing related functionalities where users can upload location riddles, see the ones of others, rate them, comment on them, and more. The user-service on the other hand covers the whole social media- and user account part.
With this setup we ensure that high traffic on the game/guessing part won't affect the social media/user account part and vice verca. It further allows us to provision single parts of our application more specifically with additional resources when required.

**Microservices deployed to AWS Lamda functions.** We chose to deploy each of the two microservices to a separate AWS Lambda function. Lambda functions allow us to execute code at the exact moment of need without having to provision or manage servers.
The key advantage of these functions is that they automatically scale with the amount of requests per microservices. This makes our setup very cost-efficient as we only pay for the actual traffic. ⁤⁤If there is no traffic, we incur no costs.


### API Gateway

From the client's perspective, our Lambda setup and associated microservices are seamlessly integrated behind an API gateway. This gateway serves as a central point for all incoming requests and enables the combination of multiple AWS services, including Lambda functions. It provides a robust and scalable way to manage API traffic.


### Amazon S3

Both the microservices are provided with their own S3 storage. Amazon S3 offers an easy integration with the other services and is rather common for cost-effective data storage. It is highly available and scalable.


## Third Party Services

### Authorization

**Auth0.** Instead of implementing authorization ourselves, we decided to stick with Auth0. Through that solution, we make sure to follow the newest security standards while not having to deal with the complexity of implementing them. A big advantage is that we don't store any passwords or other sensitive data in our database as this is all covered by Auth0. Auth0 allows the easy use of single sign-on and social login (through google).

**JSON Web Tokens.** When a client communicates with the server, a JSON Web Token is required at all time. Such a token is obtained by the client after authenticating with Auth0. Our microservices then use this token for verifying the client's identity. 





# Software Development Tools
[[/diagrams/findMe_local_development.drawio.png]]
## Localstack
**[Localstack](https://www.localstack.cloud)** is used for emulating the whole AWS cloud architecture locally. The tool spins up a docker container which can then be used for spinning up further containers for the single services.

**[Docker](https://www.docker.com)** is a software for isolating applications with the help of container virtualisation. Docker simplifies the deployment of applications because containers containing all the necessary packages can be easily transported and installed as files on different computers/servers.

## Serverless
For defining, creating and connecting the AWS services, we use [**serverless**](https://www.serverless.com/). With serverless, one can deploy infrastructure and code with one single command. Thanks to this tool, our whole architecture is defined in more or less one YAML file. The advantage of it is that we can use the same file for deployment to different environments. The serverless-localstack plugin allows the seemless integration with Localstack, allowing an easier local development.

## OpenAPI
For automatically generating an API documentation, we are using [OpenAPI](https://www.openapis.org). OpenAPI is a tool that generates a simple view for all Rest-Endpoints facilitating front-end developers' lives by showing what endpoints are exposed and what their expected values are. OpenAPI (formerly known as Swagger) nicely integrates with AWS powertools, thus requiring minimal additional effort by the developers for documentation. 

# Tech Stack

## Python
We decided to use python as our backend language since it allows the easy and quick creation of backend code and offers libraries such as the **AWS powertools** that facilitate the integration with AWS services.

## Ionic,  (TypeScript) 
As our application leverages smartphone capabilities, such as camera access and location services, we decided to build a mobile application. To develop our mobile app across various platforms, we chose the Ionic framework. Ionic allows for native-like mobile development without having to learn platform-specific languages like Swift.

## Angular
Thanks to Ionic, we could select the well known Angular for the frontend. Angular is one of the most common frameworks when it comes to frontend (typescript) development. 