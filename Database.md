To hold data.

### Structured Data: 
* which has a certain structure, typically stored in a database in a normalized fashion.
* Can be accessed directly without any preparation logic.
* SQL (Structured Query language) is used to manage this type of data.

### Unstructured Data:
* does not have any structure.
* usually consists of heterogeneous type of data.
* Cannot be accessed directly, need some data preparation step in order to process the raw data to desired form.
* often encountered in Data Analytics

### Semi-structured Data:
* mix of structured and unstructured data.
* often stored in data transport formats like XML or JSON.

### User state:
* information of activity of the user performed on a website.
* User can continue his previous activity from where he left off.
* This kind of feature improves browser experience.

## Types of Databases:
### Relational Database:
* A Database which can hold structured form of data and their **relationships** (like one to one, one to many, etc).
* Saves data in a **normalized** fashion which ensures **consistency**. (a unique entity can occur only once in simplest and atomic form and is not spread throughout the database.)
* **ACID**: 
    * Atomicity: either all or nothing (treated as a single unit).
    * Consistency: ensure the transaction can only bring the database from a valid state to another.
    * Isolation: ensures transactions happen concurrently (multiple transactions can happen at the same time without effecting one another)
    * Durability: guarantees if one transaction is committed, it will remain committed even in case of system failure. This means the completed transactions are stored in non-volatile memory.

Every state i.e initial state (A) and the final state(B) in the transaction are consistent and durable. A relational database ensures that the system is either in state A or state B at all times. If anything fails, the system goes back to state A.
Mostly used: when application is based on transactions, relationships and high data consistency.

Example: [Facebook uses MySQL as primary database to store its social data.](https://www.8bitmen.com/what-database-does-facebook-use-a-1000-feet-deep-dive/)



