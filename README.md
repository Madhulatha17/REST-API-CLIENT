# REST-API-CLIENT

## PROJECT OVERVIEW

This project demonstrates how to consume a public REST API using Java. The application sends HTTP GET requests to a public API, retrieves JSON data, and displays the response in a structured format.

The project uses Java's built-in HttpClient API to communicate with web services.

## FEATURES

* Sends HTTP GET requests
* Consumes REST APIs
* Retrieves JSON responses
* Displays API data
* Exception handling
* Simple console-based application

## TECHNOLOGIES USED

* Java
* HttpClient API
* REST API
* JSON Data

## HOW TO RUN

Compile:

javac RestApiClient.java

Run:

java RestApiClient

The program sends a request to:

https://jsonplaceholder.typicode.com/users/1

and displays the JSON response.

## SAMPLE OUTPUT

Response Status: 200

JSON Response:

{
"id": 1,
"name": "Leanne Graham",
"username": "Bret"
}

## CONCLUSION

This project demonstrates REST API consumption in Java by sending HTTP requests, receiving JSON responses, and displaying the retrieved data in a structured format.
