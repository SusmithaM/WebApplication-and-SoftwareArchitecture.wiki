## Monolithic: 
A self-contained, single-tiered application, where the entire application code is in a single codebase.
### Pros:
* Simple to build, test and deploy
* Suitable if the requirements are small and simple and the app is expected to handle limited amount of traffic.
* Easy handling and monitoring
### Cons:
* Regression testing and Continuous deployment becomes tough as even a simple code changes requires to re-test and re-deploy entire application.
* Highly prone to Single points of failure.
* As the code size changes, scalability and flexibility issues may arise.
* Incompatible to heterogeneous technologies due to single codebase.
* Not distributed and stateless, therefore not cloud-ready

## Microservice:
Different modules/codebases are responsible for running respective features/tasks that work in conjunction with each other to form a large service.
Microservice architecture follows Single Responsibility and Separation of Concerns principles.
### Pros:
* Easy and clean: app maintenance, feature development, testing and deploying. (different features in different repositories).
* Every service ideally has a separate database (loosely coupled)
* Microservice architecture is inherently designed to scale.
* No Single points of failure or system bottlenecks.
* Every component interacts with each other via a REST API Gateway interface. (Leverage the Heterogeneous Technologies).
* Works best for complex services which expects more traffic loads.
### Cons:
* Needs additional components like Apache Zookeeper, a distributed tracing service for monitoring the nodes.
* Lack of Strong consistency. Things get eventually consistent due to distributed environment.
* Architecture complexity increases.

## Trade-off stories:
* [LinkedIn journey from Monolithic to Microservices.](https://engineering.linkedin.com/architecture/brief-history-scaling-linkedin)
* [Centrifuge: A microservice to monolithic](https://segment.com/blog/introducing-centrifuge/)
* [Segment: Goodbye to microservice](https://segment.com/blog/goodbye-microservices/)
* [Istio: When Not To Do Microservice](https://segment.com/blog/goodbye-microservices/)
* [Are Microservices still worth?](https://www.youtube.com/watch?v=sZd4xTQlrIE&t=44s)

## Micro Frontends:
Micro frontends are separate loosely coupled components of the user interface of an application that are developed applying the principles of microservices on the front end. 
* A single slice goes end to end right from the user interface to the database.
* Every team builds its own user interface component choosing their desired technology and later all these components are integrated together forming the complete user interface of the application. This micro frontend approach averts the need for a dedicated centralized user interface team.
* Integration takes place in 2 ways:
    * integrating micro frontends on client side: having unique links to enable the user to navigate from one page to another. Iframes can be used to combine these links within a specific page.
    * integrating micro frontends on server side: on the user request the complete pre-built page of the website is delivered to the client from the server as opposed to sending individual micro frontends to the client and then having them clubbed there. (helps to cut the load on the client side)