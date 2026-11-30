# Nginx (Engine-X) — Complete Learning Guide

## 1. What is Nginx?

**Nginx (pronounced Engine-X)** is a web server that can also be used as:

- Reverse Proxy
- Load Balancer
- HTTP Web Server
- Static File Server
- SSL/TLS Termination Layer
- Content Cache

In simple words, Nginx acts as a middle layer between users and your application servers.

It receives incoming requests and decides where those requests should go.

---

## 2. Why do we need Nginx?

Suppose you have developed an application:

- Frontend: React
- Backend: NestJS
- Database: PostgreSQL

Your backend is running on port 3000.

Your frontend is running on port 5173 during development.

Without Nginx, users may need to access your applications directly through different ports.

With Nginx, users can access your application through a single domain.

### Example

| Application | Address |
|---|---|
| React | localhost:5173 |
| NestJS | localhost:3000 |
| PostgreSQL | localhost:5432 |

Instead of exposing these ports directly, Nginx can route requests.

| User Request | Destination |
|---|---|
| `https://myapp.com/` | React frontend |
| `https://myapp.com/api/users` | NestJS backend |
| `https://myapp.com/api/projects` | NestJS backend |

Nginx becomes the entry point to the application.

---

## 3. How Nginx Works

```text
                USER / BROWSER
                      |
                      |
              https://myapp.com
                      |
                      v
                 +---------+
                 |  NGINX  |
                 +---------+
                      |
          +-----------+-----------+
          |                       |
          v                       v
    REACT FRONTEND           NESTJS BACKEND
    Static Files             Port 3000
                                  |
                                  v
                             POSTGRESQL
```

### Request flow

1. The user sends a request.
2. Nginx receives the request.
3. Nginx checks its configuration.
4. Nginx determines where the request should go.
5. Nginx forwards the request or serves the content.
6. The response is returned to the user.

---

## 4. What is a Web Server?

A web server handles requests from clients, such as browsers.

It can serve:

- HTML
- CSS
- JavaScript
- Images
- Static files

For example, when a browser requests:

```text
https://myapp.com
```

Nginx can return the React application's HTML, JavaScript and CSS files.

---

## 5. What is a Reverse Proxy?

A reverse proxy receives requests from clients and forwards those requests to backend servers.

### Example

Your NestJS backend is running:

```text
http://localhost:3000
```

The user accesses:

```text
https://myapp.com/api/users
```

Nginx forwards the request to:

```text
http://localhost:3000/api/users
```

The user does not need to directly access the backend port.

### Reverse Proxy Architecture

```text
Browser
   |
   v
NGINX
   |
   v
NestJS Backend
localhost:3000
```

### Benefits

- Hide backend ports.
- Centralize routing.
- Handle HTTPS.
- Provide a single entry point.
- Help manage application traffic.
- Apply certain security and access controls.

---

## 6. What is Load Balancing?

Load balancing distributes incoming requests across multiple backend servers.

Suppose your application has three backend instances:

```text
NestJS Server 1 --> Port 3000
NestJS Server 2 --> Port 3001
NestJS Server 3 --> Port 3002
```

Instead of sending all requests to one server, Nginx can distribute traffic across them.

### Architecture

```text
                 USER REQUESTS
                       |
                       v
                    NGINX
                       |
          +------------+------------+
          |            |            |
          v            v            v
       SERVER 1      SERVER 2      SERVER 3
       Port 3000     Port 3001     Port 3002
```

### Load balancing configuration

```nginx
upstream backend_servers {
    server 127.0.0.1:3000;
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
}

server {
    listen 80;

    location /api/ {
        proxy_pass http://backend_servers;
    }
}
```

Nginx can distribute requests across the configured servers.

By default, this upstream configuration uses a round-robin approach unless another balancing method is configured.

---

## 7. Install Nginx on Ubuntu

### Step 1: Update the package list

```bash
sudo apt update
```

### Step 2: Install Nginx

```bash
sudo apt install nginx -y
```

### Step 3: Check the status

```bash
sudo systemctl status nginx
```

### Step 4: Start Nginx

```bash
sudo systemctl start nginx
```

### Step 5: Enable Nginx at system startup

```bash
sudo systemctl enable nginx
```

This ensures Nginx starts automatically when the server boots.

---

## 8. Important Nginx Commands

| Command | Purpose |
|---|---|
| `sudo systemctl start nginx` | Start Nginx |
| `sudo systemctl stop nginx` | Stop Nginx |
| `sudo systemctl restart nginx` | Restart Nginx |
| `sudo systemctl reload nginx` | Reload configuration without a full restart |
| `sudo systemctl status nginx` | Check Nginx status |
| `sudo nginx -t` | Validate configuration |
| `nginx -v` | Check Nginx version |
| `nginx -V` | Check build options and version |
| `sudo nginx -s reload` | Reload configuration |
| `sudo nginx -s stop` | Stop Nginx |
| `sudo nginx -s quit` | Gracefully stop Nginx |

---

## 9. Nginx Configuration Structure

In Ubuntu, common Nginx configuration locations are:

```text
/etc/nginx/
```

### Important directories

```text
/etc/nginx/
|
+-- nginx.conf
|
+-- sites-available/
|      |
|      +-- myapp
|
+-- sites-enabled/
       |
       +-- myapp
```

### nginx.conf

The main configuration file.

```text
/etc/nginx/nginx.conf
```

### sites-available

Contains configurations for websites or applications.

### sites-enabled

Contains configurations that Nginx loads, commonly through symbolic links to files in `sites-available`.

---

## 10. Deploy React + NestJS using Nginx

Suppose:

- React build directory: `/var/www/myapp`
- NestJS backend: `localhost:3000`
- Domain: `myapp.com`

### Step 1: Build the React application

```bash
npm run build
```

The build output is commonly generated in:

```text
dist/
```

The exact directory depends on your frontend framework and build configuration.

### Step 2: Copy the frontend build

For example:

```bash
sudo mkdir -p /var/www/myapp
```

Copy your build files into:

```text
/var/www/myapp
```

Ensure Nginx has permission to read the files.

---

## 11. Configure Nginx

Create a configuration file:

```bash
sudo nano /etc/nginx/sites-available/myapp
```

Add the following:

```nginx
server {
    listen 80;
    server_name myapp.com www.myapp.com;

    root /var/www/myapp;
    index index.html;

    # React frontend
    location / {
        try_files $uri $uri/ /index.html;
    }

    # NestJS backend
    location /api/ {
        proxy_pass http://127.0.0.1:3000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Explanation

#### listen

```nginx
listen 80;
```

Nginx listens for HTTP traffic on port 80.

#### server_name

```nginx
server_name myapp.com www.myapp.com;
```

Specifies the hostnames this server block handles.

#### root

```nginx
root /var/www/myapp;
```

Defines the directory containing the frontend files.

#### index

```nginx
index index.html;
```

Defines the default file.

#### try_files

```nginx
try_files $uri $uri/ /index.html;
```

This helps React applications with client-side routing.

If a browser requests:

```text
https://myapp.com/dashboard
```

Nginx can serve the React application's `index.html` instead of returning a 404 for a frontend route that doesn't exist as a physical file.

#### proxy_pass

```nginx
proxy_pass http://127.0.0.1:3000;
```

Forwards matching requests to the backend.

In this example, the `/api/` prefix is preserved.

#### proxy_set_header

These directives pass request information to the backend.

```nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

They help the backend understand the original request host, client IP information and protocol.

---

## 12. Enable the Configuration

Create a symbolic link:

```bash
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
```

If the default site conflicts with your setup, you may disable it:

```bash
sudo rm /etc/nginx/sites-enabled/default
```

---

## 13. Test the Configuration

```bash
sudo nginx -t
```

If the configuration is valid:

```bash
sudo systemctl reload nginx
```

### Why do we test first?

Incorrect Nginx configuration can prevent it from loading successfully.

Always validate before reloading.

---

## 14. How Requests Are Routed

| Request | Destination |
|---|---|
| `http://myapp.com/` | React frontend |
| `http://myapp.com/dashboard` | React frontend |
| `http://myapp.com/api/users` | NestJS backend |
| `http://myapp.com/api/projects` | NestJS backend |

---

## 15. Nginx and HTTPS

HTTP traffic is not encrypted.

HTTPS uses TLS encryption.

Nginx can terminate TLS connections so that users connect securely to Nginx.

### Architecture

```text
Browser
   |
   | HTTPS
   v
NGINX
   |
   | HTTP (internal connection)
   v
NestJS Backend
```

For many deployments, Nginx handles the TLS certificate and encryption on the public connection.

A common tool for obtaining and configuring certificates is Certbot.

### Example commands on Ubuntu

```bash
sudo apt install certbot python3-certbot-nginx -y
```

After your domain DNS and firewall configuration are correct:

```bash
sudo certbot --nginx -d myapp.com -d www.myapp.com
```

Certbot can configure HTTPS and certificate renewal.

---

## 16. Nginx Logs

Logs are important for debugging deployment issues.

### Access log

Records incoming requests.

Common location:

```text
/var/log/nginx/access.log
```

### Error log

Records errors and diagnostic messages.

Common location:

```text
/var/log/nginx/error.log
```

### View access logs

```bash
sudo tail -f /var/log/nginx/access.log
```

### View error logs

```bash
sudo tail -f /var/log/nginx/error.log
```

### View recent logs

```bash
sudo tail -n 100 /var/log/nginx/error.log
```

---

## 17. Common Nginx Errors

### 502 Bad Gateway

Possible reasons:

- Backend is not running.
- Wrong backend port.
- Nginx cannot connect to the backend.
- Backend is listening on a different interface.
- Connection is refused.

Example:

```nginx
proxy_pass http://127.0.0.1:3000;
```

If NestJS isn't running on port 3000, Nginx may return 502.

---

### 403 Forbidden

Possible reasons:

- Incorrect file permissions.
- Nginx cannot read files.
- Directory access is restricted.
- Incorrect configuration.

---

### 404 Not Found

Possible reasons:

- Incorrect root directory.
- File does not exist.
- Incorrect location configuration.
- Frontend routing is not configured correctly.

For React SPA routing, this is often useful:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

---

### 413 Request Entity Too Large

This can happen when the request body or uploaded file exceeds the configured limit.

Example:

```nginx
client_max_body_size 20M;
```

This can be configured in the appropriate Nginx context.

---

## 18. Nginx vs Apache

| Feature | Nginx | Apache |
|---|---|---|
| Architecture | Event-driven | Process/thread-based approaches, depending on MPM |
| Static file serving | Highly efficient | Supports static file serving |
| Reverse proxy | Yes | Yes |
| Load balancing | Yes | Yes |
| Configuration | Centralized configuration | Configuration and modules, including per-directory configuration in some setups |
| Use cases | Reverse proxy, static serving, load balancing | Web serving, dynamic integrations, legacy and diverse setups |

Both are powerful web servers. Nginx is widely used as a reverse proxy and traffic-management layer.

---

## 19. Nginx vs Docker

Docker packages applications into containers.

Nginx can run:

- Directly on a Linux VM.
- Inside a Docker container.
- In a Kubernetes environment.
- As an ingress or proxy layer, depending on the architecture.

### Docker architecture example

```text
                 USER
                  |
                  v
              NGINX CONTAINER
                  |
         +--------+--------+
         |                 |
         v                 v
   FRONTEND CONTAINER   BACKEND CONTAINER
                           |
                           v
                     DATABASE CONTAINER
```

Nginx can route traffic to other containers using their network names when configured within the appropriate Docker network.

---

## 20. Nginx vs API Gateway

| Feature | Nginx | API Gateway |
|---|---|---|
| Reverse proxy | Yes | Yes |
| Routing | Yes | Yes |
| Load balancing | Yes, in applicable configurations | Often |
| Authentication features | Possible, depending on configuration/modules | Often integrated |
| Rate limiting | Yes | Often |
| API management | Can be configured | Often a primary purpose |
| Analytics and policies | Depends on implementation | Often richer |

Nginx can perform many API gateway-like functions, but a dedicated API Gateway may provide additional API-management capabilities.

---

## 21. Interview Questions

### Q1. What is Nginx?

Nginx is a web server that can also act as a reverse proxy, load balancer, static file server and content cache.

### Q2. What is a reverse proxy?

A reverse proxy receives requests from clients and forwards them to backend servers.

### Q3. What is a load balancer?

A load balancer distributes incoming requests across multiple backend servers.

### Q4. Why do we use Nginx in production?

We use Nginx for:

- Reverse proxying.
- Serving static files.
- Routing requests.
- Load balancing.
- TLS termination.
- Caching.
- Traffic management.

### Q5. What is the difference between a forward proxy and a reverse proxy?

A forward proxy generally acts on behalf of clients accessing external resources.

A reverse proxy acts on behalf of servers and receives requests from clients before forwarding them to backend services.

### Q6. What is `proxy_pass`?

`proxy_pass` is an Nginx directive that forwards requests to another server or upstream.

### Q7. What is `try_files`?

`try_files` checks for specified files or paths and can fall back to another URI. It is commonly used to support SPA frontend routing.

### Q8. What is the difference between `restart` and `reload`?

Restart stops and starts the service.

Reload instructs Nginx to reload its configuration while generally allowing existing connections to continue.

### Q9. What is an upstream in Nginx?

An upstream defines a group of backend servers that can be used by proxying or load-balancing configurations.

### Q10. What is TLS termination?

TLS termination is where encrypted HTTPS connections are decrypted, commonly at the proxy, before traffic is forwarded to backend services.

### Q11. What is a 502 Bad Gateway?

A 502 Bad Gateway generally means the proxy was unable to get a valid response from its upstream server.

### Q12. How do you debug Nginx?

- Check `nginx -t`.
- Check `systemctl status nginx`.
- Check access logs.
- Check error logs.
- Check backend health.
- Verify ports and firewall.
- Verify proxy configuration.

---

## 22. Important Commands to Remember

```bash
sudo apt update
sudo apt install nginx -y

sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl enable nginx

sudo nginx -t

sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

---

## 23. Interview Summary

Nginx is a web server and reverse proxy that can be used to serve static files, route requests to backend applications, load balance traffic across multiple servers, terminate TLS connections and cache content.

In a typical Full Stack deployment, Nginx can serve a React frontend and forward API requests to a NestJS backend. It provides a centralized entry point for the application and helps manage incoming traffic.

**Remember:**

Nginx receives the request, checks the configuration, and either serves the requested content or forwards the request to the appropriate backend.



# System Design Fundamentals: CDN, Load Balancer, Caching & Consistent Hashing

## 1. Introduction

When an application starts receiving thousands or millions of requests, a single server may not be able to handle all the traffic efficiently.

To make applications scalable, fast and reliable, we use concepts such as:

- CDN (Content Delivery Network)
- Load Balancer
- Caching
- Redis
- Consistent Hashing
- Health Checks
- Sticky Sessions
- Horizontal Scaling
- Vertical Scaling

---

# 2. CDN (Content Delivery Network)

## What is a CDN?

A CDN (Content Delivery Network) is a network of geographically distributed servers that stores and delivers copies of content closer to users.

Instead of every user fetching content from the original server, the CDN serves content from a nearby edge server when available.

## Problem Without CDN

Suppose our application server is located in India.

A user from the USA requests an image.

Without a CDN:

User → Application Server in India → User

The request travels a long distance, increasing latency.

## With CDN

User → Nearby CDN Edge Server → User

The CDN can serve cached content from an edge server closer to the user.

## CDN Architecture

```text
                 User
                   |
                   v
                  CDN
                   |
          +--------+--------+
          |                 |
     Cache Hit          Cache Miss
          |                 |
          v                 v
      Return Data      Origin Server
                            |
                            v
                      Store in CDN
                            |
                            v
                       Return Data
```

## How CDN Works

1. A user requests an image, video, CSS file or JavaScript file.
2. The request reaches a CDN edge server.
3. The CDN checks whether the content is cached.
4. If the content exists, it returns the content directly.
5. If the content doesn't exist, the CDN fetches it from the origin.
6. The CDN may cache the content for future requests according to its configuration.

## Cache Hit

The requested content is already available in the CDN cache.

```text
User → CDN → Cached Content → User
```

## Cache Miss

The requested content is not available in the CDN cache.

```text
User → CDN → Origin Server → CDN → User
```

The CDN may store the retrieved content so future requests can be served from the edge.

## What can be stored in a CDN?

- Images
- Videos
- CSS files
- JavaScript files
- Fonts
- PDFs
- Static HTML
- Cacheable API responses

API responses require appropriate caching configuration, especially when data is personalized or sensitive.

## Example: AWS CloudFront

AWS CloudFront is a CDN.

For example, we can store images in Amazon S3 and use CloudFront to distribute those images.

```text
User
  |
  v
CloudFront CDN
  |
  v
Amazon S3
  |
  v
Images
```

## Benefits of CDN

- Reduces latency
- Reduces traffic to origin servers
- Improves performance
- Reduces bandwidth consumption at the origin
- Improves content availability in many scenarios
- Helps handle large amounts of content traffic

## Interview Answer

A CDN is a geographically distributed network of edge servers that caches content closer to users. It reduces latency, reduces traffic to origin servers and improves content delivery performance.

---

# 3. Caching

## What is caching?

Caching is the process of temporarily storing frequently accessed data so that it can be retrieved faster without repeatedly performing the original expensive operation.

For example, instead of querying the database every time a user requests products, we can store the product response in Redis.

## Without Caching

```text
User
 |
 v
Backend API
 |
 v
Database
 |
 v
Backend API
 |
 v
User
```

Every request queries the database.

## With Caching

```text
User
 |
 v
Backend API
 |
 v
Cache
 |
 +---- Cache Hit ----> Return Data
 |
 +---- Cache Miss ---> Database
                         |
                         v
                    Update Cache
                         |
                         v
                    Return Data
```

## How Caching Works

### First Request

1. User requests product data.
2. Backend checks the cache.
3. The data is not available.
4. Backend fetches data from the database.
5. Backend stores the data in the cache.
6. Backend returns the data.

### Second Request

1. User requests product data.
2. Backend checks the cache.
3. Data is available.
4. Backend returns the cached data.
5. Database is not queried for that request.

## Cache Hit

A cache hit occurs when the requested data is available in the cache.

```text
Backend → Cache → Data Available → Return
```

## Cache Miss

A cache miss occurs when the requested data is not available in the cache.

```text
Backend → Cache → Data Missing → Database → Cache → Return
```

---

# 4. Redis

## What is Redis?

Redis is an in-memory data store commonly used for caching, session management, rate limiting, queues and other use cases.

It stores data in memory, making many operations very fast.

## Redis vs PostgreSQL

| Redis | PostgreSQL |
|---|---|
| In-memory data store | Relational database |
| Frequently used for caching | Used for persistent application data |
| Fast memory-based access | Database access involves its storage and query engine |
| Key-value and data structures | Relational tables |
| Often used to reduce DB load | Often used as the primary data store |

## Example

Suppose our database contains:

```text
Product ID: 101
Product Name: Laptop
Price: 75000
```

We can store the data in Redis.

```text
Key: product:101

Value:
{
  "id": 101,
  "name": "Laptop",
  "price": 75000
}
```

The backend can retrieve the cached value using the key.

## Common Redis Use Cases

- Caching
- Session management
- Rate limiting
- Distributed locks
- Pub/Sub
- Temporary data storage
- Queue-related workloads
- Frequently accessed data

---

# 5. Cache-Aside Pattern

Cache-aside is one of the most commonly used caching patterns.

The application manages the cache.

## Architecture

```text
Application
    |
    v
Check Cache
    |
    +---- Data Exists ----> Return Data
    |
    +---- Data Missing
              |
              v
           Database
              |
              v
         Update Cache
              |
              v
          Return Data
```

## Steps

1. Application receives a request.
2. Application checks Redis.
3. If data exists, return it.
4. If data doesn't exist, query the database.
5. Store the result in Redis.
6. Return the result.

## Example in NestJS

```typescript
async getProducts() {
  const cachedData = await this.redis.get('products');

  if (cachedData) {
    return JSON.parse(cachedData);
  }

  const products = await this.productRepository.find();

  await this.redis.set(
    'products',
    JSON.stringify(products),
    'EX',
    300
  );

  return products;
}
```

The example illustrates the cache-aside flow. The exact Redis API syntax depends on the client library.

## Cache-Aside Advantages

- Easy to implement
- Reduces database queries
- Improves response time
- Application controls what gets cached

## Cache-Aside Disadvantages

- Cache and database can become inconsistent.
- Cache misses can increase database load.
- Cache expiration and invalidation require careful handling.

---

# 6. TTL (Time To Live)

## What is TTL?

TTL stands for Time To Live.

It defines how long a cached item remains available before it expires.

Example:

```text
Key: products:all
TTL: 300 seconds
```

The data expires after 5 minutes.

## Why use TTL?

- Prevents cache entries from staying forever.
- Helps limit stale data.
- Automatically removes expired entries.
- Reduces the need for manually deleting every cache entry.

## Example

```text
Cache Entry Created
       |
       v
   5 Minutes
       |
       v
   Cache Expires
       |
       v
Next Request → Database
```

---

# 7. Cache Invalidation

## What is Cache Invalidation?

Cache invalidation means removing or updating cached data when the original data changes.

## Problem

Suppose Redis contains:

```text
Product Price = 500
```

But the database is updated:

```text
Product Price = 700
```

Redis still contains 500.

The cached value is now stale.

## Solution 1: TTL

Allow the cached data to expire after a specified duration.

## Solution 2: Delete Cache After Update

After updating the database, delete the corresponding cache key.

```text
Update Database
      |
      v
Delete Cache Key
      |
      v
Next Request
      |
      v
Fetch Fresh Data
      |
      v
Update Cache
```

## Solution 3: Update Cache

After the database update, update the cache with the new value.

This requires handling failures carefully.

## Solution 4: Event-Based Invalidation

When data changes, publish an event.

```text
Product Updated
      |
      v
Publish Event
      |
      v
Cache Consumer
      |
      v
Invalidate Cache
```

## Interview Question

Why is cache invalidation difficult?

Because the application must ensure that cached data doesn't become outdated while also maintaining performance and avoiding excessive database requests.

---

# 8. Load Balancer

## What is a Load Balancer?

A load balancer distributes incoming requests across multiple backend servers.

It helps improve:

- Scalability
- Availability
- Performance
- Reliability

## Problem Without Load Balancer

Suppose we have only one backend server.

```text
100,000 Users
      |
      v
   Server 1
```

The server may become overloaded.

## With Load Balancer

```text
              Users
                |
                v
          Load Balancer
                |
       +--------+--------+
       |        |        |
       v        v        v
   Server 1  Server 2  Server 3
```

Requests are distributed across the backend servers.

## How Load Balancer Works

1. Users send requests.
2. Requests reach the load balancer.
3. The load balancer selects a backend server.
4. The request is forwarded to the selected server.
5. The server processes the request.
6. The response is returned to the user through the routing path.

## Benefits

- Distributes traffic
- Prevents individual servers from becoming overloaded
- Improves availability
- Supports horizontal scaling
- Allows unhealthy servers to be excluded from routing

---

# 9. Load Balancing Algorithms

## 9.1 Round Robin

Round Robin distributes requests sequentially across servers.

Servers:

```text
Server 1
Server 2
Server 3
```

Requests:

```text
Request 1 → Server 1
Request 2 → Server 2
Request 3 → Server 3
Request 4 → Server 1
Request 5 → Server 2
Request 6 → Server 3
```

### Advantages

- Simple
- Easy to implement
- Suitable when servers have similar capacity and request costs

### Disadvantages

- Doesn't consider current server load.
- Doesn't consider request processing duration.
- May distribute work unevenly when requests have different costs.

---

## 9.2 Weighted Round Robin

Different servers may have different capacities.

```text
Server 1 = High Capacity
Server 2 = Medium Capacity
Server 3 = Low Capacity
```

Weights:

```text
Server 1 = 3
Server 2 = 2
Server 3 = 1
```

Distribution over six requests:

```text
Server 1 → 3 Requests
Server 2 → 2 Requests
Server 3 → 1 Request
```

### Advantages

- Considers server capacity through configured weights.
- More traffic can be assigned to stronger servers.

---

## 9.3 Least Connections

The load balancer sends a request to the server with the fewest active connections.

Example:

| Server | Active Connections |
|---|---:|
| Server 1 | 50 |
| Server 2 | 20 |
| Server 3 | 10 |

The next request may be sent to Server 3.

### Advantages

- Considers active connection count.
- Can help when requests have different durations.

---

## 9.4 Least Response Time

The load balancer chooses a server based on its response time and potentially active connections.

Example:

| Server | Average Response Time |
|---|---:|
| Server 1 | 200 ms |
| Server 2 | 80 ms |
| Server 3 | 350 ms |

Server 2 may be preferred.

The exact algorithm depends on the load balancer implementation.

---

## 9.5 IP Hash

The load balancer uses the client's IP address as input to a hash function.

```text
Client IP
    |
    v
Hash Function
    |
    v
Selected Server
```

If the client IP and server pool remain unchanged, the client may repeatedly be routed to the same server.

### Advantages

- Deterministic routing.
- Can provide a form of session affinity.

### Disadvantages

- Traffic may be uneven.
- Clients behind shared NATs can create uneven distribution.
- Server pool changes can alter assignments.

---

# 10. Health Checks

## What is a Health Check?

A health check is a mechanism that checks whether a backend server is healthy and able to serve requests.

Example:

```http
GET /health
```

Response:

```json
{
  "status": "ok"
}
```

## Architecture

```text
              Load Balancer
                    |
       +------------+------------+
       |            |            |
       v            v            v
    Server 1      Server 2      Server 3
    Healthy       Unhealthy      Healthy
       |            |            |
       v            x            v
   Receive       Excluded      Receive
   Requests      from Pool     Requests
```

The load balancer may stop routing new requests to an unhealthy server until it becomes healthy again.

## Why Health Checks?

- Detect failures.
- Avoid routing traffic to unavailable servers.
- Improve application availability.
- Help recover from temporary failures.

---

# 11. Sticky Sessions (Session Affinity)

## What are Sticky Sessions?

Sticky sessions attempt to route requests from the same client to the same backend server.

## Problem

Suppose Server 1 stores session information in its local memory.

```text
User → Server 1 → Session Stored
```

On the next request:

```text
User → Server 2
```

Server 2 may not have that session information.

The user may appear logged out.

## With Sticky Sessions

```text
User 1 → Server 1
User 1 → Server 1
User 1 → Server 1

User 2 → Server 2
User 2 → Server 2
```

The load balancer tries to maintain the same routing destination for a client.

## Better Scalable Approach

Instead of storing sessions in server memory, use a shared session store such as Redis.

```text
                 Load Balancer
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Server 1    Server 2    Server 3
          |           |           |
          +-----------+-----------+
                      |
                      v
                  Shared Redis
```

Now every backend can access the shared session data.

### Advantages of Shared Session Storage

- Backend servers can be stateless.
- Easier horizontal scaling.
- Server failure doesn't necessarily destroy the session.
- Sticky sessions may no longer be necessary for session data access.

---

# 12. Consistent Hashing

## What is Consistent Hashing?

Consistent hashing is a hashing technique used to distribute keys across multiple servers while minimizing the number of keys that need to move when servers are added or removed.

It is useful in distributed systems, particularly distributed caches and storage systems.

---

## Problem with Normal Hashing

Suppose we have three servers:

```text
Server A
Server B
Server C
```

We use:

```text
hash(key) % 3
```

Now we add Server D.

```text
Server A
Server B
Server C
Server D
```

We now use:

```text
hash(key) % 4
```

Many keys may map to different servers.

This may result in a large amount of data movement or cache misses.

---

## How Consistent Hashing Works

Consistent hashing places servers and keys on a logical circular hash space called a hash ring.

```text
               HASH RING

                  0
             .---------.
          .               .
        .                   .
       |                     |
       |                     |
        .                   .
          .               .
             '---------'
                 100
```

Each server gets a position on the ring based on its hash.

Each key also gets a position.

The key is assigned to the first server encountered moving clockwise.

---

## Example

Suppose the ring positions are:

```text
Server A = 20
Server B = 50
Server C = 80
```

Keys:

```text
User 1 = 25
User 2 = 55
User 3 = 85
```

Assignments:

| Key Position | Assigned Server |
|---|---|
| 25 | Server B |
| 55 | Server C |
| 85 | Server A |

The ring wraps around from the end back to the beginning.

---

## Adding a Server

Suppose we add:

```text
Server D = 60
```

Only keys in the affected portion of the ring generally need to move to Server D.

The other keys generally remain mapped to their previous servers.

## Benefits

- Minimizes key remapping.
- Easier to add servers.
- Easier to remove servers.
- Useful for distributed caching.
- Useful for distributed storage and data placement.

---

# 13. Virtual Nodes (VNodes)

## What are Virtual Nodes?

Virtual nodes are multiple logical positions assigned to a single physical server on a consistent hash ring.

Instead of:

```text
Server A → 1 position
Server B → 1 position
Server C → 1 position
```

We can create:

```text
Server A → A1, A2, A3, A4
Server B → B1, B2, B3, B4
Server C → C1, C2, C3, C4
```

Each virtual node is a logical representation of the same physical server.

## Why use Virtual Nodes?

- Improve key distribution.
- Reduce uneven distribution.
- Improve balancing.
- Allow a server's capacity to be represented by more virtual nodes.
- Reduce the impact of adding or removing a physical server.

---

# 14. Load Balancer vs Consistent Hashing

| Load Balancer | Consistent Hashing |
|---|---|
| Distributes requests across servers | Maps keys to nodes |
| Focuses on routing and traffic distribution | Focuses on key placement and minimizing remapping |
| Uses Round Robin, Least Connections, etc. | Uses a hash ring |
| Commonly used for HTTP/TCP routing | Commonly used in distributed data systems |
| Can route requests to different servers | Often maps a key consistently to a node while the ring is stable |

A load balancer may use hash-based routing or consistent hashing as part of a routing strategy, but consistent hashing is not a replacement for all load-balancing algorithms.

---

# 15. Horizontal Scaling vs Vertical Scaling

## Vertical Scaling

Increase the resources of an existing server.

```text
Before:

2 CPU
4 GB RAM

After:

8 CPU
32 GB RAM
```

### Advantages

- Simple to understand.
- Can be easy to implement initially.
- Doesn't necessarily require application architecture changes.

### Disadvantages

- Hardware limits exist.
- Can become expensive.
- May require downtime depending on the environment.
- Doesn't provide the same redundancy as multiple independent instances.

---

## Horizontal Scaling

Add more servers.

```text
Before:

Server 1

After:

Server 1
Server 2
Server 3
Server 4
```

A load balancer distributes requests across the instances.

### Advantages

- Can handle more traffic.
- Improves availability when designed appropriately.
- Allows capacity to grow incrementally.

### Disadvantages

- More infrastructure complexity.
- Requires coordination between servers.
- Shared state needs to be handled.
- Monitoring and deployment become more complex.

---

# 16. Complete Application Architecture

Suppose we are designing an e-commerce application.

```text
                       USERS
                         |
                         v
                        CDN
                         |
                         v
                  LOAD BALANCER
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      Backend 1       Backend 2       Backend 3
          |              |              |
          +--------------+--------------+
                         |
                         v
                       REDIS
                         |
                    Cache Miss
                         |
                         v
                    PostgreSQL
```

## Request Flow

### Step 1

User opens the website.

The CDN may serve cached images, CSS and JavaScript files.

### Step 2

User requests product information.

```http
GET /api/products
```

### Step 3

The request reaches the load balancer.

### Step 4

The load balancer selects a healthy backend instance.

### Step 5

The backend checks Redis.

### Step 6: Cache Hit

Redis returns the data.

The backend returns the response without querying PostgreSQL.

### Step 7: Cache Miss

The backend queries PostgreSQL.

It stores the result in Redis according to the caching strategy and returns the data.

### Step 8

When traffic increases, we add more backend instances.

The load balancer distributes incoming requests across the available instances.

---

# 17. Scenario-Based Interview Questions

## Q1. Your application is receiving 100,000 requests per second. What would you do?

Possible approach:

1. Use horizontal scaling.
2. Add multiple backend instances.
3. Use a load balancer.
4. Cache frequently accessed data.
5. Use a CDN for static content.
6. Optimize database queries.
7. Use monitoring to identify bottlenecks.
8. Scale database resources or architecture if the database becomes the bottleneck.

---

## Q2. Your database is receiving too many identical queries. What would you do?

Use caching.

1. Identify frequently accessed data.
2. Add Redis.
3. Implement cache-aside.
4. Set appropriate TTL.
5. Implement cache invalidation.
6. Monitor cache hit ratio.

---

## Q3. Your image delivery is slow for users in different countries. What would you do?

Use a CDN.

1. Store original images in an object store such as S3.
2. Configure a CDN such as CloudFront.
3. Configure the object store as the CDN origin.
4. Cache images at edge locations.
5. Use cache policies and versioned asset names where appropriate.

---

## Q4. One backend server has failed. What happens?

If a load balancer has health checks configured:

1. The load balancer detects the unhealthy server.
2. It stops routing new requests to that server while it is marked unhealthy.
3. Healthy servers continue handling requests.
4. The failed server can be restored and returned to the pool when healthy.

---

## Q5. What happens when you add a new server to a distributed cache?

With ordinary modulo hashing, many keys may be reassigned.

With consistent hashing, only a relatively small portion of keys typically needs to be remapped.

---

## Q6. Why should backend servers be stateless?

Stateless backend instances don't depend on their local memory for shared user session state.

This allows:

- Easier horizontal scaling.
- Easier load balancing.
- Easier replacement of failed instances.
- Easier deployment of additional instances.

Shared state can be stored in Redis, databases or other shared systems.

---

## Q7. What happens if Redis fails?

The application needs a fallback strategy.

For example:

1. Detect cache errors.
2. Continue querying the database where appropriate.
3. Avoid overwhelming the database during a cache outage.
4. Recover Redis.
5. Repopulate the cache.

A cache outage can cause a sudden increase in database traffic, sometimes called a cache stampede or cache avalanche, depending on the situation.

---

## Q8. What is a cache stampede?

A cache stampede occurs when a popular cached entry expires and many requests simultaneously try to fetch the same data from the database.

```text
Cache Expired
     |
     v
1000 Requests
     |
     v
1000 Database Queries
```

Possible solutions:

- Request coalescing or single-flight.
- Locking for cache population.
- TTL jitter.
- Prewarming caches.
- Stale-while-revalidate approaches.

---

## Q9. How would you prevent stale data in Redis?

Possible approaches:

- TTL.
- Cache invalidation after updates.
- Updating cache after writes.
- Event-based invalidation.
- Versioned cache keys.

The correct approach depends on how fresh the data needs to be.

---

## Q10. Why is Round Robin not always the best load balancing algorithm?

Round Robin doesn't consider:

- Current CPU utilization.
- Active connections.
- Request duration.
- Server capacity.

If requests have significantly different processing times, Least Connections or other load-aware approaches may perform better.

---

# 18. Quick Revision

| Concept | Meaning |
|---|---|
| CDN | Delivers cached content from edge servers closer to users |
| Cache | Stores frequently accessed data for faster retrieval |
| Redis | In-memory data store frequently used for caching |
| Cache Hit | Data is available in the cache |
| Cache Miss | Data is not available in the cache |
| TTL | Time before a cached entry expires |
| Cache Invalidation | Updating or removing stale cached data |
| Cache-Aside | Application checks cache and populates it on a miss |
| Load Balancer | Distributes incoming traffic across servers |
| Round Robin | Rotates requests across servers |
| Weighted Round Robin | Distributes requests based on configured weights |
| Least Connections | Selects server with fewer active connections |
| IP Hash | Routes based on a hash of the client's IP |
| Health Check | Checks server health |
| Sticky Session | Attempts to keep a client routed to the same server |
| Consistent Hashing | Minimizes key remapping when nodes change |
| Virtual Nodes | Multiple logical positions representing a physical server |
| Horizontal Scaling | Adding more servers |
| Vertical Scaling | Increasing resources of an existing server |
| Cache Stampede | Many requests simultaneously repopulate expired cache data |

---

# 19. Interview One-Liners

- **CDN:** A CDN delivers cached content from edge servers closer to users to reduce latency.
- **Caching:** Caching stores frequently accessed data to reduce repeated expensive operations.
- **Redis:** Redis is an in-memory data store frequently used for caching and other fast data operations.
- **Load Balancer:** A load balancer distributes incoming traffic across backend servers.
- **Round Robin:** Round Robin distributes requests sequentially across servers.
- **Least Connections:** Least Connections routes requests to the server with fewer active connections.
- **Consistent Hashing:** Consistent hashing minimizes key reassignment when servers are added or removed.
- **Virtual Nodes:** Virtual nodes improve the distribution of keys on a consistent hash ring.
- **TTL:** TTL defines how long cached data remains available.
- **Cache Invalidation:** Cache invalidation removes or updates cached data when the original data changes.
- **Health Check:** A health check determines whether a backend server is functioning.
- **Horizontal Scaling:** Horizontal scaling increases capacity by adding more servers.
- **Vertical Scaling:** Vertical scaling increases the resources of an existing server.
- **Sticky Session:** Sticky sessions attempt to route a client to the same backend server.
- **Cache Stampede:** A cache stampede occurs when many requests simultaneously attempt to regenerate expired cached data.

---

# 20. What to Study Next

1. API Gateway
2. Rate Limiting
3. Database Replication
4. Database Sharding
5. Partitioning
6. Message Queues
7. Kafka
8. RabbitMQ
9. Microservices Architecture
10. Distributed Systems
11. CAP Theorem
12. Eventual Consistency
13. System Design: URL Shortener
14. System Design: Chat Application
15. System Design: Notification System
16. System Design: E-commerce Application

