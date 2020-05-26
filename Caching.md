The process of copying the most frequently used data from a database which is a disk based hardware and storing it in RAM hardware (random access memory).
* ensures low latency and high throughput
* caching can be used on both static and dynamic data (which has TTL).
    * Cache Invalidation: After the TTL ends, the data is purged from the cache and the newly updated data is stored in it.
    * static data can be cached on the client side in the browser or in the local memory.
* can be used to store user sessions
* Key-value data stores primarily implement caching in web applications

Caching maintains expected behavior during network interruptions. Can be used at any layer of the application.
[HTTP Cache](https://web.dev/http-cache/)

## Caching Strategies:
### Cache Aside:
* works along side with the database trying to reduce the hits
* data is lazy loaded on cache: looks into cache first, if not found then looks into database and updates cache.
* mostly used for read-heavy workloads
* data can be inconsistent in cache, as write operation directly writes to database. to avoid this TTL is used in cache.

### Read-Through:
* similar to Cache Aside, the cache always stays consistent with the database.
* also lazy load.
* cache framework takes responsibility to make data consistent

### Write through:
* every information is written into cache before writing into db.
* adds a bit latency
* works well on write-heavy workloads

### Write-Back
* data is directly written to the cache instead of the database. And the cache after some delay as per the business logic writes data to the database.
* A risk in this approach is if the cache fails before the DB is updated, the data might get lost.