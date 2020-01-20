HTTP
The Hyper Text Transfer Protocol (HTTP) is a stateless request-response application layer protocol. HTTP is used to build distributed, collaborative, hypermedia information systems. HTTP is the foundation for the world wide web. Applications built using HTTP subscribe to the client-server computing model. In the client-server computing model a host designed to provide a service is called a server. Clients are hosts that make requests to that service. The HTTP specification defines how requests and responses should be formatted, but not what a service should represent. HTTP is often associated with serving .html files but is also used to transfer images, videos, .json, .xml, binary executables, and much more.

REST
REST is acronym for REpresentational State Transfer. In layman’s terms, is a means by which we can reference, manipulate, and transfer state. Rest uses a common set of methods (called “verbs”) to operate on the state of a resource (“noun”), generally using HTTP as the transfer protocol.

A “RESTful Endpoint” is a URI that identifies the resource. When addressed with a proper method, you are able to effect state. In normal terms, this means “Performing CRUD operations over HTTP”

RESTful Endpoint: http://api.server.com/api/v1/people

http:// - Protocol/Scheme
api.server.com - Domain or Server
/api/v1 - API Endpoint
/people - The resource (This identifies a collection: all people)
/people/12345 - A more specific resource: The person with id 12345