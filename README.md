# AWS Lambda & Gateway Services in Java

This project demonstrates an introduction to serverless microservices on AWS, implementing and exposing a REST service to calculate the square of an integer using Java, AWS Lambda, and API Gateway.

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. See deployment for notes on how to deploy the project on a live system.

### Prerequisites

What things you need to install the software and how to install them

```
- Git
- Java JDK 8+ (JDK 8 is recommended to maintain compatibility with the original workshop)
- Apache Maven 3.8+
- AWS account with permissions for Lambda and API Gateway
```

### Installing

A step by step series of examples that tell you how to get a development env running


```bash
git clone https://github.com/Rogerrdz/AWS-Lambda-Gateway-Services-en-Java.git
cd AWS-Lambda-Gateway-Services-en-Java
```

And repeat

```bash
mvn clean package
```

until finished

```bash
java -jar target/lamda-0.0.1-SNAPSHOT.jar
```

End with an example of getting some data out of the system or using it for a little demo

```text
Handler for AWS Lambda:
co.edu.escuelaing.lamda.services.MathService::square

Lambda test input:
5

Expected output:
25
```

## Running the tests

Explain how to run the automated tests for this system

```bash
mvn test
```

### Break down into end to end tests

Explain what these tests test and why

```
The workshop E2E tests were executed on AWS:
1. Direct Lambda function test with numeric input.
2. API Gateway invocation test using the value query parameter.
This validates the full Lambda + API Gateway integration.
```

### And coding style tests

Explain what these tests test and why

```bash
# Example with Checkstyle (optional, not configured by default in this repository)
mvn checkstyle:check
```

## Deployment

Add additional notes about how to deploy this on a live system

1. Package the project with Maven: `mvn package`.
2. Create a Lambda function in AWS (Java runtime).
3. Upload the generated artifact and configure the handler:
   `co.edu.escuelaing.lamda.services.MathService::square`.
4. Create a REST API in API Gateway.
5. Add a GET method and integrate it with Lambda.
6. Configure the `value` query string parameter.
7. Configure the mapping template:
   `$input.params("value")`.
8. Deploy to a Stage (for example, Beta) and test the public URL.

### Evidence

Lambda setup:

![Lambda creating function](images/lambda_creating_function.png)
![Lambda function created](images/lambda_function_created.png)
![Lambda zip and handler](images/lambda_charge_zip_file_and_Handler.png)

Lambda testing:

![Lambda test event](images/lambda_testcase.png)
![Lambda previous execution](images/lambda_previously_execution.png)
![Lambda test output](images/lambda_testcase_output.png)

API Gateway setup and tests:

![API Gateway created](images/API_Gateway_created.png)
![API Gateway configuration complete](images/API_Gateway_configuration_complete.png)
![API Gateway test single value](images/API_Gateway_test_single_value.png)
![API Gateway test param value](images/API_Gateway_test_param_value.png)
![API Gateway deployed](images/API_Gateway_deployed.png)
![API Gateway invoked service](images/API_Gateway_invoked_service.png)

## Built With

* [AWS Lambda](https://aws.amazon.com/lambda/) - Compute serverless
* [AWS API Gateway](https://aws.amazon.com/api-gateway/) - API Management
* [Maven](https://maven.apache.org/) - Dependency Management
* [Java](https://www.java.com/) - Programming language

## Contributing

Please read [CONTRIBUTING.md](https://gist.github.com/PurpleBooth/b24679402957c63ec426) for details on our code of conduct, and the process for submitting pull requests to us.

## Versioning

We use [SemVer](http://semver.org/) for versioning. For the versions available, see the [tags on this repository](https://github.com/Rogerrdz/AWS-Lambda-Gateway-Services-en-Java/tags).

## Authors

* **Rogerrdz** - *Initial work* - [Rogerrdz](https://github.com/Rogerrdz)

See also the list of [contributors](https://github.com/Rogerrdz/AWS-Lambda-Gateway-Services-en-Java/contributors) who participated in this project.

## Acknowledgments

* Escuela Colombiana de Ingenieria Julio Garavito
* AWS documentation for Lambda and API Gateway
* Academic workshop introducing serverless microservices
