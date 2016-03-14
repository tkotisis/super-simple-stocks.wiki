# Supplementary Specification

##Index
* [Revision History](#revision-history)

## Revision History
| Version | Date | Description | Author |
| :--- | :--- | :--- | :--- |
| Inception Draft | Feb 27, 2016 | First draft. | Sakis Kotisis |

## Main

### Introduction
This document is the repository for all Super Simple Stocks requirements not captured in the use cases.

### Functionality
#### Logging
All errors *must* be logged to persistent storage.

#### Security
Exchange service client requests _should_ be authenticated and authorized before being propagated to the exchange.
Authorization and authentication will be examined in another iteration.

### Usability
A command line interface has been implemented for the exchange client.
Since the service is exposed as a collection of jax-rs services, other GUI clients should be trivial to implement.

### Reliability

#### Recoverability
Data is not persisted, and if the service stops all data is lost.

### Performance
The exchange service _should_ be able to handle a throughput of several thousand orders and trades per second on a regular pc.  
Several design decisions were made with that goal in mind.  
For example, maps are used to handle orders and trades per stock.  
However, concurrency has not been optimized and locking is as simple as possible.

### Components
All application modules share the following dependencies:
* _slf4j_ and _logback_ for logging
* _JUnit_ for unit testing
* _Mockito_ for mocking

#### Web application
The web application requires a servlet container supporting:
* Servlet Specification API 3.1 (JSR 340)
* Contexts and Dependency Injection 1.1 (JSR 346)
* Dependency Injection 1.0 (JSR 330)
* Java API for RESTful Web Services 2.0 (JAX-RS) (JSR 339)

For simplicity and ease of use, _jetty_ has been embedded and configured into the maven module.  
_Weld_ and _jersey_ were plugged into embedded _jetty_ to provide some of the above requirements, which _jetty_ does not provide by default.

_Jackson_ was used as _jerseys'_ JSON provider.

Also, _cdi-unit_ was used for dependency injection within the integration tests.

Finally, the *Apache commons Math* library was used to calculate the GBCE All Share Index.

#### Client
The client includes the _jersey_ client library.
