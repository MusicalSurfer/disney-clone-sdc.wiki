# System Design Research

## Back-end System Optimization Research

### What is caching?

Caching is a common technique to enhance system performance and reduce response time. Caching plays a crucial role in improving the efficiency of various applications and systems. A typical system architecture involves several layers of caching. On the front-end, web browsers can cache HTTP responses to enable faster retrieval of data. When you request data over HTTP for the first time, and it is returned with a HTTP policy in the HTTP header. If you request the same data again, the browser returns the data from it's cache if available.

### Content Delivery Network (CDN)

Content Delivery Network (CDNs) are widely used to improve the delivery of static content (images, videos, and other web assets). When a user requests data from the CDN, the CDN looks for requested content in the cache. If the content is not already in the cache, the CDN fetches it from the origin server and caches it on the edge servers. When another user requests the same content, the CDN can deliver the content directly from it's cache.

### Different types of caches

Distributed caches such as [Redis](https://redis.com/), can store key-value pairs in memory, providing high read/write performance compared to traditional databases. 

Full-text search engines like [Elastic Search](https://www.elastic.co/) can index data for document search and log search, providing quick access to data. 

Even within the database, there are multiple options for caching available. Data is typically written in a write-ahead log (WAL) before being indexed in a B-tree. The buffer pool is a memory area used to cache query results, while materialized views can precompute query results for faster performance. The transaction log records all transactions and updates to the database, while the replication log tracks the replication state in a database cluster. 

### Load Balancers

Some load balancers can cahce resources to reduce the load on back-end servers. When a user requests content from a server behind a load balancer, the load balancer can cache the response and serve it directly to future users who request the same content. This can reduce load and response times. 

### Redis

#### Set up Redis in Docker

* Open terminal and pull the Redis image from Docker hub
```bash
docker pull redis
```
* Run the container
```bash
docker run --name my-redis -d -p 6379:6379 redis
```
This starts a new container named my-redis, runs it in the background (-d), maps it to port 6379 in the container and your host machine (6379 is default for redis).

* You can optionally start another container to interact with the Redis CLI
```bash
docker run -it --network host --rm redis redis-cli -h localhost
```
* To stop the redis container, you can use
```bash
docker stop my-redis
```

#### Creating api caching example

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

* Create a JS file to work in
```bash
touch api.js
```
* Import axios, dotenv, and ioredis
```JavaScript
import axios from 'axios';
import dotenv from 'dotenv';
import Redis from 'ioredis';
```