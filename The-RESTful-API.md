### Introduction
The RESTfull API is a machine-friendly alternative for using the shell. Request are sent with HTTP GET, POST, PUT and DELETE with path and query parameters and results are returned in JSON format.

### Using the API
You can use the API from an application, a browser or the curl command. For example to get the os version, after the host is up and the host ip address is 192.168.122.89
a call to `curl http://192.168.122.89:8000/os/version` will return the os version.

A call to ` curl -X POST  http://192.168.122.89:8000/os/shutdown` will shotdown the host
### Swagger definition files
[Swagger](http://swagger.wordnik.com) is a REST definition format in JSON. The latest definitions can be found on the git project at https://github.com/cloudius-systems/osv-rest-api
### Using the Swagger-UI

### Adding an API implementation