
# Angular vs React.js

## 1. Introduction

Angular and React are popular technologies used for building frontend web applications.

However, they are not both programming languages:

- **React.js** is a JavaScript library for building user interfaces.
- **Angular** is a TypeScript-based frontend framework.

Both can be used to develop dashboards, admin panels, enterprise applications, e-commerce websites, SaaS products, and single-page applications (SPAs).

---

## 2. What is React.js?

React.js is a JavaScript library developed for building reusable and interactive user interfaces.

It allows developers to divide an application into smaller reusable components.

### Example

```jsx
function Welcome() {
  return <h1>Hello, World!</h1>;
}

export default Welcome;
```

React uses JSX, which allows developers to write HTML-like syntax inside JavaScript.

### React Features

- Component-based architecture
- JSX
- Virtual DOM
- Hooks
- Props
- State management
- One-way data flow
- Reusable components

### React Ecosystem

React itself does not provide every feature required for a complete application. Developers commonly use additional libraries.

| Requirement | Common Solution |
|---|---|
| Routing | React Router |
| HTTP Requests | Axios or Fetch |
| State Management | Redux, Zustand, Context |
| Form Handling | React Hook Form |
| UI | Material UI, Ant Design |

---

## 3. What is Angular?

Angular is a complete frontend framework primarily based on TypeScript.

It provides a structured approach to building frontend applications and includes many features out of the box.

### Example

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-welcome',
  template: `<h1>Hello, World!</h1>`,
})
export class WelcomeComponent {}
```

### Angular Features

- Component-based architecture
- TypeScript
- Dependency Injection
- Angular Router
- HttpClient
- Reactive Forms
- Template-driven Forms
- Directives
- Pipes
- Services
- Signals
- RxJS integration

### Angular Built-in Features

| Requirement | Angular Solution |
|---|---|
| Routing | Angular Router |
| HTTP Requests | HttpClient |
| State and reactivity | Signals, RxJS, Services |
| Form Handling | Reactive Forms, Template-driven Forms |
| Dependency Management | Dependency Injection |

---

## 4. Angular vs React

| Feature | React.js | Angular |
|---|---|---|
| Type | Library | Framework |
| Language | JavaScript / TypeScript | TypeScript |
| UI Syntax | JSX | HTML Templates |
| Architecture | Flexible | Structured |
| Routing | External library commonly used | Built-in Router |
| HTTP | Fetch / Axios commonly used | HttpClient |
| Dependency Injection | Not a standard built-in framework feature | Built-in |
| Forms | Libraries / Custom solutions | Reactive and Template-driven |
| State Management | Hooks, Context, Redux, Zustand | Signals, Services, RxJS |
| Learning Curve | Easier initially | Generally steeper |
| Flexibility | High | More opinionated |
| Best Use | Flexible UI applications | Structured enterprise applications |

---

## 5. Component-Based Architecture

Both Angular and React use component-based architecture.

A component represents a reusable part of the user interface.

### Example Application

An Employee Management System could contain:

- Navbar
- Sidebar
- Dashboard
- Employee List
- Employee Form
- Reports

### React Structure

```text
src/
├── components/
├── pages/
├── hooks/
├── services/
├── context/
├── routes/
└── App.jsx
```

### Angular Structure

```text
src/
└── app/
    ├── components/
    ├── services/
    ├── models/
    ├── guards/
    ├── interceptors/
    ├── app.routes.ts
    └── app.config.ts
```

---

## 6. How React Communicates with Backend APIs

React commonly uses Fetch or Axios to communicate with backend APIs.

### Example Using Axios

```jsx
import axios from 'axios';
import { useEffect, useState } from 'react';

function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    axios.get('http://localhost:3000/users')
      .then(response => setUsers(response.data));
  }, []);

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

### Explanation

- `useState()` stores the users.
- `useEffect()` runs the API call when the component mounts.
- Axios sends the HTTP request.
- `setUsers()` updates state.
- React updates the UI.

---

## 7. How Angular Communicates with Backend APIs

Angular uses its built-in HttpClient to communicate with backend APIs.

Angular commonly separates API logic into Services.

### users.service.ts

```ts
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Injectable({
  providedIn: 'root'
})
export class UsersService {

  constructor(private http: HttpClient) {}

  getUsers() {
    return this.http.get('http://localhost:3000/users');
  }
}
```

### Explanation

- `@Injectable()` makes the service available through Angular's dependency injection system.
- `HttpClient` handles HTTP requests.
- The service separates API logic from UI components.
- The component subscribes to the Observable returned by the HTTP request.

---

## 8. When to Use React?

React is a good choice when:

- You want flexibility in application architecture.
- You are building an MVP or startup product.
- You want a highly customized user interface.
- You want to select your own libraries.
- You are building a modern SaaS application.
- You want to use Next.js.
- Your team prefers JavaScript or TypeScript with a flexible ecosystem.

### Common Use Cases

- SaaS Applications
- E-commerce Websites
- Dashboards
- Social Media Applications
- Interactive Web Applications
- Startup Products

---

## 9. When to Use Angular?

Angular is a good choice when:

- You are building a large enterprise application.
- Multiple developers work on the same project.
- You need a standardized architecture.
- Your application contains complex forms.
- You want built-in routing and HTTP functionality.
- You want Dependency Injection.
- Your organization prefers standardized development patterns.

### Common Use Cases

- ERP Systems
- CRM Applications
- Banking Applications
- Enterprise Dashboards
- Internal Management Systems
- Large Administrative Portals

---

## 10. Performance

Neither Angular nor React is universally faster.

Application performance depends on:

- Application architecture
- Rendering strategy
- API response times
- Bundle size
- State management
- Caching
- Database performance
- Optimization techniques

Both frameworks can build high-performance applications.

---

## 11. Interview Answer

### What is the difference between Angular and React?

React is a JavaScript library used to build user interfaces, whereas Angular is a complete TypeScript-based frontend framework.

React provides flexibility and allows developers to select additional libraries for routing, state management, forms, and other functionalities.

Angular provides many built-in features, including routing, dependency injection, HTTP client, and form handling.

I would choose React when flexibility and customization are important. I would choose Angular when developing large enterprise applications where a standardized structure and built-in functionalities help maintain consistency across a development team.

---

## 12. Interview Topics to Prepare

- React Components vs Angular Components
- React Hooks vs Angular Lifecycle Hooks
- React useState vs Angular Signals
- React Context vs Angular Services
- React Router vs Angular Router
- Axios vs Angular HttpClient
- React Rendering vs Angular Change Detection
- React Forms vs Angular Reactive Forms
- Dependency Injection in Angular
- State Management in React
- RxJS in Angular
- Component Communication
- Application Architecture

---

## 13. Conclusion

React is a flexible UI library that allows developers to choose their application's architecture and additional tools.

Angular is a structured frontend framework that provides many application development features out of the box.

Both are capable of building scalable, maintainable, and high-performance applications.

The choice depends on project requirements, team experience, application complexity, and architectural preferences.



# Internet of Things (IoT)

## 1. What is IoT?

IoT stands for **Internet of Things**.

It refers to physical devices connected to the internet or a network that can collect data, exchange information, and sometimes perform actions automatically.

These devices can include:

- Sensors
- Smart meters
- Industrial machines
- Smart home devices
- Vehicles
- Wearable devices
- Manufacturing equipment

IoT allows physical devices to communicate with software applications and systems without requiring constant manual interaction.

### Real-world examples

- Smart AC controlling temperature automatically.
- Industrial sensors monitoring machine vibration.
- Smart meters monitoring electricity consumption.
- GPS devices tracking vehicles.
- Sensors monitoring water levels.
- Smart agriculture systems monitoring soil moisture.

---

## 2. IoT Architecture

A typical IoT architecture consists of several layers.

```text
┌─────────────────────────────┐
│       IoT Devices           │
│   Sensors / Controllers    │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│ Connectivity / Gateway       │
│ WiFi / MQTT / Cellular       │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│ Cloud / Backend              │
│ APIs / Broker / Processing   │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│ Database / Data Storage      │
│ Time-Series / SQL / Storage  │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│ Application / Dashboard      │
│ React / Angular / Mobile     │
└─────────────────────────────┘
```

### Layer 1: Devices and Sensors

Physical devices collect information from the environment.

Examples:

- Temperature sensor
- Humidity sensor
- Pressure sensor
- Vibration sensor
- GPS sensor
- Motion sensor

These sensors generate data.

Example:

```json
{
  "sensorId": "SENSOR-101",
  "temperature": 32.5,
  "timestamp": "2026-11-30T10:00:00Z"
}
```

### Layer 2: Connectivity

Devices need to transmit data to other systems.

Common connectivity technologies include:

- Wi-Fi
- Bluetooth
- Ethernet
- Cellular
- LoRaWAN
- Zigbee

The choice depends on:

- Distance
- Power consumption
- Bandwidth
- Network availability
- Cost

### Layer 3: Gateway

An IoT gateway acts as an intermediary between devices and cloud/backend systems.

It can:

- Collect data from multiple devices.
- Convert protocols.
- Filter data.
- Perform local processing.
- Forward data to the cloud.
- Buffer data when connectivity is unavailable.

Example:

```text
Sensor 1 ──┐
Sensor 2 ──┤
Sensor 3 ──┤
            ▼
       IoT Gateway
            │
            ▼
          Cloud
```

A gateway is not mandatory for every IoT architecture. Some devices connect directly to the cloud.

### Layer 4: Backend / Cloud

The backend receives and processes device data.

Backend responsibilities may include:

- Device authentication
- Data ingestion
- Data validation
- Device management
- Data processing
- Alert generation
- API development
- Data storage

Technologies may include:

- Node.js
- NestJS
- Python
- MQTT brokers
- Kafka
- AWS IoT
- Azure IoT services

### Layer 5: Database / Storage

IoT devices can generate a large amount of data over time.

The data can be stored in:

- PostgreSQL
- TimescaleDB
- MongoDB
- InfluxDB
- Cloud object storage
- Data lakes
- Lakehouse platforms

### Layer 6: Application / Dashboard

The frontend displays collected data.

Examples:

- Sensor dashboards
- Temperature charts
- Device status
- Machine health
- Alerts
- Historical data
- Reports

Technologies:

- React
- Angular
- WebSockets
- REST APIs
- Chart libraries

---

## 3. How Does an IoT System Work?

Consider an industrial temperature monitoring system.

### Step 1: Sensor collects data

The temperature sensor measures:

```json
{
  "sensorId": "TEMP-001",
  "temperature": 45.8
}
```

### Step 2: Device sends the data

The device sends the information through MQTT, HTTP or another supported communication protocol.

### Step 3: Backend receives the data

The backend or IoT platform receives the message.

### Step 4: Data is validated

The system checks:

- Is the device registered?
- Is the device authenticated?
- Is the message valid?
- Is the temperature within expected limits?

### Step 5: Data is stored

The temperature measurement is stored in the database.

### Step 6: Alert logic is evaluated

Suppose the temperature threshold is 50°C.

If the temperature exceeds 50°C, the system generates an alert.

### Step 7: Notification is sent

The system can notify the user through:

- Dashboard notification
- WebSocket
- Email
- SMS
- Mobile push notification

### Complete Flow

```text
Temperature Sensor
        |
        | Temperature = 55°C
        ▼
     MQTT Broker
        |
        ▼
   Backend Service
        |
        ├── Validate Data
        |
        ├── Store in Database
        |
        └── Evaluate Threshold
                 |
                 ▼
          Temperature > 50°C
                 |
                 ▼
            Alert Service
                 |
       ┌─────────┼─────────┐
       ▼         ▼         ▼
    WebSocket   Email     Mobile Push
       |
       ▼
    Dashboard
```

---

## 4. What is MQTT?

MQTT stands for **Message Queuing Telemetry Transport**.

MQTT is a lightweight messaging protocol commonly used in IoT systems.

It is designed for communication between devices where:

- Bandwidth may be limited.
- Devices may have limited resources.
- Connections may be unstable.
- Messages need to be exchanged efficiently.

MQTT follows a Publish/Subscribe communication model.

### MQTT Components

#### Publisher

A publisher sends messages.

Example:

A temperature sensor publishes:

```json
{
  "temperature": 45.8
}
```

#### Subscriber

A subscriber receives messages from topics it subscribes to.

Example:

A backend subscribes to temperature data.

#### Broker

The MQTT broker acts as an intermediary between publishers and subscribers.

It receives messages from publishers and delivers them to matching subscribers.

### MQTT Architecture

```text
Temperature Sensor
      |
      | Publish
      ▼
   MQTT Broker
      |
      | Subscribe / Deliver
      ▼
   Backend Service
      |
      ▼
   Dashboard
```

### MQTT Topics

Topics organize messages.

Example:

```text
factory/machine-101/temperature
factory/machine-101/vibration
factory/machine-102/temperature
```

A device can publish to:

```text
factory/machine-101/temperature
```

A backend can subscribe to:

```text
factory/+/temperature
```

The `+` wildcard matches one topic level.

For example:

```text
factory/machine-101/temperature
factory/machine-102/temperature
```

Both match:

```text
factory/+/temperature
```

The `#` wildcard matches multiple topic levels.

Example:

```text
factory/#
```

This can match all topics below the `factory` hierarchy.

### MQTT QoS

MQTT provides three Quality of Service levels.

| QoS | Meaning |
|---|---|
| QoS 0 | At most once |
| QoS 1 | At least once |
| QoS 2 | Exactly once delivery at the MQTT protocol level |

#### QoS 0

The message is sent without acknowledgement.

It may be lost.

Useful when:

- Data is frequent.
- Occasional loss is acceptable.
- Latest readings matter more than every reading.

#### QoS 1

The message is delivered at least once.

Duplicates can occur.

Useful when:

- Messages should not be lost easily.
- Duplicate processing can be handled.

#### QoS 2

Provides MQTT's highest delivery assurance using a handshake protocol.

It has more overhead.

Useful when the application needs stronger delivery guarantees and the additional protocol cost is justified.

Important: MQTT QoS does not guarantee that a message is processed exactly once by your database or application business logic. Application-level deduplication may still be required.

---

## 5. MQTT vs HTTP

| Feature | MQTT | HTTP |
|---|---|---|
| Communication | Publish/Subscribe | Request/Response |
| Connection | Often persistent | Commonly request-based |
| Overhead | Lightweight | Higher relative overhead |
| IoT suitability | Very suitable | Suitable, depending on use case |
| Message broker | Usually required | Not required |
| Communication model | Publisher/Subscriber | Client/Server |
| Use case | Telemetry and messaging | APIs and web communication |

### HTTP Example

```text
Device
  |
  | HTTP POST
  ▼
Backend API
  |
  ▼
Database
```

### MQTT Example

```text
Device
  |
  | Publish
  ▼
MQTT Broker
  |
  ├── Backend
  ├── Analytics Service
  └── Monitoring Service
```

HTTP is useful for API communication and direct request-response interactions.

MQTT is often useful for frequent telemetry and asynchronous messaging.

---

## 6. MQTT vs WebSocket

| Feature | MQTT | WebSocket |
|---|---|---|
| Purpose | Messaging protocol for pub/sub | Bidirectional communication channel |
| Broker | Commonly used | Not inherently required |
| Communication | Publish/Subscribe through broker | Bidirectional connection |
| IoT suitability | Very common | Useful for web client real-time communication |
| Topic system | Built-in MQTT topics | Not built-in |
| Typical use | Device telemetry | Real-time web applications |

WebSocket allows a client and server to communicate over a persistent, bidirectional connection.

MQTT is a messaging protocol with topic-based publish/subscribe functionality.

They solve related but different problems.

---

## 7. What is an IoT Gateway?

An IoT gateway connects devices or local networks to another system.

Example:

```text
Sensor 1 ──┐
Sensor 2 ──┤
Sensor 3 ──┤
            ▼
       IoT Gateway
            |
            ▼
      Cloud Platform
```

### Gateway responsibilities

- Protocol conversion
- Device aggregation
- Local processing
- Filtering
- Buffering
- Security
- Network connectivity

### Example

Suppose 100 sensors use Zigbee.

The gateway receives their data and sends the aggregated information to a cloud service using MQTT.

```text
100 Zigbee Sensors
        |
        ▼
      Gateway
        |
        | MQTT
        ▼
      Cloud
```

The gateway helps avoid requiring every sensor to connect directly to the internet.

---

## 8. What is Edge Computing?

Edge computing means processing data close to where it is generated rather than sending every piece of data to the cloud.

### Cloud Processing

```text
Sensor
   |
   ▼
Cloud
   |
   ▼
Process Data
```

### Edge Processing

```text
Sensor
   |
   ▼
Edge Device / Gateway
   |
   ├── Process Data Locally
   ├── Detect Anomaly
   └── Send Important Data to Cloud
```

### Example

Suppose a machine generates 10,000 readings per minute.

Instead of sending every reading to the cloud:

- The edge device calculates averages.
- Detects abnormal vibration.
- Sends only important readings or alerts.
- Uploads selected historical data.

### Advantages

- Reduced network bandwidth
- Lower latency
- Faster local decisions
- Reduced dependency on cloud connectivity

---

## 9. IoT Data Types

### Telemetry

Telemetry is data collected and transmitted from a device.

Example:

```json
{
  "deviceId": "MACHINE-101",
  "temperature": 40.2,
  "vibration": 2.1,
  "timestamp": "2026-11-30T10:00:00Z"
}
```

### Device Metadata

Metadata describes the device.

Example:

```json
{
  "deviceId": "MACHINE-101",
  "deviceName": "Motor A",
  "location": "Factory Floor 1",
  "manufacturer": "ABC"
}
```

### Device Status

Example:

```json
{
  "deviceId": "MACHINE-101",
  "status": "ONLINE",
  "lastSeen": "2026-11-30T10:00:00Z"
}
```

### Events

An event represents something that happened.

Example:

```json
{
  "deviceId": "MACHINE-101",
  "eventType": "HIGH_TEMPERATURE",
  "temperature": 80,
  "timestamp": "2026-11-30T10:00:00Z"
}
```

---

## 10. IoT Data Storage

IoT data is often time-series data.

Time-series data contains measurements recorded over time.

### Example

| Sensor ID | Temperature | Timestamp |
|---|---:|---|
| SENSOR-101 | 35.2 | 10:00 |
| SENSOR-101 | 36.1 | 10:01 |
| SENSOR-101 | 36.7 | 10:02 |
| SENSOR-101 | 37.3 | 10:03 |

### Common database options

| Database | Use Case |
|---|---|
| PostgreSQL | Relational data and telemetry |
| TimescaleDB | Time-series workloads on PostgreSQL |
| InfluxDB | Time-series data |
| MongoDB | Flexible document-based data |
| S3 / Object Storage | Long-term storage and data lake |
| Databricks | Large-scale analytics and lakehouse workloads |

### Why time-series databases?

They can be optimized for:

- Timestamp-based queries
- High-volume inserts
- Time-based retention
- Aggregations
- Downsampling
- Historical analysis

---

## 11. IoT Alerts and Notifications

Suppose a temperature sensor reports:

```json
{
  "sensorId": "TEMP-101",
  "temperature": 75
}
```

The configured threshold is:

```text
Maximum Temperature = 60°C
```

The system detects:

```text
75 > 60
```

An alert is generated.

### Alert Architecture

```text
Sensor
  |
  ▼
Data Ingestion
  |
  ▼
Alert Rule Engine
  |
  ▼
Alert Event
  |
  ▼
Notification Service
  |
  ├── WebSocket
  ├── Email
  ├── SMS
  └── Push Notification
```

### WebSocket

WebSocket can be used to send real-time notifications to connected frontend clients.

Example:

```text
Backend
   |
   | WebSocket
   ▼
Connected Dashboard
```

### Firebase Cloud Messaging (FCM)

FCM can be used to send push notifications to supported mobile devices and web clients.

Example:

```text
Backend Notification Service
          |
          ▼
          FCM
          |
          ▼
Mobile / Web Device
          |
          ▼
Push Notification
```

WebSocket and push notifications serve different purposes.

- WebSocket: real-time communication with connected clients.
- Push notification: notification delivery through supported push systems, including when the application is not actively open, subject to platform and permission requirements.

---

## 12. IoT Security

Security is extremely important in IoT systems.

### Device Authentication

Ensure that only authorized devices can connect.

Possible approaches:

- Device certificates
- API keys
- Tokens
- Mutual TLS

### Encryption

Use encrypted communication.

Examples:

- TLS
- MQTT over TLS
- HTTPS

### Authorization

Control what each device can access.

Example:

```text
Device 101

Allowed:
factory/machine-101/temperature

Not Allowed:
factory/machine-102/temperature
```

### Secure Device Management

- Rotate credentials.
- Update firmware.
- Monitor device activity.
- Revoke compromised devices.
- Restrict access to topics and APIs.

---

## 13. IoT System Design Scenario

### Scenario: Industrial Machine Monitoring System

Requirements:

- 10,000 machines
- Each machine sends sensor readings every 5 seconds
- Store historical data
- Show live dashboards
- Generate alerts
- Send notifications

### Architecture

```text
        10,000 Machines
               |
               ▼
        MQTT / IoT Gateway
               |
               ▼
          MQTT Broker
               |
               ▼
       Data Ingestion Service
               |
         ┌─────┴─────────┐
         │               │
         ▼               ▼
   Data Storage      Alert Engine
         │               │
         ▼               ▼
   Historical Data   Notification Service
         │               │
         ▼               ├── WebSocket
      Analytics          ├── FCM
                         └── Email
                              |
                              ▼
                        User Dashboard
```

### Components

#### MQTT Broker

Receives sensor messages.

#### Data Ingestion Service

Validates and processes telemetry.

#### Database

Stores sensor readings.

#### Alert Engine

Evaluates configured rules.

#### Notification Service

Sends alerts through different channels.

#### WebSocket Service

Pushes live updates to connected dashboard clients.

#### Analytics

Processes historical data to generate reports and insights.

---

## 14. Scenario-Based Interview Questions

### Q1. What is IoT?

IoT is a network of physical devices equipped with sensors, software and connectivity that can collect and exchange data.

### Q2. What is MQTT?

MQTT is a lightweight publish/subscribe messaging protocol designed for efficient communication, commonly used in IoT systems.

### Q3. What is an MQTT Broker?

An MQTT broker receives messages from publishers and delivers messages to subscribers based on topic subscriptions.

### Q4. Why is MQTT preferred over HTTP in many IoT use cases?

MQTT is lightweight and provides a publish/subscribe model, which is useful for frequent device telemetry, limited bandwidth and asynchronous communication.

HTTP can also be used in IoT systems, depending on requirements.

### Q5. What is an IoT Gateway?

An IoT gateway acts as an intermediary between devices and cloud systems. It can aggregate data, convert protocols, process information and forward data.

### Q6. What is Edge Computing?

Edge computing processes data close to the source instead of sending everything to the cloud.

### Q7. What is Telemetry?

Telemetry is the automatic collection and transmission of measurements or device information from remote devices.

### Q8. How do you handle offline devices?

Possible approaches:

- Detect missed heartbeats.
- Track last-seen timestamps.
- Use local buffering.
- Retry transmission.
- Implement reconnect logic.
- Alert when a device remains offline beyond a threshold.

### Q9. How do you handle a large number of sensor messages?

Possible approaches:

- MQTT brokers
- Horizontally scalable ingestion services
- Message queues or streaming platforms
- Batch writes
- Partitioned databases
- Time-series storage
- Data retention and downsampling

### Q10. How do you send real-time alerts?

I would process incoming telemetry, evaluate alert rules, generate alert events and use a notification service to deliver the alerts through WebSocket, push notifications, email or SMS, depending on the requirements.

### Q11. How do you secure IoT devices?

I would use device authentication, encrypted communication, access control, credential rotation, secure firmware updates and device monitoring.

### Q12. What is the difference between MQTT and WebSocket?

MQTT is a messaging protocol that provides publish/subscribe functionality, usually through a broker.

WebSocket provides a persistent, bidirectional communication channel between client and server.

---

## 15. Quick Revision

| Concept | Meaning |
|---|---|
| IoT | Connected physical devices exchanging data |
| Sensor | Collects environmental or physical measurements |
| Gateway | Connects devices to other networks or systems |
| MQTT | Lightweight publish/subscribe messaging protocol |
| Broker | Receives and distributes MQTT messages |
| Publisher | Sends messages |
| Subscriber | Receives messages based on subscriptions |
| Topic | Organizes MQTT messages |
| Telemetry | Device measurement data |
| Edge Computing | Processing data near the source |
| Cloud | Centralized processing and storage |
| Time-Series Database | Stores time-oriented measurements |
| WebSocket | Persistent bidirectional client-server communication |
| FCM | Push notification delivery service |
| Alert Engine | Evaluates rules and generates alerts |

---

## 16. Final Summary

IoT systems connect physical devices to software applications.

Sensors collect data, devices transmit it using communication protocols, gateways may aggregate or transform data, backend systems process it, databases store it, and applications display information or generate alerts.

A typical IoT architecture includes:

- Devices and sensors
- Connectivity
- Gateways
- MQTT or other messaging protocols
- Backend services
- Databases
- Analytics
- Notification services
- Frontend applications

IoT is not only about connecting devices. It is about securely collecting, processing, storing, analyzing and acting on data generated by physical devices.



# REST API vs RESTful API

## 1. What is REST?

REST stands for **Representational State Transfer**.

REST is an architectural style that provides guidelines for designing APIs so that different applications can communicate with each other.

For example:

- Frontend: React
- Backend: NestJS
- Database: PostgreSQL

The React application sends HTTP requests to the NestJS backend, and the backend retrieves or modifies data in PostgreSQL.

REST helps us design this communication in a standard and organized way.

---

## 2. What is a REST API?

A REST API is an API designed using REST-related principles.

An API allows two applications to communicate with each other.

For example, a React application wants to retrieve employee information from a NestJS backend.

The frontend sends:

```http
GET /employees
```

The backend retrieves the employee information from the database and returns it.

Example response:

```json
[
  {
    "id": 1,
    "name": "Rahul",
    "department": "IT"
  },
  {
    "id": 2,
    "name": "Amit",
    "department": "HR"
  }
]
```

---

## 3. What is RESTful API?

A RESTful API is an API that follows REST architectural principles and constraints.

In practical development, developers often use REST API and RESTful API interchangeably.

A RESTful API generally:

- Uses resources in URLs.
- Uses HTTP methods appropriately.
- Supports stateless communication.
- Provides a consistent interface.
- Supports caching where appropriate.
- Can operate through multiple layers.

---

## 4. REST API vs RESTful API

| REST | RESTful API |
|---|---|
| REST is an architectural style. | RESTful describes an API that follows REST principles. |
| Defines architectural constraints. | Implements those constraints in API design. |
| It is a set of guidelines. | It is an API implementation following those guidelines. |

In real-world development, these terms are often used interchangeably.

---

## 5. Action-Based API vs Resource-Based API

### Action-Based API

Some APIs use actions in their URLs.

```http
GET /getAllEmployees
GET /getEmployeeById/1
POST /createEmployee
PUT /updateEmployee/1
DELETE /deleteEmployee/1
```

These APIs work, but they are not the preferred resource-oriented REST design.

### Resource-Based API

RESTful API design generally focuses on resources.

Instead of putting the action in the URL, we use HTTP methods to describe the operation.

| HTTP Method | Endpoint | Purpose |
|---|---|---|
| GET | /employees | Get all employees |
| GET | /employees/1 | Get employee with ID 1 |
| POST | /employees | Create a new employee |
| PUT | /employees/1 | Replace employee data |
| PATCH | /employees/1 | Partially update employee |
| DELETE | /employees/1 | Delete employee |

### Important Concept

The URL represents the resource.

The HTTP method represents the operation.

Example:

```http
GET /employees
```

Means: Retrieve employees.

```http
POST /employees
```

Means: Create a new employee.

```http
PATCH /employees/1
```

Means: Update part of employee 1.

```http
DELETE /employees/1
```

Means: Delete employee 1.

---

## 6. HTTP Methods

### GET

Used to retrieve data.

```http
GET /employees
```

Returns all employees.

### POST

Used to create a new resource.

```http
POST /employees
```

Request Body:

```json
{
  "name": "Rahul",
  "department": "IT"
}
```

### PUT

Used to replace the complete resource representation.

```http
PUT /employees/1
```

Request Body:

```json
{
  "name": "Rahul",
  "department": "DevOps",
  "salary": 50000
}
```

### PATCH

Used to partially update a resource.

```http
PATCH /employees/1
```

Request Body:

```json
{
  "department": "DevOps"
}
```

Only the department is updated.

### DELETE

Used to delete a resource.

```http
DELETE /employees/1
```

---

## 7. REST Architectural Constraints

REST has six major architectural constraints.

### 1. Client-Server

The frontend and backend are separate.

Example:

- React: User interface
- NestJS: Backend
- PostgreSQL: Database

The frontend communicates with the backend through HTTP APIs.

The frontend doesn't need to know how the backend manages its database internally.

### 2. Stateless

The server should not depend on stored client session state to understand a particular request.

Each request must contain the information necessary for the server to process it.

Example:

```http
GET /employees
Authorization: Bearer <access_token>
```

The backend receives the request and token, validates the token, and processes the request.

Stateless does not mean the backend cannot use databases, caches, or other server-side storage.

### 3. Cacheable

Responses should indicate whether they can be cached.

Caching can reduce repeated requests and improve performance.

Example:

If the frontend requests employee information repeatedly, a cacheable response may be reused instead of retrieving the same data again.

### 4. Uniform Interface

The API should follow a consistent structure.

Example:

```http
GET /employees
POST /employees
GET /employees/1
PATCH /employees/1
DELETE /employees/1
```

The API uses resources and HTTP methods consistently.

### 5. Layered System

An API can operate through multiple layers.

Example:

```text
React Application
       |
       v
Load Balancer
       |
       v
API Gateway
       |
       v
NestJS Backend
       |
       v
PostgreSQL
```

The client doesn't necessarily know which internal layers are involved.

### 6. Code on Demand (Optional)

The server can optionally send executable code to the client.

For example, a server could send JavaScript that the client executes.

This is optional and is not commonly used as a defining feature of typical REST APIs.

---

## 8. HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 500 | Internal Server Error |

### Examples

#### 200 OK

Request successfully completed.

#### 201 Created

A new resource was created.

#### 204 No Content

The request succeeded but there is no response body.

#### 400 Bad Request

The client sent an invalid request.

#### 401 Unauthorized

Authentication is required or failed.

#### 403 Forbidden

The authenticated user doesn't have permission.

#### 404 Not Found

The requested resource doesn't exist.

#### 409 Conflict

The request conflicts with the current state of the resource.

#### 500 Internal Server Error

Something unexpected happened on the server.

---

## 9. Example RESTful API in NestJS

### Controller

```typescript
import {
  Controller,
  Get,
  Post,
  Patch,
  Delete,
  Param,
  Body,
} from '@nestjs/common';

@Controller('employees')
export class EmployeeController {

  @Get()
  getAllEmployees() {
    return 'Get all employees';
  }

  @Get(':id')
  getEmployeeById(@Param('id') id: string) {
    return `Get employee ${id}`;
  }

  @Post()
  createEmployee(@Body() body: any) {
    return body;
  }

  @Patch(':id')
  updateEmployee(
    @Param('id') id: string,
    @Body() body: any,
  ) {
    return {
      id,
      ...body,
    };
  }

  @Delete(':id')
  deleteEmployee(@Param('id') id: string) {
    return `Delete employee ${id}`;
  }
}
```

This controller follows a resource-oriented API design.

---

## 10. REST API Request Flow

```text
User
 |
 v
React Frontend
 |
 | HTTP Request
 | GET /employees
 v
NestJS Backend
 |
 v
Employee Controller
 |
 v
Employee Service
 |
 v
PostgreSQL
 |
 v
Response
 |
 v
React Frontend
```

### Step-by-Step

1. The user opens the employee page.
2. React sends a GET request to `/employees`.
3. NestJS receives the request.
4. The controller calls the service.
5. The service fetches employee data from PostgreSQL.
6. NestJS returns the response.
7. React displays the employee data.

---

## 11. Interview Answer

### What is the difference between REST API and RESTful API?

REST is an architectural style that defines guidelines for designing APIs, while RESTful API refers to an API designed to follow those guidelines.

In practical development, both terms are often used interchangeably.

For example, instead of creating action-based endpoints such as `/getAllEmployees` or `/createEmployee`, we use resource-based endpoints such as `/employees` with HTTP methods like GET, POST, PATCH, and DELETE.

This makes the API more consistent and easier to maintain.

---

## 12. Quick Revision

| Concept | Meaning |
|---|---|
| REST | Architectural style |
| RESTful | API following REST principles |
| Resource | Entity exposed through the API, such as employees |
| GET | Retrieve data |
| POST | Create data |
| PUT | Replace resource |
| PATCH | Partially update resource |
| DELETE | Delete resource |
| Stateless | Each request carries the information required for processing |
| Cacheable | Responses can be reused when permitted |
| Uniform Interface | Consistent resource and HTTP method conventions |
| Layered System | API communication can involve multiple layers |

---

## 13. Remember This

**URL = What resource do I want?**

**HTTP Method = What do I want to do with that resource?**

Example:

```http
GET /employees
```

Resource: Employees

Action: Retrieve

```http
POST /employees
```

Resource: Employees

Action: Create

```http
PATCH /employees/1
```

Resource: Employee 1

Action: Update partially

```http
DELETE /employees/1
```

Resource: Employee 1

Action: Delete
```


