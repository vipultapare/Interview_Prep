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
