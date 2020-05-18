## Client-Server Architecture
(fundamental building block of web)
* works on Request-Response model
Example: Facebook

### Client: (UI)
Example: mobile apps, web-based console
Types of client: 
 - Thin Client: which holds only UI of the application (similar to Three-Tier)
 - Thick Client (Fat Client): which holds all/some part of Business logic (similar to Two-Tier).

### Server: 
Web Server: receives request from client process the logic and provides response to client.

Server-side rendering: developers use a server to render the UI on the backend & then send the rendered data to the client.

### HTTP Protocol:
* Defines how the information is exchanged across web. 
* It is a stateless protocol: meaning, independent and has no idea of its previous process. 
WWW uses this request-response HTTP protocol for exchanging data.
[more on HTTP Protocol](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)

### REST API: Representational State Transfer
* It is a software architectural style for implementing web services.
* Web services implemented using the REST architectural style are called RESTful Web services.
* Client-Server communication happens over HTTP.REST API acts as an interface and takes advantage of HTTP methodologies to provide communication between its client and server.
* It improves the performance by enabling the servers to cache the response.

![REST API](https://www.educative.io/api/collection/6064040858091520/6411938009448448/page/6353247012913152/image/6125166331428864)
