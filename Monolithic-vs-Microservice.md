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
Different modules are responsible for running respective features and tasks of an app.

[LinkedIn journey from Monolithic to Microservices.](https://engineering.linkedin.com/architecture/brief-history-scaling-linkedin)