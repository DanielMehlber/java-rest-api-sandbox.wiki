# Challenges
We have to test

* REST API (request-response testing)
* DataBase (all implementations)

This is very difficult, because we need to mock various components.

# Solutions
## Jersey Test Framework for REST-API test
The Jersey framework not only provides a JAX-RS implementation, but also a testing framework. This means we can talk to our REST-API ***without running a server***.
