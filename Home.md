# System Design Research

## Vertical vs Horizontal scaling

Vertical scaling is adding more power to your existing server. This can be adding RAM, storage, CPUs, or network bandwidth. 
**Pros include:**
- Easier to upgrade existing hardware
- Cost effective in the short term
- Easy maintenance since everything runs on one machine

**Cons include:**
- Single point of failure
- Limited scaling headroom
- High cost at large scale

Horizontal scaling adds more servers to the infrastructure and distributing work across them. Cloud services have simplified this approach immensely.
**Pros include:**
- High availability
- Predictable growth headroom
- Improved performance
- Lower cost over time

**Cons include:**
- Complex to implement
- Higher upfront cost due to significant development effort

Factors to consider when choosing between scaling options:
- Budget: Vertical scaling is cheaper upfront but horizontal scaling is cheaper in the long run.
- Workload: If your load is unpredictable, horizontal scaling can scale automatically to your needs.
- Performance: If your application requires complex sharding or high performance, horizontal scaling can handle this well.

## **Reverse Proxy** vs **API Gateway** vs **Load Balancer**

While these components are independent from each other, they are often used together to harden web scale applications. 

### Reverse Proxy

A reverse proxy acts as a intermediary between client requests and one or more servers. It forwards client requests to the appropriate server and returns the server's response to the client. Reverse proxies provide increased security by hiding the identity of the backend servers. They also offer load distribution, SSL termination, compression, and caching. It can still be useful even for a single server offering a public face for the server and managing requests efficiently. 

![Screenshot 2024-03-13 at 16 10 28 (2)](https://github.com/MusicalSurfer/disney-clone-sdc/assets/121247975/550588e3-53e1-4299-8a1d-2b93695497c7)

### API Gateway

A API gateway is a evolution in managing service oriented architectures. It acts as a single point of entry for a collection of api services. It handles tasks such as routing requests, authentication/authorization, monitoring, and rate limiting. API gateways are especially important in microservices architectures where they provide a unified interface for managing the complexity of multiple services. API gateways ensure secure and efficient communication between clients and services. 

![Screenshot 2024-03-13 at 16 10 46 (2)](https://github.com/MusicalSurfer/disney-clone-sdc/assets/121247975/f034d375-d591-4bb2-9a59-1083b6eab8ed)

### [Load balancer](https://www.youtube.com/watch?v=gMIslJN44P0&list=PL9nWRykSBSFgkCmkYdEfmXHX71m1UybNL)

A load balancer distributes incoming network requests across group of backend server and ensures high availability and reliability by directing requests only to healthy servers and dynamically add or removing servers as requests fluctuate. They use various algorithms like round robin, least connections, and IP hash to efficiently distribute network load.

#### How to get started with load balancing

The easiest way to get started with load balancing is to take advantage of a cloud service provider like AWS, google cloud, and Azure. They offer this functionality very easily with just a couple of clicks.

#### Round Robin Algorithm

Round robin algorithm is when the load balancer receives a request, the lb will cycle between available servers one after another to split the load.

#### Load Based Algorithms

The load based algorithm diverts traffic based on the current load of available servers. The lb will determine which of the available machines have the least connections and divert traffic or check resource metrics of performance and make the routing decision then.

## [Database Sharding](https://www.youtube.com/watch?v=hdxdhCpgYo8&t=131s)

Database Sharding is when you scale a database horizontally by adding more databases that their own sections overall available data. This approach was once attempted by adding replicas of the database to clone more instances of the database. There was one master node that the leader of the other read replicas. The master node is responsible for receiving all write requests. Eventual consistency becomes a problem with this when the master node propagated data from a write request to the read replicas. This means the the read replicas will have stale data while that asynchronous action occurs. 

A solution to this is Sharding. When sharding, you have multiple databases that separate different data to each one. For example, if you have 2 shards, each shard has it's own master node and in this example, customers with the id of 1 and 2 are located on shard 1, and customers with the id of 3 and 4 are on shard 2. When a query comes in, it will be directed to a routing layer that then points to the correct shard where the data is located.

Pros include:
- Scalability
- Availability
- Fault tolerance: If one database is down, then there is still a subset of customers that are still operational. 

Cons include:
- Complexity: Partition mapping (algorithmic approach or a db that has a main table the stores data locations between shards) as well as the routing layer that interacts with the db on your behalf. Non uniformity of data proves challenging when one shard requires more resources than the other requiring Re-sharding.
- Complicated queries: Analytical queries become more complicated since the routing layer needs to grab data from each shard, combine it, and return to sender.


![Screenshot 2024-03-14 at 12 24 08 (2)](https://github.com/MusicalSurfer/disney-clone-sdc/assets/121247975/d5fde252-d8d9-4ade-9582-c82856ba2ac8)

## Caching

### What is caching?

Caching is a common technique to enhance system performance and reduce response time. Caching plays a crucial role in improving the efficiency of various applications and systems. A typical system architecture involves several layers of caching. On the front-end, web browsers can cache HTTP responses to enable faster retrieval of data. When you request data over HTTP for the first time, and it is returned with a HTTP policy in the HTTP header. If you request the same data again, the browser returns the data from it's cache if available.

### Different types of caches

Distributed caches such as [Redis](https://redis.com/), can store key-value pairs in memory, providing high read/write performance compared to traditional databases. 

Full-text search engines like [Elastic Search](https://www.elastic.co/) can index data for document search and log search, providing quick access to data. 

Even within the database, there are multiple options for caching available. Data is typically written in a write-ahead log (WAL) before being indexed in a B-tree. The buffer pool is a memory area used to cache query results, while materialized views can precompute query results for faster performance. The transaction log records all transactions and updates to the database, while the replication log tracks the replication state in a database cluster. 

## Caching Pitfalls

[Video](https://www.youtube.com/watch?v=wh98s0XhMmQ)

### Cache Stampede

Cache stampede happens when cached data expires under extreme load and multiple threads across the web cluster may try refreshing the expired data at the same time. This flood of requests could overwhelm the database, causing system failure, and preventing the data from being re-cached.

#### Solutions

##### Locking

Upon a cache miss, each request attempts to acquire a lock for that cache key before recomputing the expired page. if the lock is not acquired, the request can do one of three options: 
- 1: Wait until the value is recomputed by another thread. 
- 2: The request can immediately return a "Not found" response and let the client handle the situation with a backoff retry. 
- 3: The system can retain a "stale" version of the cached item to be used temporarily while the new value is recomputed. 

Locking requires a additional write operation for the lock itself, and implementing lock acquisition correctly can be challenging. 

[More info on Locking](https://www.geeksforgeeks.org/cache-locks-to-overcome-cache-stampede-problem/)

##### Offloading recomputation to external process

This can be done either proactively for when the cached data is about to expire, or retroactively when a cache miss occurs. This approach adds another moving part to the architecture that requires careful ongoing maintenance and monitoring.

![Screenshot 2024-03-13 at 16 51 56 (2)](https://github.com/MusicalSurfer/disney-clone-sdc/assets/121247975/1dfff60b-fc83-4fd0-8355-22f0a7b0ba61)

##### Probabilistic early expiration

In this strategy, each request has a small chance of proactively triggering recomputation of the cache value before it's actual expiration. The likelihood increases as it gets closer to the expiration time of the cached data. This early refreshing mitigates the impact of the stampede since fewer processes will expire.

### Cache Penetration

Cache penetration happens when a request is made to data that doesn't exist in the cache or database. This results in unnecessary load, as the system tries to retrieve non-existent data. This can bring down the system if the request volume is high.

#### Solutions

##### Placeholder values

To mitigate cache penetration, you can implement placeholder values for non-existent keys. Follow-up requests for the same missing data hit the placeholders in the cahce instead of pointlessly hitting the db again.

##### Set appropriate TTL values

This requires careful tuning to avoid significant cache resource consumption. This is especially true for systems with many lookups of non-existent keys.

##### Bloom filter

Bloom filters are space efficient probabilistic data structure for quickly checking if elements are in a set before querying a database.
When new records are added to storage, they are added to the bloom filter. Before checking records, the application checks the bloom filter first. If it is absent, a null is returned immediately. [Video about Bloom Filters](https://www.youtube.com/watch?v=V3pzxngeLqw)

![Screenshot 2024-03-13 at 17 06 59 (2)](https://github.com/MusicalSurfer/disney-clone-sdc/assets/121247975/ccb4d445-517b-4d51-841d-0e8295a9a996)

### Cache Crash

When a entire cache system goes down, every single request hits the db. This sudden spike of traffic and can easily overwhelm the system.

#### Solutions

##### Circuit Breaker

Temporarily blocks incoming requests when a system is clearly overloaded.

##### Deploy Cache Cluster

Deploy highly available cache cluster with redundancy. If parts of the cache goes down, other remain operational. The goal is to reduce severity of full crashes. 

##### Cashe Prewarming

Critical after a cold start of the cache, essential data is proactively populated in the cold cache before it is put into service.

## Content Delivery Network (CDN)

Content Delivery Network (CDNs) are widely used to improve the delivery of static content (images, videos, and other web assets). When a user requests data from the CDN, the CDN looks for requested content in the cache. If the content is not already in the cache, the CDN fetches it from the origin server and caches it on the edge servers. When another user requests the same content, the CDN can deliver the content directly from it's cache.

## [NGINX](https://www.nginx.com/)

### What is NGINX?

NGINX serves as both a [load balancer](https://github.com/MusicalSurfer/disney-clone-sdc/wiki#load-balancer) and a [reverse proxy](https://github.com/MusicalSurfer/disney-clone-sdc/wiki#reverse-proxy).

### Typical Setup

NGINX can sit in front of backend servers acting as a load balancer by distributing incoming requests to the backend servers based on configured rules. It can also serve as a reverse proxy by caching responses, managing SSL termination, and providing additional security features.

## Redis

### What is Redis?

Redis stands for Remote Dictionary Server, and is used as a database, cache, and message broker. 

### Redis Key Features:
* In-memory storage: Redis stores data in memory, which makes it extremely fast. It can also persist data to disk for durability.

* Key-Value Store: At its core, Redis is a key-value store. It allows you to store data associated with a key, and later retrieve the data using that key.

* Support for various data types: Unlike many other key-value stores, Redis supports a wide variety of data types, including lists, sets, sorted sets, and more. This makes it versatile for a wide range of use cases.

* Pub/Sub capabilities: Redis has built-in support for Pub/Sub. This makes it useful as a message broker in a microservices architecture.

* Built-in replication: Redis has master-slave replication capabilities. This allows you to have multiple copies of your data for high availability and fault tolerance.

* Used for caching: Because of its high performance and support for data expiration, Redis is often used as a caching layer in applications to speed up read operations and reduce load on databases.

* Atomic operations: Redis operations are atomic, which ensures that if two clients concurrently access Redis, they will not affect each other.

### Why Redis is used for caching

* Speed: Redis is an in-memory data store, meaning it stores data in the RAM, which makes data access extremely fast. This is ideal for a cache, where the primary goal is to serve data as quickly as possible.

* Persistence: Redis has options for persisting data to disk. While this is not typically used in a caching scenario, it can be useful in certain cases where you want the cache to survive server restarts.

* Eviction policies: Redis supports various eviction policies. When the memory is full, Redis can automatically remove less important data to make room for new data.

* TTL (Time To Live): Redis allows setting a TTL on keys, after which the key will be automatically deleted. This is a common requirement in caching scenarios, where you want to cache data for a certain period of time.

* Scalability: Redis can be easily scaled to support high throughput and large datasets.

### Helpful Redis Commands

* keys *: Displays all keys in the Redis server

* flushdb: Deletes all keys on the Redis server

* TTL "namegoeshere": Displays the time to live a key has.

### Set up Redis in Docker

* Open terminal and pull the Redis image from Docker hub
```bash
docker pull redis
```
* Run the container
```bash
docker run --name my-redis -d -p 6379:6379 redis
```
This starts a new container named my-redis, runs it in the background (-d), maps it to port 6379 in the container and your host machine (6379 is default for redis).

* You can optionally start another container to interact with the Redis CLI and is removed after exiting
```bash
docker run -it --network host --rm redis redis-cli -h localhost
```
* To stop the redis container, you can use
```bash
docker stop my-redis
```

### Creating api caching example: [Video tutorial](https://www.youtube.com/watch?v=ztLsihiCHic)

* Create a new folder
```bash
mkdir api_caching
```
* Navigate into the folder
```bash
cd api_caching
```
* Create a new node instance
```bash
npm init
```
* Install axios and ioredis
```bash
npm install axios ioredis
```

Axios allows you to make HTTP requests to a URL and ioredis is a client for JS
See [Set up Redis in Docker](https://github.com/MusicalSurfer/disney-clone-sdc/wiki#set-up-redis-in-docker) for running a redis container in docker (required).

* Create a JS and .env file to work in
```bash
touch api.js
touch .env
```
* Import axios, dotenv, and ioredis
```JavaScript
import axios from 'axios';
import dotenv from 'dotenv';
import Redis from 'ioredis';
```
* Invoke the dotenv config, declare your api key (if applicable), and declare any other variables you need
```JavaScript
dotenv.config();
const apiKey = process.env.WEATHER_API_KEY;
const city = "Oakland";
```
* Connect to your Redis server
```JavaScript
const redis = new Redis({
  'port': 6379,
  'host': 'localhost'
})
```
* In this example we will be hitting a weather API from [openweathermap.org](https://openweathermap.org/current#name)
```JavaScript
const cityEndpoint = (city) => `http://api.openweathermap.org/data/2.5/weather?q=${city}&units=imperial&appid=${process.env.WEATHER_API_KEY}`
```
* Create a function that returns the data if it has already been cached, and if not stores the api hit as a result of a cache miss in the cache
```JavaScript
const getWeather = async (city) => {
  // check if we have a cached value of the city weather
  let cacheEntry = await redis.get(`weather:${city}`)

  // if we have a cache hit
  if (cacheEntry) {
    // this is called a cache hit. There are also cache misses
    cacheEntry = JSON.parse(cacheEntry);
    // return that entry
    return { ...cacheEntry, 'source': 'cache' };
  }
  // otherwise we get a cache miss, call api for response
  let apiResponse = await axios.get(cityEndpoint(city));
  // store api response in cache
  redis.set(`weather:${city}`, JSON.stringify(apiResponse.data), 'EX', 3600); 
  // 'EX' sets expiration of cached data to number of seconds(3600/1hr)
  return { ...apiResponse.data, 'source': 'API' };
}
```
* Declare some variables to check how fast the hit takes and invoke the function
```JavaScript
const t0 = new Date().getTime();
let weather = await getWeather(city);
const t1 = new Date().getTime();
weather.responseTime = `${t1 - t0}ms`;
console.log(weather);
process.exit();
```
* Completed code example
```JavaScript
import axios from 'axios';
import dotenv from 'dotenv';
import Redis from 'ioredis';
dotenv.config();
const apiKey = process.env.WEATHER_API_KEY;
const city = "Oakland";

const redis = new Redis({
  'port': 6379,
  'host': 'localhost'
})

const cityEndpoint = (city) => `http://api.openweathermap.org/data/2.5/weather?q=${city}&units=imperial&appid=${process.env.WEATHER_API_KEY}`

const getWeather = async (city) => {
  // check if we have a cached value of the city weather
  let cacheEntry = await redis.get(`weather:${city}`)

  // if we have a cache hit
  if (cacheEntry) {
    // this is called a cache hit. There are also cache misses
    cacheEntry = JSON.parse(cacheEntry);
    // return that entry
    return { ...cacheEntry, 'source': 'cache' };
  }
  // otherwise we get a cache miss, call api for response
  let apiResponse = await axios.get(cityEndpoint(city));
  // store api response in cache
  redis.set(`weather:${city}`, JSON.stringify(apiResponse.data), 'EX', 3600); 
// 'EX' sets expiration of cached data to number of seconds (3600/1hr)
  return { ...apiResponse.data, 'source': 'API' };
}

const t0 = new Date().getTime();
let weather = await getWeather(city);
const t1 = new Date().getTime();
weather.responseTime = `${t1 - t0}ms`;
console.log(weather);
process.exit();
```

* Now when the program is ran, the first API hit will come back with the source of "API" and the second time will return a source of "cache"

<img width="1280" alt="Screenshot 2024-03-13 at 14 49 23" src="https://github.com/MusicalSurfer/disney-clone-sdc/assets/121247975/19d42857-6007-43c6-858e-2f83b9cd7328">

<img width="1280" alt="Screenshot 2024-03-13 at 14 49 48" src="https://github.com/MusicalSurfer/disney-clone-sdc/assets/121247975/1e400145-2b1f-4e61-ba7b-78be0bfefbef">
