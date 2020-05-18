# Welcome to the SoftwareArchitecture wiki!

### Topics
* architectural styles : client-server, microservices, peer to peer decentralized architecture
* data flow in a web application
* scalability and high availability


***


## Software Development Process:
1. Requirement Gathering and Analysis
2. High-level design document : all possible use-cases, corner cases
3. Choosing the right technology stack:
      * POC - Proof Of Concept
4. Then comes the main code.


POC: 
* A POC helps us get a closer, more hands-on view of the technology & the basic use case implementation. 
* We get an insight into the pros and cons of the tech, performance or other technical limitations if any.
* It helps with the learning curve if we’re working with completely new tech, also the non-technical people like the product owners, stakeholders have something concrete to play with & to base their further decisions on.

###  Tiers in Software Architecture:
Tier: Logical separation of components in an application/service

### **Single-tier Application**: where all components (ex: UI, backend logic & database) reside in one machine.
   examples: MS office, editing softwares, desktop apps.

_Advantages:_
No network latency as every component resides in one machine
Fast and easy to retrieve data
ensures data safety, as data doesn't flow outside the machine

_Disadvantages:_
No control over the application
Vulnerable and low security for business.
Performance and appearance might not be efficient as it depends on the user's machine.

### **Two-tier Application**: involves a client (machine for - UI & business logic) and a server (machine - database) 
Examples: Planner or productivity or games app

_Advantages:_
fewer network calls to the backend server (as UI and code reside in the same machine, results in low latency of the application). (also no major harm if code is accessed by the user). A call is made to the database only when user is done with his changes and wants to save it.
economical (as there will be fewer server calls).

### **Three-tier Applications**: 3 separate machines for UI, backend code and database. (popular in industry)
Example: Blogs, news websites.

### **N-tier Applications**: has more than 3 components
Example: Instagram, Uber, Facebook

Other components include: cache, message queue etc.

Reason for N-tiers is due to the following 2 principles:
* Single Responsibility Principle : giving only one responsibility for a component and making it flawless.
* Separation of Concerns: Concerning only about that component's work.





 

