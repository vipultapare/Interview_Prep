
# NestJS – Modules, Controllers, Services & Dependency Injection

## Table of Contents

1. [Introduction to NestJS Architecture](#1-introduction-to-nestjs-architecture)
2. [Why NestJS Uses Modules, Controllers and Services](#2-why-nestjs-uses-modules-controllers-and-services)
3. [NestJS Architecture Overview](#3-nestjs-architecture-overview)
4. [Controllers](#4-controllers)
5. [Services](#5-services)
6. [Dependency Injection](#6-dependency-injection)
7. [Modules](#7-modules)
8. [Complete Project Implementation](#8-complete-project-implementation)
9. [How the Request Flow Works](#9-how-the-request-flow-works)
10. [Module Imports and Exports](#10-module-imports-and-exports)
11. [AppModule](#11-appmodule)
12. [NestJS CLI Commands](#12-nestjs-cli-commands)
13. [Project Structure](#13-project-structure)
14. [Controller vs Service vs Module](#14-controller-vs-service-vs-module)
15. [Common Mistakes](#15-common-mistakes)
16. [Interview Questions](#16-interview-questions)
17. [Interview-Ready Explanation](#17-interview-ready-explanation)
18. [Quick Revision](#18-quick-revision)

---

# 1. Introduction to NestJS Architecture

NestJS is a Node.js framework used to build scalable and maintainable backend applications.

NestJS uses TypeScript and provides a structured architecture based on several fundamental building blocks.

The three major building blocks are:

- Modules
- Controllers
- Services

These components help separate responsibilities within a backend application.

| Component | Responsibility |
|---|---|
| Module | Organizes related application components |
| Controller | Handles incoming HTTP requests |
| Service | Contains business logic |

---

# 2. Why NestJS Uses Modules, Controllers and Services

Imagine building a Project Management application.

The application needs to:

- Create projects.
- Fetch projects.
- Update projects.
- Delete projects.
- Manage clients.
- Manage users.
- Authenticate users.

If we put all the logic inside a single file, the application would become difficult to maintain.

Instead, NestJS separates responsibilities.

### Controller

Responsible for receiving requests and defining API endpoints.

### Service

Responsible for business logic and operations.

### Module

Responsible for organizing and connecting related components.

This separation makes the application:

- Maintainable
- Scalable
- Reusable
- Testable
- Organized

---

# 3. NestJS Architecture Overview

```text
                HTTP REQUEST
                     |
                     v
              ProjectsController
                     |
                     v
              ProjectsService
                     |
                     v
                  Database
                     |
                     v
              ProjectsService
                     |
                     v
              ProjectsController
                     |
                     v
                HTTP RESPONSE
```

Modules organize these components and manage their dependencies.

```text
                 ProjectsModule
                      |
          ┌───────────┴───────────┐
          |                       |
          v                       v
 ProjectsController         ProjectsService
```

---

# 4. Controllers

## What is a Controller?

A Controller is responsible for handling incoming HTTP requests and defining the routes through which clients interact with the backend application.

In simple words:

**A Controller is the entry point for HTTP requests.**

For example, when the frontend sends:

```http
GET /projects
```

The Controller receives the request and determines which method should execute.

## Creating a Controller

### projects.controller.ts

```typescript
import { Controller, Get } from '@nestjs/common';

@Controller('projects')
export class ProjectsController {

  @Get()
  getProjects() {
    return 'Getting all projects';
  }

}
```

### Understanding the Code

#### @Controller()

```typescript
@Controller('projects')
```

This defines the route prefix for the Controller.

All routes defined inside this Controller begin with:

```text
/projects
```

#### @Get()

```typescript
@Get()
```

This defines an HTTP GET route.

Combined with the Controller prefix, the endpoint becomes:

```http
GET /projects
```

#### getProjects()

```typescript
getProjects() {
  return 'Getting all projects';
}
```

This method executes when a request reaches the endpoint.

---

## Common Controller Decorators

| Decorator | Purpose |
|---|---|
| `@Controller()` | Defines a Controller |
| `@Get()` | Handles GET requests |
| `@Post()` | Handles POST requests |
| `@Put()` | Handles PUT requests |
| `@Patch()` | Handles PATCH requests |
| `@Delete()` | Handles DELETE requests |
| `@Param()` | Extracts route parameters |
| `@Query()` | Extracts query parameters |
| `@Body()` | Extracts request body |

## Example: CRUD Controller

```typescript
import {
  Controller,
  Get,
  Post,
  Put,
  Patch,
  Delete,
} from '@nestjs/common';

@Controller('projects')
export class ProjectsController {

  @Get()
  getAllProjects() {
    return 'Get all projects';
  }

  @Get(':id')
  getProjectById() {
    return 'Get project by ID';
  }

  @Post()
  createProject() {
    return 'Create project';
  }

  @Put(':id')
  updateProject() {
    return 'Replace project';
  }

  @Patch(':id')
  updateProjectPartially() {
    return 'Update project partially';
  }

  @Delete(':id')
  deleteProject() {
    return 'Delete project';
  }

}
```

### Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/projects` | Get all projects |
| GET | `/projects/:id` | Get one project |
| POST | `/projects` | Create project |
| PUT | `/projects/:id` | Replace/update project |
| PATCH | `/projects/:id` | Partially update project |
| DELETE | `/projects/:id` | Delete project |

---

## Route Parameters

Route parameters are used to identify specific resources.

### Example

```typescript
@Get(':id')
getProjectById(@Param('id') id: string) {
  return `Project ID: ${id}`;
}
```

Request:

```http
GET /projects/10
```

Response:

```text
Project ID: 10
```

---

## Query Parameters

Query parameters are commonly used for filtering, searching and pagination.

### Example

```typescript
@Get()
getProjects(@Query('status') status: string) {
  return `Projects with status: ${status}`;
}
```

Request:

```http
GET /projects?status=active
```

---

## Request Body

The request body is commonly used when creating or updating resources.

```typescript
@Post()
createProject(@Body() project: any) {
  return project;
}
```

Example request:

```json
{
  "name": "Shree Cement",
  "status": "active"
}
```

---

# 5. Services

## What is a Service?

A Service is responsible for implementing business logic.

In simple words:

**A Service is where the actual work is performed.**

Services commonly handle:

- Database operations
- Business logic
- Data processing
- Calculations
- External API communication
- Reusable operations

Controllers generally delegate business logic to Services.

---

## Creating a Service

### projects.service.ts

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class ProjectsService {

  getAllProjects() {
    return [
      { id: 1, name: 'Shree Cement' },
      { id: 2, name: 'Electrolux' },
      { id: 3, name: 'TSS' },
    ];
  }

  getProjectById(id: number) {
    return {
      id,
      name: 'Sample Project',
    };
  }

  createProject(project: any) {
    return {
      message: 'Project created successfully',
      project,
    };
  }

}
```

## What is @Injectable()?

```typescript
@Injectable()
```

This decorator marks a class as a provider that can participate in NestJS Dependency Injection.

NestJS can create and manage instances of the class and inject them into other classes when required.

---

## Why Do We Need Services?

Without Services, we might put business logic directly inside the Controller.

```typescript
@Controller('projects')
export class ProjectsController {

  @Get()
  getProjects() {

    // Database logic

    // Business logic

    // Validation logic

    // Data processing

  }

}
```

This makes Controllers difficult to maintain as the application grows.

Instead:

```text
ProjectsController
       |
       v
ProjectsService
       |
       v
Database
```

The Controller handles the request.

The Service performs the operation.

---

# 6. Dependency Injection

## What is Dependency Injection?

Dependency Injection is a design pattern where a class receives the dependencies it needs instead of creating those dependencies itself.

NestJS provides a built-in Dependency Injection system.

### Without Dependency Injection

```typescript
export class ProjectsController {

  private projectsService = new ProjectsService();

}
```

The Controller manually creates the Service.

This tightly couples the Controller to the implementation.

### With Dependency Injection

```typescript
export class ProjectsController {

  constructor(
    private readonly projectsService: ProjectsService
  ) {}

}
```

NestJS manages the instance and injects it into the Controller.

---

## Understanding Constructor Injection

```typescript
constructor(
  private readonly projectsService: ProjectsService
) {}
```

This is constructor-based Dependency Injection.

NestJS sees that the Controller requires `ProjectsService`.

If the Service is registered as a provider in the module, NestJS can resolve and inject it.

### Benefits

- Loose coupling
- Reusability
- Easier testing
- Easier maintenance
- Centralized dependency management

---

# 7. Modules

## What is a Module?

A Module is used to organize and group related application components.

In simple words:

**A Module tells NestJS which Controllers and Providers belong together and how they are connected.**

For example:

- AuthModule
- UsersModule
- ProjectsModule
- ClientsModule
- NotificationsModule

Each module manages a specific feature or domain.

---

## Creating a Module

### projects.module.ts

```typescript
import { Module } from '@nestjs/common';

import { ProjectsController } from './projects.controller';

import { ProjectsService } from './projects.service';

@Module({

  controllers: [ProjectsController],

  providers: [ProjectsService],

})

export class ProjectsModule {}
```

---

## Understanding @Module()

The `@Module()` decorator accepts metadata.

### Controllers

```typescript
controllers: [ProjectsController]
```

Registers the Controllers belonging to the module.

### Providers

```typescript
providers: [ProjectsService]
```

Registers Services and other providers with NestJS Dependency Injection.

### Imports

```typescript
imports: []
```

Allows the module to access providers exported from other modules that it imports.

### Exports

```typescript
exports: [ProjectsService]
```

Makes selected providers available to other modules that import this module.

---

## Module Metadata

| Property | Purpose |
|---|---|
| `controllers` | Registers Controllers |
| `providers` | Registers Services and other providers |
| `imports` | Imports other Modules |
| `exports` | Exposes selected Providers |

---

# 8. Complete Project Implementation

Let's create a simple Projects feature using Modules, Controllers and Services.

## Folder Structure

```text
src/
│
├── projects/
│   ├── projects.controller.ts
│   ├── projects.service.ts
│   └── projects.module.ts
│
├── app.module.ts
│
└── main.ts
```

---

## Step 1: Create Projects Service

### projects.service.ts

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class ProjectsService {

  private projects = [
    { id: 1, name: 'Shree Cement' },
    { id: 2, name: 'Electrolux' },
  ];

  getAllProjects() {
    return this.projects;
  }

  getProjectById(id: number) {
    return this.projects.find(
      project => project.id === id
    );
  }

  createProject(project: any) {

    const newProject = {
      id: this.projects.length + 1,
      ...project,
    };

    this.projects.push(newProject);

    return newProject;
  }

}
```

The Service contains the logic for retrieving and creating projects.

This example uses an in-memory array instead of a database.

---

## Step 2: Create Projects Controller

### projects.controller.ts

```typescript
import {
  Controller,
  Get,
  Post,
  Param,
  Body,
} from '@nestjs/common';

import { ProjectsService } from './projects.service';

@Controller('projects')
export class ProjectsController {

  constructor(
    private readonly projectsService: ProjectsService
  ) {}

  @Get()
  getAllProjects() {
    return this.projectsService.getAllProjects();
  }

  @Get(':id')
  getProjectById(@Param('id') id: string) {
    return this.projectsService.getProjectById(Number(id));
  }

  @Post()
  createProject(@Body() project: any) {
    return this.projectsService.createProject(project);
  }

}
```

The Controller receives HTTP requests and delegates operations to ProjectsService.

---

## Step 3: Create Projects Module

### projects.module.ts

```typescript
import { Module } from '@nestjs/common';

import { ProjectsController } from './projects.controller';

import { ProjectsService } from './projects.service';

@Module({

  controllers: [ProjectsController],

  providers: [ProjectsService],

})

export class ProjectsModule {}
```

The Module registers the Controller and Service.

---

## Step 4: Create App Module

### app.module.ts

```typescript
import { Module } from '@nestjs/common';

import { ProjectsModule } from './projects/projects.module';

@Module({

  imports: [ProjectsModule],

})

export class AppModule {}
```

The AppModule imports ProjectsModule.

---

# 9. How the Request Flow Works

Suppose the frontend sends:

```http
GET http://localhost:3000/projects
```

### Step 1: Frontend sends request

```http
GET /projects
```

### Step 2: Controller receives request

NestJS identifies:

```typescript
@Controller('projects')
```

and:

```typescript
@Get()
```

### Step 3: Controller calls Service

```typescript
return this.projectsService.getAllProjects();
```

### Step 4: Service executes business logic

```typescript
getAllProjects() {
  return this.projects;
}
```

The Service returns the data.

### Step 5: Controller returns the response

NestJS serializes the returned data into an HTTP response, generally JSON.

### Complete Flow

```text
Frontend
   |
   | GET /projects
   v
ProjectsController
   |
   | getAllProjects()
   v
ProjectsService
   |
   | Retrieves Data
   v
Database / Data Source
   |
   v
ProjectsService
   |
   v
ProjectsController
   |
   v
HTTP Response
```

---

# 10. Module Imports and Exports

Modules can share Providers with other modules.

Suppose ProjectsModule needs UsersService.

UsersService belongs to UsersModule.

We need to:

1. Register UsersService in UsersModule.
2. Export UsersService from UsersModule.
3. Import UsersModule into ProjectsModule.
4. Inject UsersService into ProjectsService.

---

## Step 1: Create Users Module

### users.module.ts

```typescript
import { Module } from '@nestjs/common';

import { UsersController } from './users.controller';

import { UsersService } from './users.service';

@Module({

  controllers: [UsersController],

  providers: [UsersService],

  exports: [UsersService],

})

export class UsersModule {}
```

The `exports` property makes UsersService available to importing modules.

---

## Step 2: Import UsersModule into ProjectsModule

### projects.module.ts

```typescript
import { Module } from '@nestjs/common';

import { ProjectsController } from './projects.controller';

import { ProjectsService } from './projects.service';

import { UsersModule } from '../users/users.module';

@Module({

  imports: [UsersModule],

  controllers: [ProjectsController],

  providers: [ProjectsService],

})

export class ProjectsModule {}
```

---

## Step 3: Inject UsersService into ProjectsService

### projects.service.ts

```typescript
import { Injectable } from '@nestjs/common';

import { UsersService } from '../users/users.service';

@Injectable()
export class ProjectsService {

  constructor(
    private readonly usersService: UsersService
  ) {}

  getProjectsByUser(userId: number) {

    const user = this.usersService.findUserById(userId);

    return {
      user,
      projects: [],
    };

  }

}
```

Now ProjectsService can use UsersService because UsersModule exports it and ProjectsModule imports UsersModule.

---

## Module Communication

```text
                UsersModule
                    |
                    |
              exports UsersService
                    |
                    v
               ProjectsModule
                    |
                    v
             ProjectsService
                    |
                    v
               UsersService
```

---

# 11. AppModule

AppModule is generally the root module of a NestJS application.

It imports the feature modules required by the application.

### app.module.ts

```typescript
import { Module } from '@nestjs/common';

import { AuthModule } from './auth/auth.module';

import { UsersModule } from './users/users.module';

import { ProjectsModule } from './projects/projects.module';

import { ClientsModule } from './clients/clients.module';

import { NotificationsModule } from './notifications/notifications.module';

@Module({

  imports: [
    AuthModule,
    UsersModule,
    ProjectsModule,
    ClientsModule,
    NotificationsModule,
  ],

})

export class AppModule {}
```

### AppModule Responsibilities

- Acts as the root module.
- Imports feature modules.
- Helps NestJS assemble the application dependency graph.

---

# 12. NestJS CLI Commands

NestJS CLI can automatically generate modules, controllers and services.

## Generate Module

```bash
nest g module projects
```

## Generate Controller

```bash
nest g controller projects
```

## Generate Service

```bash
nest g service projects
```

## Generate Complete CRUD Resource

```bash
nest g resource projects
```

The resource command generates a feature structure and scaffolding for common CRUD operations.

---

# 13. Project Structure

A scalable NestJS application may follow this structure:

```text
src/
│
├── app.module.ts
│
├── auth/
│   ├── auth.controller.ts
│   ├── auth.service.ts
│   └── auth.module.ts
│
├── users/
│   ├── users.controller.ts
│   ├── users.service.ts
│   └── users.module.ts
│
├── projects/
│   ├── projects.controller.ts
│   ├── projects.service.ts
│   └── projects.module.ts
│
├── clients/
│   ├── clients.controller.ts
│   ├── clients.service.ts
│   └── clients.module.ts
│
└── notifications/
    ├── notifications.controller.ts
    ├── notifications.service.ts
    └── notifications.module.ts
```

### Feature-Based Architecture

Each feature is organized into its own folder.

For example:

- Authentication
- Users
- Projects
- Clients
- Notifications

This makes the application easier to maintain and extend.

---

# 14. Controller vs Service vs Module

| Feature | Controller | Service | Module |
|---|---|---|---|
| Purpose | Handle requests | Business logic | Organize components |
| HTTP routes | Yes | No | No |
| HTTP request handling | Yes | No | No |
| Business logic | Ideally minimal | Yes | No |
| Database interaction | Usually delegates | Commonly | No |
| Decorator | `@Controller()` | `@Injectable()` | `@Module()` |
| DI role | Receives dependencies | Receives dependencies | Registers dependencies |
| Example | ProjectsController | ProjectsService | ProjectsModule |

---

# 15. Common Mistakes

## Mistake 1: Putting Everything in Controller

Controllers should generally remain focused on request handling.

Business logic should be delegated to Services or other appropriate providers.

---

## Mistake 2: Forgetting to Register Service

Incorrect:

```typescript
@Module({

  controllers: [ProjectsController],

})
export class ProjectsModule {}
```

If ProjectsController injects ProjectsService, ProjectsService must be registered or otherwise available through the module dependency graph.

Correct:

```typescript
@Module({

  controllers: [ProjectsController],

  providers: [ProjectsService],

})
export class ProjectsModule {}
```

---

## Mistake 3: Forgetting to Export a Service

If another module needs a Service, the owning module must export it, and the consuming module must import the owning module.

---

## Mistake 4: Manually Instantiating Services

Avoid:

```typescript
const service = new ProjectsService();
```

In NestJS, use Dependency Injection so the framework can manage the provider.

---

## Mistake 5: Confusing Modules and Services

A Module organizes and registers components.

A Service performs operations.

A Controller handles incoming requests.

---

# 16. Interview Questions

## Q1. What is a Controller in NestJS?

A Controller handles incoming HTTP requests, defines routes and delegates business logic to Services.

---

## Q2. What is a Service in NestJS?

A Service is a provider that generally contains business logic and performs operations such as database queries, calculations or external API interactions.

---

## Q3. What is a Module in NestJS?

A Module organizes related Controllers and Providers and manages dependencies through imports, exports and registrations.

---

## Q4. What is Dependency Injection?

Dependency Injection is a design pattern in which a class receives dependencies from an external system rather than creating them itself.

NestJS provides a built-in DI container.

---

## Q5. What is @Injectable()?

`@Injectable()` marks a class as a provider that can participate in NestJS Dependency Injection.

---

## Q6. What is @Controller()?

`@Controller()` defines a Controller and optionally its route prefix.

---

## Q7. What is @Module()?

`@Module()` defines module metadata such as Controllers, Providers, Imports and Exports.

---

## Q8. What is the purpose of providers?

Providers are classes or other injectable values that NestJS can manage and inject into other components.

Services are commonly registered as providers.

---

## Q9. What is the purpose of imports in a Module?

Imports allow a module to access providers exported from other modules.

---

## Q10. What is the purpose of exports in a Module?

Exports make selected providers available to other modules that import the module.

---

## Q11. How does a Controller communicate with a Service?

A Controller receives the Service through Dependency Injection, typically using constructor injection, and calls its methods.

---

## Q12. Why do we separate Controller and Service?

This separation keeps request handling separate from business logic, making applications more maintainable, reusable and testable.

---

## Q13. What is AppModule?

AppModule is generally the root module that imports the application's feature modules.

---

## Q14. What is constructor injection?

Constructor injection is a technique where dependencies are supplied through a class constructor.

---

## Q15. Can one Module use another Module's Service?

Yes. The module owning the Service exports it, and the consuming module imports that module.

---

# 17. Interview-Ready Explanation

If an interviewer asks:

**"Explain Modules, Controllers and Services in NestJS."**

You can answer:

NestJS follows a modular architecture in which Modules, Controllers and Services are the fundamental building blocks.

A Controller is responsible for handling incoming HTTP requests. We define API routes using decorators such as `@Get()`, `@Post()`, `@Put()` and `@Delete()`. The Controller receives the request, extracts the required data and delegates the business logic to a Service.

A Service is responsible for implementing business logic. We generally use Services for database operations, business rules, calculations, data processing and communication with other services. Services are decorated with `@Injectable()` so that NestJS can manage them through Dependency Injection.

A Module is used to organize related Controllers and Providers. Using the `@Module()` decorator, we register Controllers and Providers, import other modules when required and export providers that other modules need to access.

NestJS also provides Dependency Injection, which allows us to inject Services into Controllers or other Services instead of manually creating instances.

This separation of responsibilities makes the application modular, scalable, reusable and easier to maintain.

---

# 18. Quick Revision

| Concept | Meaning |
|---|---|
| NestJS | Node.js backend framework |
| Controller | Handles HTTP requests |
| Service | Contains business logic |
| Module | Organizes components |
| `@Controller()` | Defines a Controller |
| `@Injectable()` | Marks a class as injectable |
| `@Module()` | Defines module metadata |
| `@Get()` | Handles GET requests |
| `@Post()` | Handles POST requests |
| `@Param()` | Extracts route parameters |
| `@Query()` | Extracts query parameters |
| `@Body()` | Extracts request body |
| Dependency Injection | Provides dependencies to classes |
| Providers | Injectable components managed by NestJS |
| Imports | Imports other modules |
| Exports | Exposes providers to other modules |
| AppModule | Root module |

---

# Final Summary

```text
MODULE
   |
   |-- Organizes
   |
   |-- Controller
   |      |
   |      |-- Receives HTTP Request
   |      |
   |      |-- Calls Service
   |
   |-- Service
          |
          |-- Business Logic
          |
          |-- Database Operations
          |
          |-- External API Operations
```

### Remember

- **Module = Organizer**
- **Controller = Request Handler**
- **Service = Business Logic**
- **Dependency Injection = Dependencies provided by NestJS**

Understanding these four concepts is the foundation of building backend applications using NestJS.



# Dependency Injection (DI) and Access Modifiers in NestJS

## 1. What is Dependency Injection (DI)?

Dependency Injection (DI) is a design pattern in which a class receives the objects or dependencies it needs from another system instead of creating those objects itself.

In NestJS, the Dependency Injection system manages the creation and delivery of dependencies to the classes that need them.

### Simple Example

Imagine a ProjectsController needs a ProjectsService to fetch project data.

Without Dependency Injection, the Controller creates the Service itself.

With Dependency Injection, NestJS creates or resolves the Service and provides it to the Controller.

### Basic Flow

```mermaid
flowchart TD
    A[NestJS DI Container] --> B[Resolves ProjectsService]
    B --> C[Injects into ProjectsController]
    C --> D[Controller uses Service]
```

---

## 2. What is a Dependency?

A dependency is an object or class that another class requires to perform its work.

For example:

```typescript
export class ProjectsService {
  getProjects() {
    return ['Project A', 'Project B'];
  }
}
```

The ProjectsController needs ProjectsService to retrieve project data.

Therefore, ProjectsService is a dependency of ProjectsController.

---

## 3. Without Dependency Injection

In this approach, the Controller creates the Service by itself using the `new` keyword.

### projects.service.ts

```typescript
export class ProjectsService {
  getProjects() {
    return ['Project A', 'Project B'];
  }
}
```

### projects.controller.ts

```typescript
export class ProjectsController {
  private projectsService = new ProjectsService();

  getProjects() {
    return this.projectsService.getProjects();
  }
}
```

### What is happening?

```typescript
private projectsService = new ProjectsService();
```

- `ProjectsService` is a class.
- `new ProjectsService()` creates an instance of that class.
- The created instance is assigned to the `projectsService` property.
- The Controller is responsible for creating its own dependency.

### Problems with this approach

- The Controller is tightly coupled to ProjectsService.
- The Controller decides how its dependency is created.
- Replacing the dependency can require modifying the Controller.
- Testing and mocking dependencies can become more difficult.

---

## 4. What is Dependency Injection in NestJS?

Instead of creating the dependency manually, we allow NestJS to manage and provide it.

### Step 1: Create the Service

#### projects.service.ts

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class ProjectsService {
  getProjects() {
    return ['Project A', 'Project B'];
  }
}
```

### What is `@Injectable()`?

`@Injectable()` is a decorator that marks a class as available for NestJS's dependency injection system.

It allows NestJS to use the class as a provider and resolve its dependencies.

---

### Step 2: Register the Service in the Module

#### projects.module.ts

```typescript
import { Module } from '@nestjs/common';
import { ProjectsController } from './projects.controller';
import { ProjectsService } from './projects.service';

@Module({
  controllers: [ProjectsController],
  providers: [ProjectsService],
})
export class ProjectsModule {}
```

### What is `providers`?

The `providers` array tells NestJS which providers are available in the module's dependency injection context.

```typescript
providers: [ProjectsService]
```

Here, we are registering ProjectsService so NestJS can manage and provide it.

---

### Step 3: Inject the Service into the Controller

#### projects.controller.ts

```typescript
import { Controller, Get } from '@nestjs/common';
import { ProjectsService } from './projects.service';

@Controller('projects')
export class ProjectsController {
  constructor(
    private readonly projectsService: ProjectsService,
  ) {}

  @Get()
  getProjects() {
    return this.projectsService.getProjects();
  }
}
```

### What is happening here?

```typescript
constructor(
  private readonly projectsService: ProjectsService,
) {}
```

- `constructor` is the constructor of the class.
- `projectsService` is the dependency that the Controller needs.
- `ProjectsService` specifies the dependency's type.
- NestJS resolves and provides the dependency.
- `private` restricts access to the property.
- `readonly` prevents reassignment of the property.

The Controller does not manually create the ProjectsService instance.

NestJS manages the dependency.

---

## 5. How Does NestJS Dependency Injection Work?

When the NestJS application starts, the DI system roughly follows this process:

1. NestJS loads the module.
2. It checks the providers registered in the module.
3. It identifies the dependencies required by the Controller.
4. It resolves and creates or reuses the required provider instances according to their scope.
5. It injects the dependency into the Controller.
6. The Controller can use the injected Service.

### Flow Diagram

```mermaid
flowchart TD
    A[NestJS Application Starts] --> B[Loads ProjectsModule]
    B --> C[Finds ProjectsService in Providers]
    C --> D[Resolves ProjectsService]
    D --> E[Injects into ProjectsController]
    E --> F[Controller Uses ProjectsService]
```

---

## 6. Understanding `new` vs Dependency Injection

### Without DI

```typescript
export class ProjectsController {
  private projectsService = new ProjectsService();
}
```

Here, the Controller creates the dependency itself.

### With DI

```typescript
export class ProjectsController {
  constructor(
    private readonly projectsService: ProjectsService,
  ) {}
}
```

Here, the Controller declares the dependency it needs, and NestJS provides it.

| Without DI | With DI |
|---|---|
| Uses `new ProjectsService()` | Uses constructor injection |
| Controller creates the dependency | NestJS resolves the dependency |
| Controller manages creation | DI container manages creation |
| More tightly coupled | Easier to replace and mock dependencies |

---

# 7. TypeScript Access Modifiers

Access modifiers control where class properties and methods can be accessed.

TypeScript provides three commonly used access modifiers:

- `public`
- `private`
- `protected`

---

## 8. Public

`public` allows a property or method to be accessed from anywhere.

In TypeScript, class members are public by default when no access modifier is specified.

### Example

```typescript
class ProjectsService {
  public projectName = 'Project A';

  getProjectName() {
    return this.projectName;
  }
}
```

### Accessing from outside the class

```typescript
const service = new ProjectsService();

console.log(service.projectName);
```

This is allowed because `projectName` is public.

### Public in Constructor Injection

```typescript
constructor(
  public readonly projectsService: ProjectsService,
) {}
```

The projectsService property can be accessed from outside the class.

---

## 9. Private

`private` restricts direct access to a property or method to the class in which it is declared.

### Example

```typescript
class ProjectsService {
  private projectName = 'Project A';

  getProjectName() {
    return this.projectName;
  }
}
```

### Access inside the class

```typescript
getProjectName() {
  return this.projectName;
}
```

This is allowed.

### Access outside the class

```typescript
const service = new ProjectsService();

// TypeScript error
console.log(service.projectName);
```

This is not allowed because projectName is private.

### Private in Constructor Injection

```typescript
constructor(
  private readonly projectsService: ProjectsService,
) {}
```

The Controller can access the projectsService property internally.

But other code cannot directly access the property through a ProjectsController instance.

---

## 10. Protected

`protected` allows a property or method to be accessed:

- Inside the class where it is declared.
- Inside classes that inherit from that class.

It does not allow direct access from unrelated outside code.

### Example

```typescript
class BaseController {
  protected projectName = 'Project A';
}

class ProjectsController extends BaseController {
  getProjectName() {
    return this.projectName;
  }
}
```

The ProjectsController can access projectName because it inherits from BaseController.

### Outside Access

```typescript
const controller = new BaseController();

// TypeScript error
console.log(controller.projectName);
```

This is not allowed because projectName is protected.

### Protected in Constructor Injection

```typescript
constructor(
  protected readonly projectsService: ProjectsService,
) {}
```

This allows the current class and its subclasses to access the dependency.

---

## 11. Comparison of Access Modifiers

| Modifier | Same Class | Subclass | Outside Class |
|---|---|---|---|
| `public` | Yes | Yes | Yes |
| `protected` | Yes | Yes | No |
| `private` | Yes | No | No |

---

# 12. What is `readonly`?

`readonly` is a TypeScript modifier that prevents a property from being reassigned after its initialization or constructor assignment.

It does not prevent calling methods on the object.

### Example

```typescript
class ProjectsController {
  readonly projectName = 'Project A';
}
```

### Allowed

```typescript
console.log(controller.projectName);
```

### Not Allowed

```typescript
controller.projectName = 'Project B';
```

TypeScript reports an error because projectName is readonly.

---

## 13. readonly Does Not Mean the Object Is Immutable

Consider the following:

```typescript
class DatabaseService {
  connectionStatus = 'Disconnected';

  connect() {
    this.connectionStatus = 'Connected';
  }
}
```

Now:

```typescript
class ProjectsService {
  constructor(
    private readonly databaseService: DatabaseService,
  ) {}
}
```

The following is not allowed:

```typescript
this.databaseService = anotherDatabaseService;
```

But this is allowed:

```typescript
this.databaseService.connect();
```

And the DatabaseService can update its own internal properties.

### Why?

`readonly` prevents reassignment of the property reference.

It does not make the object itself immutable.

---

# 14. Why Do We Use `private readonly` in NestJS?

A common NestJS pattern is:

```typescript
constructor(
  private readonly projectsService: ProjectsService,
) {}
```

### `private`

The dependency is an internal property of the class.

Other unrelated classes cannot directly access it through the Controller instance.

### `readonly`

The dependency reference should not accidentally be reassigned.

### `ProjectsService`

It tells TypeScript and NestJS which dependency is expected.

### Constructor Injection

NestJS resolves and provides the dependency.

---

# 15. Understanding `private readonly` Together

```typescript
constructor(
  private readonly projectsService: ProjectsService,
) {}
```

This means:

- Create a property named `projectsService`.
- Its type is ProjectsService.
- Allow access only inside this class.
- Prevent reassignment of this property.
- Receive the dependency through the constructor.

---

# 16. What is Constructor Parameter Property Shorthand?

This code:

```typescript
constructor(
  private readonly projectsService: ProjectsService,
) {}
```

is a TypeScript feature called a parameter property.

It automatically declares a class property and assigns the constructor parameter to that property.

It is approximately equivalent to:

```typescript
export class ProjectsController {
  private readonly projectsService: ProjectsService;

  constructor(projectsService: ProjectsService) {
    this.projectsService = projectsService;
  }
}
```

Instead of writing both the property declaration and assignment, TypeScript allows us to use the shorter syntax.

---

# 17. Different Combinations

We can combine access modifiers with readonly.

| Syntax | Meaning |
|---|---|
| `public projectsService` | Accessible everywhere |
| `private projectsService` | Accessible only inside the class |
| `protected projectsService` | Accessible inside the class and subclasses |
| `public readonly projectsService` | Accessible everywhere, but cannot be reassigned |
| `private readonly projectsService` | Accessible only inside the class, but cannot be reassigned |
| `protected readonly projectsService` | Accessible inside the class and subclasses, but cannot be reassigned |

---

# 18. Complete NestJS Example

### projects.service.ts

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class ProjectsService {
  getProjects() {
    return [
      'Shree Cement',
      'Electrolux',
      'TSS',
    ];
  }
}
```

### projects.module.ts

```typescript
import { Module } from '@nestjs/common';
import { ProjectsController } from './projects.controller';
import { ProjectsService } from './projects.service';

@Module({
  controllers: [ProjectsController],
  providers: [ProjectsService],
})
export class ProjectsModule {}
```

### projects.controller.ts

```typescript
import { Controller, Get } from '@nestjs/common';
import { ProjectsService } from './projects.service';

@Controller('projects')
export class ProjectsController {
  constructor(
    private readonly projectsService: ProjectsService,
  ) {}

  @Get()
  getProjects() {
    return this.projectsService.getProjects();
  }
}
```

### API Request

```http
GET /projects
```

### Response

```json
[
  "Shree Cement",
  "Electrolux",
  "TSS"
]
```

---

# 19. Benefits of Dependency Injection

- **Loose coupling:** Classes don't need to manage the creation of their dependencies.
- **Reusability:** Providers can be reused by multiple components.
- **Testability:** Dependencies can be replaced with mock implementations.
- **Maintainability:** Dependency creation and configuration are managed centrally.
- **Scalability:** Managing dependencies becomes easier as the application grows.

---

# 20. Interview Questions

### Q1. What is Dependency Injection?

Dependency Injection is a design pattern in which a class receives its dependencies from an external system rather than creating them itself.

In NestJS, the DI container manages and provides dependencies.

### Q2. Why do we use Dependency Injection in NestJS?

We use DI to reduce coupling, improve reusability, simplify testing, and manage dependencies centrally.

### Q3. What is `@Injectable()`?

`@Injectable()` marks a class as available for NestJS's dependency injection system, allowing it to be registered and used as a provider.

### Q4. What is the role of `providers` in a Module?

The providers array registers classes and other provider definitions that NestJS can manage and resolve within the module's dependency injection context.

### Q5. What is constructor injection?

Constructor injection is a technique in which dependencies are provided to a class through its constructor.

### Q6. What is the difference between `private` and `protected`?

Private members are accessible only inside the declaring class.

Protected members are accessible inside the declaring class and its subclasses.

### Q7. What is the difference between `public` and `private`?

Public members can be accessed from anywhere.

Private members can only be accessed directly within the declaring class.

### Q8. What does `readonly` do?

Readonly prevents a property from being reassigned after initialization or constructor assignment.

### Q9. Does `readonly` make an object immutable?

No. It prevents reassignment of the property reference, not modification of the object's internal state.

### Q10. Why do we use `private readonly` in NestJS?

It restricts access to the injected property within the class and prevents reassignment of the dependency reference.

### Q11. Does changing `private` to `public` affect Dependency Injection?

No. Access modifiers control access to the property, not the DI mechanism.

### Q12. Does NestJS create a new Service instance for every request?

Not necessarily. By default, NestJS providers generally use singleton scope, meaning the same provider instance is shared within its module/application context. Request-scoped and transient providers behave differently.

---

# 21. Interview-Ready Explanation

Dependency Injection is a design pattern used to reduce coupling between classes.

In NestJS, when a Controller needs a Service, instead of creating that Service manually using the `new` keyword, we register the Service as a provider inside the Module and inject it through the Controller's constructor.

NestJS's DI container resolves and provides the required instance.

We commonly use `private readonly` in constructor injection. `private` restricts direct access to the property outside the class, while `readonly` prevents reassignment of the dependency reference.

This makes our code more maintainable, reusable and testable.

---

# 22. Quick Revision

| Concept | Meaning |
|---|---|
| Dependency | An object or class another class needs |
| DI | Providing dependencies instead of manually creating them |
| `@Injectable()` | Marks a class for NestJS's provider system |
| `providers` | Registers providers within a module |
| Constructor injection | Receives dependencies through the constructor |
| `new Service()` | Manually creates a Service instance |
| `private` | Restricts direct access to the class |
| `protected` | Restricts access to the class and subclasses |
| `public` | Allows access from anywhere |
| `readonly` | Prevents property reassignment |
| `private readonly` | Internal property that cannot be reassigned |
| DI Container | NestJS system that resolves and provides dependencies |

---

## The Most Important Concept

Without DI:

```typescript
private projectsService = new ProjectsService();
```

The Controller creates its own dependency.

With DI:

```typescript
constructor(
  private readonly projectsService: ProjectsService,
) {}
```

The Controller requests the dependency, and NestJS provides it.



# NestJS Backend Fundamentals: DTOs, Pipes, Entities & TypeORM

This README covers some of the fundamental concepts used while building backend applications using NestJS, TypeScript and PostgreSQL.

## Table of Contents

1. [Providers in NestJS](#1-providers-in-nestjs)
2. [DTO (Data Transfer Object)](#2-dto-data-transfer-object)
3. [Why DTO Alone Does Not Validate](#3-why-dto-alone-does-not-validate)
4. [Pipes in NestJS](#4-pipes-in-nestjs)
5. [ValidationPipe](#5-validationpipe)
6. [Built-in Pipes](#6-built-in-pipes)
7. [Entity in TypeORM](#7-entity-in-typeorm)
8. [Components of an Entity](#8-components-of-an-entity)
9. [What is TypeORM?](#9-what-is-typeorm)
10. [Working Without TypeORM](#10-working-without-typeorm)
11. [Working With TypeORM](#11-working-with-typeorm)
12. [TypeORM Repository](#12-typeorm-repository)
13. [CRUD Operations Without TypeORM](#13-crud-operations-without-typeorm)
14. [CRUD Operations With TypeORM](#14-crud-operations-with-typeorm)
15. [DTO vs Entity](#15-dto-vs-entity)
16. [TypeORM Synchronization and Migrations](#16-typeorm-synchronization-and-migrations)
17. [Complete Request Flow](#17-complete-request-flow)
18. [Interview Questions](#18-interview-questions)
19. [Quick Revision](#19-quick-revision)

---

# 1. Providers in NestJS

## What is a Provider?

A Provider is a class that NestJS can manage through its Dependency Injection system.

Providers are commonly used to implement:

- Business logic
- Database operations
- Services
- Repositories
- Helper functionality

A Service is the most common type of Provider.

### Example: ProjectsService

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class ProjectsService {
  getProjects() {
    return ['Project A', 'Project B', 'Project C'];
  }
}
```

### Understanding the code

- `@Injectable()` marks the class as available to NestJS's dependency injection system.
- `ProjectsService` contains the business logic.
- `getProjects()` is a method that returns project data.

## Registering the Provider

Providers must be registered inside the module.

```typescript
import { Module } from '@nestjs/common';
import { ProjectsService } from './projects.service';
import { ProjectsController } from './projects.controller';

@Module({
  controllers: [ProjectsController],
  providers: [ProjectsService],
})
export class ProjectsModule {}
```

### Why do we register a Service inside `providers`?

By registering the service, we tell NestJS to manage its instantiation and dependency resolution within the module context.

## Injecting the Provider into a Controller

```typescript
import { Controller, Get } from '@nestjs/common';
import { ProjectsService } from './projects.service';

@Controller('projects')
export class ProjectsController {
  constructor(private readonly projectsService: ProjectsService) {}

  @Get()
  getProjects() {
    return this.projectsService.getProjects();
  }
}
```

Instead of manually creating the service:

```typescript
const projectsService = new ProjectsService();
```

NestJS injects the required instance through the constructor.

### Benefits of Providers

- Separation of concerns
- Reusability
- Dependency Injection
- Easier testing
- Better maintainability
- Reduced coupling

---

# 2. DTO (Data Transfer Object)

## What is a DTO?

DTO stands for Data Transfer Object.

A DTO defines the expected structure of data that is transferred between parts of an application, commonly between the frontend and backend.

DTOs are commonly used to define the structure of:

- Request bodies
- API input data
- Data passed between application layers
- API response models (when designed for that purpose)

### Example: CreateUserDto

```typescript
export class CreateUserDto {
  id: number;
  name: string;
}
```

This DTO defines:

- `id` should be a number.
- `name` should be a string.

However, TypeScript types alone do not validate incoming HTTP data at runtime.

---

# 3. Why DTO Alone Does Not Validate

Consider the following DTO:

```typescript
export class CreateUserDto {
  id: number;
  name: string;
}
```

Suppose the frontend sends the following requests.

### Request 1

```json
{
  "id": 1,
  "name": "Samir"
}
```

### Request 2

```json
{
  "id": 1,
  "name": 344
}
```

### Request 3

```json
{
  "id": 1,
  "name": "West Timer"
}
```

Without runtime validation, all three requests can reach the controller.

| Request | Result without runtime validation |
|---|---|
| `1, "Samir"` | Can pass |
| `1, 344` | Can pass |
| `1, "West Timer"` | Can pass |

### Why?

TypeScript types are removed during compilation.

For example:

```typescript
name: string;
```

is a TypeScript declaration. It does not automatically enforce that incoming JSON must contain a string at runtime.

To perform runtime validation, we need validation decorators and a Pipe.

---

# 4. Pipes in NestJS

## What is a Pipe?

A Pipe is a mechanism that processes incoming data before it reaches the controller handler.

Pipes are commonly used for:

1. Validation
2. Transformation

### Validation

Validation checks whether the incoming data satisfies the required rules.

Example:

- Is the name a string?
- Is the email valid?
- Is the ID an integer?
- Is the password long enough?

### Transformation

Transformation converts incoming data into a different format or type.

Example:

- Convert a string `"10"` into the number `10`.
- Convert incoming data into a specific object structure.

### Request flow

```text
Frontend Request
      |
      v
     Pipe
      |
      |-- Validation
      |
      |-- Transformation
      |
      v
  Controller
      |
      v
   Service
```

---

# 5. ValidationPipe

ValidationPipe is a built-in NestJS Pipe that performs runtime validation using validation decorators.

To use it, we commonly use:

- `class-validator`
- `class-transformer`

## Installation

```bash
npm install class-validator class-transformer
```

## Step 1: Create a DTO with validation decorators

### create-user.dto.ts

```typescript
import { IsInt, IsString } from 'class-validator';

export class CreateUserDto {
  @IsInt()
  id: number;

  @IsString()
  name: string;
}
```

### Understanding the decorators

| Decorator | Purpose |
|---|---|
| `@IsInt()` | Ensures the value is an integer |
| `@IsString()` | Ensures the value is a string |

Now we have defined runtime validation rules.

## Step 2: Enable ValidationPipe globally

### main.ts

```typescript
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { ValidationPipe } from '@nestjs/common';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalPipes(
    new ValidationPipe(),
  );

  await app.listen(3000);
}

bootstrap();
```

Now NestJS will validate incoming data against the applicable DTO validation decorators.

## Step 3: Understanding validation

### Valid request

```json
{
  "id": 1,
  "name": "Samir"
}
```

The request passes validation.

### Invalid request

```json
{
  "id": 1,
  "name": 344
}
```

The request fails because `name` is expected to be a string.

NestJS returns a `400 Bad Request` response by default when validation fails.

The controller handler will not execute for that request.

---

# 6. Built-in Pipes

NestJS provides several built-in Pipes.

| Pipe | Purpose |
|---|---|
| `ValidationPipe` | Validates incoming data against DTO validation rules |
| `ParseIntPipe` | Converts and validates integer input |
| `ParseBoolPipe` | Converts and validates boolean input |
| `ParseUUIDPipe` | Validates UUID values |
| `ParseArrayPipe` | Parses and validates arrays |
| `DefaultValuePipe` | Provides a default value when input is absent |

## Example: ParseIntPipe

```typescript
import {
  Controller,
  Get,
  Param,
  ParseIntPipe,
} from '@nestjs/common';

@Controller('projects')
export class ProjectsController {

  @Get(':id')
  getProject(@Param('id', ParseIntPipe) id: number) {
    return id;
  }
}
```

### Request

```text
GET /projects/10
```

The URL parameter initially arrives as a string.

ParseIntPipe converts the parameter into an integer.

### Results

| Input | Result |
|---|---|
| `/projects/10` | Accepted |
| `/projects/25` | Accepted |
| `/projects/abc` | Rejected |

---

# 7. Entity in TypeORM

## What is an Entity?

An Entity is a class that represents and maps to a database table when using TypeORM.

For example, consider a PostgreSQL table called `users`.

| id | name | email |
|---|---|---|
| 1 | Samir | samir@gmail.com |
| 2 | Vipul | vipul@gmail.com |
| 3 | Rahul | rahul@gmail.com |

Instead of manually mapping database rows into application objects, TypeORM allows us to define an Entity.

### user.entity.ts

```typescript
import {
  Entity,
  PrimaryGeneratedColumn,
  Column,
} from 'typeorm';

@Entity('users')
export class User {

  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Column()
  email: string;
}
```

This class represents the `users` table.

---

# 8. Components of an Entity

## 8.1 @Entity()

```typescript
@Entity('users')
```

This decorator tells TypeORM that the class represents the `users` database table.

---

## 8.2 @PrimaryGeneratedColumn()

```typescript
@PrimaryGeneratedColumn()
id: number;
```

Defines a primary key with a generated value.

For example:

| id | name |
|---|---|
| 1 | Samir |
| 2 | Vipul |
| 3 | Rahul |

The database typically generates the ID when a record is inserted.

---

## 8.3 @Column()

```typescript
@Column()
name: string;
```

Maps a property to a database column.

### Column configuration

```typescript
@Column({ unique: true })
email: string;
```

The column is configured with a uniqueness constraint.

```typescript
@Column({ default: true })
isActive: boolean;
```

The column has a default value.

```typescript
@Column({ length: 100 })
name: string;
```

Configures the column length.

---

## 8.4 @CreateDateColumn()

```typescript
@CreateDateColumn()
createdAt: Date;
```

TypeORM automatically manages the creation timestamp when the entity is inserted.

---

## 8.5 @UpdateDateColumn()

```typescript
@UpdateDateColumn()
updatedAt: Date;
```

TypeORM automatically manages the update timestamp for applicable entity update operations.

---

## Complete Entity Example

```typescript
import {
  Entity,
  PrimaryGeneratedColumn,
  Column,
  CreateDateColumn,
  UpdateDateColumn,
} from 'typeorm';

@Entity('users')
export class User {

  @PrimaryGeneratedColumn()
  id: number;

  @Column({ length: 100 })
  name: string;

  @Column({ unique: true })
  email: string;

  @Column({ default: true })
  isActive: boolean;

  @CreateDateColumn()
  createdAt: Date;

  @UpdateDateColumn()
  updatedAt: Date;
}
```

---

# 9. What is TypeORM?

TypeORM stands for Object Relational Mapper.

ORM means Object Relational Mapping.

It allows us to interact with relational databases using TypeScript/JavaScript classes, objects and methods.

Instead of manually writing SQL for every common CRUD operation, TypeORM provides methods such as:

- `save()`
- `find()`
- `findOneBy()`
- `update()`
- `delete()`
- `remove()`

TypeORM maps Entities to database tables.

### Example

Instead of manually writing:

```sql
SELECT * FROM users;
```

We can use:

```typescript
userRepository.find();
```

TypeORM translates the operation into SQL and executes it through the database driver.

TypeORM does not eliminate SQL. SQL is still executed by the database.

---

# 10. Working Without TypeORM

We can interact with PostgreSQL directly using a driver such as `pg`.

## Step 1: Install the driver

```bash
npm install pg
npm install -D @types/pg
```

## Step 2: Create a DatabaseService

### database.service.ts

```typescript
import { Injectable } from '@nestjs/common';
import { Pool } from 'pg';

@Injectable()
export class DatabaseService {

  private readonly pool: Pool;

  constructor() {
    this.pool = new Pool({
      host: 'localhost',
      port: 5432,
      user: 'postgres',
      password: 'your_password',
      database: 'my_database',
    });
  }

  query(sql: string, params?: any[]) {
    return this.pool.query(sql, params);
  }
}
```

### Understanding the code

- `Pool` manages PostgreSQL connections.
- `query()` executes SQL statements.
- `params` contains parameterized query values.

---

# 11. Creating a Table Without TypeORM

We manually execute SQL.

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL
);
```

### Explanation

| SQL | Purpose |
|---|---|
| `CREATE TABLE users` | Creates the table |
| `id SERIAL` | Generates an integer ID |
| `PRIMARY KEY` | Identifies the primary key |
| `name VARCHAR(100)` | Defines the name column |
| `NOT NULL` | Requires a value |
| `email VARCHAR(255)` | Defines the email column |
| `UNIQUE` | Prevents duplicate email values |

Without an ORM, we manually manage the schema using SQL scripts or migrations.

---

# 12. TypeORM Repository

## What is a Repository?

A Repository is an object provided by TypeORM that allows us to perform database operations for a particular Entity.

For example:

```typescript
Repository<User>
```

This Repository manages database operations for the User Entity.

It provides methods such as:

| Method | Purpose |
|---|---|
| `create()` | Creates an Entity instance from data |
| `save()` | Saves an Entity to the database |
| `find()` | Retrieves multiple records |
| `findOneBy()` | Retrieves one record based on conditions |
| `update()` | Updates matching records |
| `delete()` | Deletes matching records |
| `remove()` | Removes an existing Entity instance |

---

# 13. CRUD Operations Without TypeORM

## INSERT

```typescript
async createUser(name: string, email: string) {
  const result = await this.databaseService.query(
    `INSERT INTO users (name, email)
     VALUES ($1, $2)
     RETURNING *`,
    [name, email],
  );

  return result.rows[0];
}
```

SQL:

```sql
INSERT INTO users (name, email)
VALUES ($1, $2)
RETURNING *;
```

---

## SELECT All

```typescript
async getUsers() {
  const result = await this.databaseService.query(
    `SELECT * FROM users`,
  );

  return result.rows;
}
```

SQL:

```sql
SELECT * FROM users;
```

---

## SELECT By ID

```typescript
async getUserById(id: number) {
  const result = await this.databaseService.query(
    `SELECT * FROM users WHERE id = $1`,
    [id],
  );

  return result.rows[0];
}
```

SQL:

```sql
SELECT * FROM users WHERE id = $1;
```

---

## UPDATE

```typescript
async updateUser(id: number, name: string) {
  const result = await this.databaseService.query(
    `UPDATE users
     SET name = $1
     WHERE id = $2
     RETURNING *`,
    [name, id],
  );

  return result.rows[0];
}
```

SQL:

```sql
UPDATE users
SET name = $1
WHERE id = $2
RETURNING *;
```

---

## DELETE

```typescript
async deleteUser(id: number) {
  const result = await this.databaseService.query(
    `DELETE FROM users
     WHERE id = $1
     RETURNING *`,
    [id],
  );

  return result.rows[0];
}
```

SQL:

```sql
DELETE FROM users
WHERE id = $1
RETURNING *;
```

---

# 14. CRUD Operations With TypeORM

## Step 1: Install TypeORM

```bash
npm install @nestjs/typeorm typeorm pg
```

## Step 2: Create an Entity

### user.entity.ts

```typescript
import {
  Entity,
  PrimaryGeneratedColumn,
  Column,
} from 'typeorm';

@Entity('users')
export class User {

  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Column({ unique: true })
  email: string;
}
```

## Step 3: Configure TypeORM

### app.module.ts

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { User } from './users/user.entity';

@Module({
  imports: [
    TypeOrmModule.forRoot({
      type: 'postgres',
      host: 'localhost',
      port: 5432,
      username: 'postgres',
      password: 'your_password',
      database: 'my_database',
      entities: [User],
      synchronize: false,
    }),
  ],
})
export class AppModule {}
```

### Configuration

| Property | Purpose |
|---|---|
| `type` | Database type |
| `host` | Database host |
| `port` | Database port |
| `username` | Database username |
| `password` | Database password |
| `database` | Database name |
| `entities` | Registers Entities |
| `synchronize` | Controls automatic schema synchronization |

---

## Step 4: Register Repository in UsersModule

### users.module.ts

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { UsersService } from './users.service';
import { UsersController } from './users.controller';
import { User } from './user.entity';

@Module({
  imports: [
    TypeOrmModule.forFeature([User]),
  ],
  controllers: [UsersController],
  providers: [UsersService],
})
export class UsersModule {}
```

`TypeOrmModule.forFeature([User])` registers the User Repository for injection in this module.

---

## Step 5: Inject Repository into the Service

### users.service.ts

```typescript
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { User } from './user.entity';

@Injectable()
export class UsersService {

  constructor(
    @InjectRepository(User)
    private readonly userRepository: Repository<User>,
  ) {}
}
```

### Explanation

- `Repository<User>` represents the repository for the User Entity.
- `@InjectRepository(User)` tells NestJS to inject the User Repository.
- `userRepository` is used to interact with the database.

---

# 15. DTO vs Entity

| DTO | Entity |
|---|---|
| Defines the data structure expected by the API | Represents the database table |
| Commonly used for incoming request data | Used for database mapping |
| Contains validation decorators | Contains ORM mapping decorators |
| Example: `CreateUserDto` | Example: `User` |
| Defines the API input contract | Defines the database model |

## DTO Example

```typescript
import { IsEmail, IsString } from 'class-validator';

export class CreateUserDto {

  @IsString()
  name: string;

  @IsEmail()
  email: string;
}
```

The DTO defines the input contract.

## Entity Example

```typescript
import {
  Entity,
  PrimaryGeneratedColumn,
  Column,
} from 'typeorm';

@Entity('users')
export class User {

  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Column()
  email: string;
}
```

The Entity defines the database mapping.

### Why do we need both?

The DTO and Entity serve different purposes.

The DTO defines what data the API accepts.

The Entity defines how data is represented and mapped to the database.

For example, when creating a user, the frontend may not need to provide an ID.

The Entity contains the ID because the database table needs a primary key.

---

# 16. TypeORM Synchronization and Migrations

## synchronize: true

```typescript
TypeOrmModule.forRoot({
  type: 'postgres',
  // other configuration
  synchronize: true,
});
```

TypeORM can synchronize Entity definitions with the database schema during application startup.

This can be useful in development, but it is generally not recommended for production.

Schema changes can be risky when synchronization is enabled.

## Migrations

Migrations are controlled scripts that describe database schema changes.

For example:

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL
);
```

A migration allows us to apply schema changes in a controlled and versioned manner.

### Why migrations?

- Controlled database changes
- Version history
- Safer production deployments
- Consistent environments
- Rollback support, when implemented

---

# 17. Complete Request Flow

```text
Frontend
   |
   | HTTP Request
   v
ValidationPipe
   |
   | Validates request data
   v
DTO
   |
   | Defines expected data
   v
Controller
   |
   | Handles the request
   v
Provider / Service
   |
   | Business logic
   v
Repository
   |
   | TypeORM database operations
   v
Entity
   |
   | Maps data to the database table
   v
PostgreSQL
```

### Responsibilities

| Component | Responsibility |
|---|---|
| Frontend | Sends request |
| Pipe | Validates and transforms incoming data |
| DTO | Defines expected data structure |
| Controller | Handles HTTP requests |
| Provider/Service | Executes business logic |
| Repository | Performs database operations |
| Entity | Maps application objects to database tables |
| PostgreSQL | Stores and retrieves data |

---

# 18. Interview Questions

## Q1. What is a DTO in NestJS?

A DTO, or Data Transfer Object, defines the structure of data transferred between parts of an application, commonly used to define the expected request body structure.

We commonly use DTOs with validation decorators from class-validator.

---

## Q2. Does a DTO validate data automatically?

No.

TypeScript type declarations alone do not perform runtime validation.

To validate incoming request data, we need validation decorators and a runtime validation mechanism such as NestJS ValidationPipe.

---

## Q3. What is a Pipe in NestJS?

A Pipe is a mechanism that processes incoming data before it reaches a controller handler.

Pipes are commonly used for validation and transformation.

---

## Q4. What is ValidationPipe?

ValidationPipe is a built-in NestJS Pipe that validates incoming data against validation rules defined using decorators.

It commonly works with class-validator and class-transformer.

---

## Q5. What is an Entity?

An Entity is a class that maps to a database table when using an ORM such as TypeORM.

It defines the database mapping for properties, columns and relationships.

---

## Q6. What is TypeORM?

TypeORM is an Object Relational Mapper that allows us to interact with relational databases using TypeScript classes, objects and Repository methods.

It reduces the need to manually write SQL for common database operations.

---

## Q7. What is a Repository in TypeORM?

A Repository is an object that provides methods to perform database operations for a specific Entity.

Examples include `find()`, `save()`, `update()` and `delete()`.

---

## Q8. What is the difference between TypeORM and raw SQL?

With raw SQL, we manually write SQL statements and execute them through a database driver.

With TypeORM, we use Entities and Repository methods for common operations, and TypeORM handles the query execution through the database driver.

---

## Q9. Does TypeORM eliminate SQL?

No.

TypeORM abstracts many common operations, but SQL is still executed by the database.

SQL knowledge is still important for complex queries, optimization and database-specific operations.

---

## Q10. Does creating an Entity automatically create a database table?

Not by itself.

Schema creation depends on the TypeORM configuration and schema-management approach.

`synchronize: true` can synchronize schema automatically, while migrations provide a controlled approach.

---

## Q11. What is the difference between save() and create()?

`create()` creates an Entity instance using the supplied data. It does not persist the record by itself.

`save()` persists an Entity to the database. It can insert a new record or update an existing record depending on the entity and primary key.

---

## Q12. Why should synchronize not be enabled in production?

Automatic schema synchronization can cause unexpected database schema changes and potentially data loss.

Production database changes should generally be managed through migrations.

---

# 19. Quick Revision

| Concept | Remember |
|---|---|
| Provider | A class managed by NestJS DI, commonly used for business logic |
| DTO | Defines expected data structure |
| Validation Decorators | Define runtime validation rules |
| Pipe | Validates or transforms incoming data |
| ValidationPipe | Executes DTO validation rules |
| Entity | Maps a class to a database table |
| `@Entity()` | Defines the Entity/table mapping |
| `@Column()` | Maps a property to a database column |
| `@PrimaryGeneratedColumn()` | Defines a generated primary key |
| TypeORM | ORM that abstracts common database operations |
| Repository | Performs database operations for an Entity |
| `create()` | Creates an Entity instance |
| `save()` | Persists an Entity |
| `find()` | Retrieves records |
| `update()` | Updates records |
| `delete()` | Deletes records |
| Raw SQL | Directly writes SQL queries |
| Migration | Versioned and controlled schema change |
| `synchronize` | Automatically synchronizes schema when enabled |

---

## Interview-ready summary

In NestJS, DTOs define the structure of incoming data, and we use validation decorators to define runtime validation rules. Pipes such as ValidationPipe execute those rules before the request reaches the controller handler. Providers, commonly Services, contain the business logic and are managed through NestJS Dependency Injection. When using TypeORM, we define Entities to map application classes to database tables. TypeORM provides Repository methods such as save, find, update and delete to perform common database operations without manually writing SQL for every operation. However, SQL is still executed internally, and understanding SQL remains important. Without TypeORM, we can use a database driver such as pg and write SQL queries directly. For production schema management, migrations are generally preferred over automatic synchronization.

---


# Guards in NestJS

## 1. What is a Guard?

A Guard in NestJS is used to determine whether an incoming request is allowed to access a particular API endpoint or not.

In simple words:

> A Guard acts like a security checkpoint before a request reaches the controller method.

Imagine a company building. Before entering the building, a security guard checks your ID card. If you are authorized, you can enter. Otherwise, you are stopped.

A NestJS Guard works similarly. When a request comes to a protected API, the Guard checks whether the request is allowed to proceed.

For example:

| API | Access |
|---|---|
| `GET /products` | Public |
| `GET /profile` | Authenticated users |
| `GET /reports` | ADMIN or MANAGER |
| `DELETE /users/:id` | ADMIN only |

Guards help us implement authentication and authorization in our application.

---

## 2. Why do we need Guards?

Suppose we have an API:

```typescript
@Get('dashboard')
getDashboard() {
  return 'Welcome to Dashboard';
}
```

Without a Guard, this endpoint can execute without the authentication or authorization checks provided by that Guard.

But suppose we want only authenticated users to access the Dashboard.

We need a mechanism to check the request before the controller method executes.

This is where Guards are used.

---

## 3. NestJS Request Lifecycle

Guards execute after middleware and before interceptors and pipes in the NestJS request lifecycle.

```text
Incoming HTTP Request
        |
        v
    Middleware
        |
        v
      Guards
        |
        v
   Interceptors
        |
        v
      Pipes
        |
        v
   Controller
        |
        v
     Service
        |
        v
    Database
```

Guards can decide whether a request should proceed to the next stages.

If the Guard allows the request, processing continues.

If the Guard blocks the request, the controller handler does not execute.

---

## 4. Understanding CanActivate

Every Guard commonly implements the `CanActivate` interface.

The interface requires a method called:

```typescript
canActivate(context: ExecutionContext)
```

Example:

```typescript
import {
  Injectable,
  CanActivate,
  ExecutionContext,
} from '@nestjs/common';

@Injectable()
export class AuthGuard implements CanActivate {

  canActivate(context: ExecutionContext): boolean {
    return true;
  }
}
```

### Important concepts

| Concept | Meaning |
|---|---|
| `@Injectable()` | Makes the class available to NestJS Dependency Injection |
| `CanActivate` | Interface that defines the Guard contract |
| `ExecutionContext` | Provides information about the current request, controller and handler |
| `canActivate()` | Method that decides whether the request should proceed |
| `return true` | Allows the request |
| `return false` | Blocks the request |

A Guard can return a boolean, Promise or Observable of a boolean.

---

## 5. What is ExecutionContext?

`ExecutionContext` provides information about the current execution context.

In an HTTP application, it helps us access:

- HTTP Request
- HTTP Response
- Controller
- Route handler
- Execution type

To access the request:

```typescript
const request = context.switchToHttp().getRequest();
```

This gives us access to the current HTTP request object.

For example, the request object contains:

```typescript
request.headers
request.body
request.params
request.query
request.user
```

We don't create `ExecutionContext` ourselves. NestJS provides it when executing the Guard.

---

# JWT Authentication

## 6. What is JWT?

JWT stands for JSON Web Token.

JWT is commonly used to transmit identity and authorization claims between a client and a server.

A JWT is typically generated after a user successfully logs in.

For example, a user submits:

```json
{
  "email": "user@gmail.com",
  "password": "mypassword"
}
```

The backend validates these credentials against the database.

If the credentials are correct, the backend generates a JWT.

---

## 7. JWT Structure

A JWT consists of three parts:

```text
HEADER.PAYLOAD.SIGNATURE
```

Example:

```text
xxxxx.yyyyy.zzzzz
```

### Header

Contains information about the token type and signing algorithm.

### Payload

Contains claims about the user or token.

Example:

```json
{
  "sub": 101,
  "email": "user@gmail.com",
  "role": "ADMIN",
  "iat": 1760000000,
  "exp": 1760003600
}
```

| Property | Meaning |
|---|---|
| `sub` | Subject, commonly the user ID |
| `email` | User email |
| `role` | Role or authorization claim |
| `iat` | Issued-at timestamp |
| `exp` | Expiration timestamp |

JWT payloads are encoded, not encrypted by default.

Never store passwords or sensitive secrets in JWT payloads.

### Signature

The signature helps verify that the token was signed by a trusted issuer and that the signed contents have not been tampered with.

---

## 8. How is a JWT generated?

During login:

```text
User
  |
  | Email + Password
  v
Backend
  |
  v
Database
  |
  | Verify credentials
  v
Authentication Service
  |
  v
Generate JWT
  |
  v
Return Token to Client
```

The backend signs the token using a secret key or private key, depending on the signing algorithm.

Conceptually:

```text
JWT Payload + Signing Key
          |
          v
      Signed JWT
```

The signing key must remain on the server.

---

# Authentication vs Authorization

## 9. Authentication

Authentication answers:

> Who are you?

It verifies the identity of the user.

For JWT authentication, this commonly involves:

- Extracting the token.
- Verifying its signature.
- Checking expiration and relevant claims.
- Extracting trusted identity information.

Example:

```json
{
  "sub": 101,
  "email": "user@gmail.com",
  "role": "ADMIN"
}
```

---

## 10. Authorization

Authorization answers:

> What are you allowed to access?

It checks whether an authenticated user has permission to perform a specific action.

Examples:

| User Role | Permission |
|---|---|
| ADMIN | Delete users |
| MANAGER | View reports |
| USER | View personal profile |

Authentication verifies the identity.

Authorization checks the permissions.

---

# Implementing JWT Verification in NestJS

## 11. Installing JWT Package

```bash
npm install @nestjs/jwt
```

---

## 12. Configure JwtModule

In an AuthModule, configure the JwtModule.

```typescript
import { Module } from '@nestjs/common';
import { JwtModule } from '@nestjs/jwt';

@Module({
  imports: [
    JwtModule.register({
      secret: process.env.JWT_SECRET,
      signOptions: {
        expiresIn: '1h',
      },
    }),
  ],
})
export class AuthModule {}
```

For production, keep secrets in environment variables or a secure secret-management system.

Do not hardcode signing secrets in your source code.

---

## 13. Generating a JWT

Example AuthService:

```typescript
import { Injectable } from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';

@Injectable()
export class AuthService {

  constructor(
    private readonly jwtService: JwtService,
  ) {}

  async login(user: any) {

    const payload = {
      sub: user.id,
      email: user.email,
      role: user.role,
    };

    return {
      access_token: await this.jwtService.signAsync(payload),
    };
  }
}
```

Here:

```typescript
const payload = {
  sub: user.id,
  email: user.email,
  role: user.role,
};
```

We prepare the claims we want to put inside the token.

Then:

```typescript
this.jwtService.signAsync(payload);
```

signs the payload and generates the JWT.

The token is returned to the client.

---

# Implementing AuthGuard

## 14. Why do we need an AuthGuard?

Suppose the client sends this request:

```http
GET /dashboard
Authorization: Bearer eyJhbGciOiJIUzI1Ni...
```

The backend must:

1. Extract the Authorization header.
2. Extract the JWT.
3. Verify the token.
4. Check relevant claims such as expiration.
5. Extract the verified payload.
6. Attach the payload to the request.
7. Allow or reject the request.

---

## 15. Create AuthGuard

Create:

`auth.guard.ts`

```typescript
import {
  Injectable,
  CanActivate,
  ExecutionContext,
  UnauthorizedException,
} from '@nestjs/common';

import { JwtService } from '@nestjs/jwt';

@Injectable()
export class AuthGuard implements CanActivate {

  constructor(
    private readonly jwtService: JwtService,
  ) {}

  async canActivate(
    context: ExecutionContext,
  ): Promise<boolean> {

    const request = context.switchToHttp().getRequest();

    const authHeader = request.headers.authorization;

    if (!authHeader) {
      throw new UnauthorizedException('Token missing');
    }

    const [type, token] = authHeader.split(' ');

    if (type !== 'Bearer' || !token) {
      throw new UnauthorizedException('Invalid token format');
    }

    try {

      const payload = await this.jwtService.verifyAsync(token);

      request.user = payload;

    } catch (error) {

      throw new UnauthorizedException(
        'Invalid or expired token',
      );

    }

    return true;
  }
}
```

---

## 16. Understanding AuthGuard step by step

### Step 1: Get the HTTP request

```typescript
const request = context.switchToHttp().getRequest();
```

This gives us access to the incoming request.

### Step 2: Extract the Authorization header

```typescript
const authHeader = request.headers.authorization;
```

The client might send:

```http
Authorization: Bearer abc123
```

### Step 3: Check whether the header exists

```typescript
if (!authHeader) {
  throw new UnauthorizedException('Token missing');
}
```

If the header is missing, we reject the request.

### Step 4: Extract the token

```typescript
const [type, token] = authHeader.split(' ');
```

For:

```http
Authorization: Bearer abc123
```

We get:

```text
type = Bearer
token = abc123
```

### Step 5: Verify the JWT

```typescript
const payload = await this.jwtService.verifyAsync(token);
```

This verifies the JWT using the configured verification key and validates relevant JWT claims, such as expiration when present.

If the token is invalid, expired, or cannot be verified, the method throws an error.

### Step 6: Attach the payload to the request

```typescript
request.user = payload;
```

After verification, we attach the trusted token payload to the request.

Example:

```typescript
request.user = {
  sub: 101,
  email: 'user@gmail.com',
  role: 'ADMIN',
};
```

Other parts of the application can now access the verified user information.

### Step 7: Allow the request

```typescript
return true;
```

The request is allowed to proceed.

---

# Database Verification

## 17. Do we need to query the database for every request?

No, not necessarily.

JWT authentication can be stateless.

After a user logs in, the backend generates a signed token containing relevant claims.

For subsequent requests, the backend can verify the token's signature and expiration without querying the database every time.

### JWT verification without a database lookup

```text
Client Request
     |
     v
AuthGuard
     |
     v
Verify JWT Signature
     |
     v
Check Expiration
     |
     v
Extract Claims
     |
     v
Controller
```

The backend can verify the JWT using its configured signing or verification key.

---

## 18. When do we need a database lookup?

Sometimes we need additional checks.

For example:

- Is the user still active?
- Has the account been deleted?
- Has the user been blocked?
- Has the user's role changed?
- Has the token been revoked?
- Does the user still have the required permissions?

In these cases, the backend might query the database or another state store.

### Example

Suppose the token contains:

```json
{
  "sub": 101,
  "role": "ADMIN"
}
```

But the database says:

```text
id: 101
role: USER
isActive: false
```

The JWT may still have a valid signature and may not have expired.

However, the application can reject the user because their account is disabled.

This is an additional security check, not a requirement of basic JWT signature verification.

---

## 19. JWT Authentication with Database Verification

```text
Incoming Request
      |
      v
AuthGuard
      |
      v
Verify JWT
      |
      v
Extract User ID
      |
      v
Database Lookup
      |
      v
Check User Status
      |
      v
Allow / Reject
```

Depending on the application's requirements, database lookups may be replaced or optimized using caching, session stores, revocation lists or other mechanisms.

---

# Applying the Guard

## 20. Protect a Controller

```typescript
import {
  Controller,
  Get,
  UseGuards,
} from '@nestjs/common';

import { AuthGuard } from './auth.guard';

@Controller('dashboard')
export class DashboardController {

  @Get()
  @UseGuards(AuthGuard)
  getDashboard() {
    return 'Welcome to Dashboard';
  }
}
```

The `@UseGuards(AuthGuard)` decorator tells NestJS to execute the Guard before executing the controller handler.

---

## 21. Controller-level Guards

```typescript
@Controller('users')
@UseGuards(AuthGuard)
export class UsersController {

  @Get('profile')
  getProfile() {
    return 'Profile';
  }

  @Get()
  getUsers() {
    return 'Users';
  }
}
```

The Guard applies to all route handlers in this controller.

---

## 22. Global Guards

A Guard can also be applied globally.

```typescript
app.useGlobalGuards(new AuthGuard());
```

However, if the Guard requires dependencies such as JwtService, registering it through NestJS dependency injection using `APP_GUARD` is generally preferable.

Example:

```typescript
import { Module } from '@nestjs/common';
import { APP_GUARD } from '@nestjs/core';

@Module({
  providers: [
    {
      provide: APP_GUARD,
      useClass: AuthGuard,
    },
  ],
})
export class AppModule {}
```

---

# Role-Based Authorization

## 23. Why do we need a RolesGuard?

Suppose our application has:

- ADMIN
- MANAGER
- USER

We want:

| API | Required Role |
|---|---|
| `GET /profile` | Authenticated user |
| `GET /reports` | ADMIN or MANAGER |
| `DELETE /users/:id` | ADMIN |

AuthGuard verifies the user's identity.

But we also need to check the user's role.

This is the responsibility of a RolesGuard.

---

## 24. Create Roles Decorator

`roles.decorator.ts`

```typescript
import { SetMetadata } from '@nestjs/common';

export const ROLES_KEY = 'roles';

export const Roles = (...roles: string[]) =>
  SetMetadata(ROLES_KEY, roles);
```

This decorator stores metadata about the roles required by a route.

Example:

```typescript
@Roles('ADMIN')
```

This means the route requires the ADMIN role when used with a RolesGuard that reads this metadata.

---

## 25. Create RolesGuard

`roles.guard.ts`

```typescript
import {
  Injectable,
  CanActivate,
  ExecutionContext,
  ForbiddenException,
} from '@nestjs/common';

import { Reflector } from '@nestjs/core';

import { ROLES_KEY } from './roles.decorator';

@Injectable()
export class RolesGuard implements CanActivate {

  constructor(
    private readonly reflector: Reflector,
  ) {}

  canActivate(context: ExecutionContext): boolean {

    const requiredRoles = this.reflector.getAllAndOverride<string[]>(
      ROLES_KEY,
      [
        context.getHandler(),
        context.getClass(),
      ],
    );

    if (!requiredRoles) {
      return true;
    }

    const request = context.switchToHttp().getRequest();

    const user = request.user;

    if (!user || !requiredRoles.includes(user.role)) {
      throw new ForbiddenException('Access denied');
    }

    return true;
  }
}
```

---

## 26. What is Reflector?

Reflector is a NestJS utility that allows us to read metadata attached to controllers or route handlers.

The `Roles` decorator stores metadata.

For example:

```typescript
@Roles('ADMIN')
```

The Reflector reads this metadata.

```typescript
const requiredRoles = this.reflector.getAllAndOverride<string[]>(
  ROLES_KEY,
  [
    context.getHandler(),
    context.getClass(),
  ],
);
```

This retrieves the roles required by the current route or controller.

---

## 27. Apply RolesGuard

```typescript
import {
  Controller,
  Delete,
  Param,
  UseGuards,
} from '@nestjs/common';

import { Roles } from './roles.decorator';
import { RolesGuard } from './roles.guard';

@Controller('users')
@UseGuards(RolesGuard)
export class UsersController {

  @Delete(':id')
  @Roles('ADMIN')
  deleteUser(@Param('id') id: string) {
    return `User ${id} deleted`;
  }
}
```

Now the `DELETE /users/:id` endpoint requires the ADMIN role.

---

# Authentication and Authorization Together

## 28. Use Both Guards

```typescript
@UseGuards(AuthGuard, RolesGuard)
@Roles('ADMIN')
@Delete(':id')
deleteUser() {
  return 'User deleted';
}
```

The AuthGuard verifies the JWT and attaches the verified claims to `request.user`.

The RolesGuard checks whether the authenticated user has the required role.

The controller executes only if both Guards allow the request.

---

## 29. Complete Request Flow

```text
Client
  |
  | Authorization: Bearer JWT
  v
AuthGuard
  |
  |-- Extract token
  |-- Verify signature
  |-- Check expiration
  |-- Extract claims
  |-- Attach claims to request.user
  |
  v
RolesGuard
  |
  |-- Read required roles
  |-- Check user role
  |
  v
Controller
  |
  v
Service
  |
  v
Repository
  |
  v
Database
```

---

# 401 Unauthorized vs 403 Forbidden

| Status Code | Meaning |
|---|---|
| `401 Unauthorized` | Authentication is missing or invalid |
| `403 Forbidden` | Authentication may be valid, but the user does not have sufficient permission |

### Example

| Scenario | Response |
|---|---|
| Token missing | 401 |
| Token invalid | 401 |
| Token expired | 401 |
| USER tries to access ADMIN API | 403 |
| ADMIN accesses ADMIN API | Allowed |

---

# Guards vs Middleware

| Middleware | Guards |
|---|---|
| Executes before Guards | Executes after middleware |
| General request processing | Access-control decisions |
| Doesn't inherently know the handler that will execute | Access to ExecutionContext |
| Uses `next()` to continue | Returns boolean, Promise or Observable |
| Often used for logging, parsing, general request processing | Often used for authentication and authorization |

---

# Guards vs Other NestJS Concepts

| Concept | Responsibility |
|---|---|
| Guard | Determines whether the request is allowed |
| Pipe | Validates or transforms incoming data |
| DTO | Defines request data structure and validation rules |
| Controller | Handles incoming HTTP requests |
| Provider / Service | Business logic |
| Repository | Database operations |
| Entity | Maps application classes to database tables |
| Interceptor | Wraps request/response handling |
| Exception Filter | Handles exceptions |

---

# Interview Answer

Guards in NestJS are used to determine whether an incoming request is allowed to access a particular route or not. They implement the CanActivate interface and contain a canActivate method, which decides whether the request should proceed or be blocked.

Guards are commonly used for authentication and authorization. For example, an authentication Guard can verify a JWT token before allowing a user to access a protected API, while a role-based Guard can check whether the authenticated user has the required permissions, such as ADMIN or MANAGER.

Guards have access to ExecutionContext, which allows them to inspect the current request, controller and route handler. We can apply Guards at the method level, controller level, or globally.

In a typical NestJS application, authentication is handled using Guards, request validation is handled using Pipes, business logic is handled by Services, and database operations are handled by repositories.

---

# Key Takeaways

- A Guard acts as a security checkpoint for an API.
- Guards implement the `CanActivate` interface.
- `canActivate()` decides whether a request should proceed.
- `ExecutionContext` gives access to the current execution context.
- `@UseGuards()` applies Guards to routes or controllers.
- Authentication answers: Who are you?
- Authorization answers: What are you allowed to access?
- JWT signature verification doesn't necessarily require a database lookup.
- Database checks can be used to verify current account status, revocation or permissions.
- `AuthGuard` commonly verifies JWTs.
- `RolesGuard` commonly checks authorization.
- `401` is associated with failed or missing authentication.
- `403` is associated with insufficient authorization.



# NestJS Request Parameter Decorators

## 1. Introduction

In NestJS, parameter decorators are used to extract specific information from an incoming HTTP request.

Instead of manually accessing the entire request object, NestJS provides decorators that allow us to extract specific data such as:

- URL path parameters
- Query parameters
- Request body
- HTTP headers
- Client IP address
- Entire request object

The most commonly used request parameter decorators are:

| Decorator | Purpose |
|---|---|
| `@Param()` | Extract route parameters |
| `@Query()` | Extract query string parameters |
| `@Body()` | Extract request body |
| `@Headers()` | Extract HTTP headers |
| `@Req()` | Access the entire request object |
| `@Ip()` | Extract client IP address |

---

## 2. Understanding an HTTP Request

Consider the following API request:

```http
GET http://localhost:3000/projects/101?status=active&limit=10
```

This request contains:

- Route parameter: `101`
- Query parameter: `status=active`
- Query parameter: `limit=10`

The URL can be understood as:

```text
/projects/101?status=active&limit=10
         |
         |-- Route Parameter: 101
         |
         |-- Query Parameter: status=active
         |
         |-- Query Parameter: limit=10
```

Each decorator allows us to extract a different part of the request.

---

# 3. @Param()

## What is @Param()?

`@Param()` is used to extract dynamic parameters from the URL path.

These parameters are defined in the route using a colon (`:`).

### Example URL

```http
GET /projects/101
```

Here, `101` represents the project ID.

### Controller Example

```typescript
import { Controller, Get, Param } from '@nestjs/common';

@Controller('projects')
export class ProjectsController {

  @Get(':id')
  getProject(@Param('id') id: string) {
    return `Project ID: ${id}`;
  }
}
```

### Understanding the Code

```typescript
@Get(':id')
```

Defines a dynamic route parameter named `id`.

```typescript
@Param('id') id: string
```

Extracts the value of `id` from the URL.

### Request

```http
GET /projects/101
```

### Extracted Value

```typescript
id = "101"
```

### Other Examples

```text
/users/5
/projects/101
/orders/5001
/products/25
```

### When to use @Param()

Use `@Param()` when you want to identify a specific resource.

Examples:

- Get a user by ID
- Get a project by ID
- Get an order by ID
- Get a product by ID

---

# 4. @Query()

## What is @Query()?

`@Query()` is used to extract query parameters from the URL.

Query parameters are generally used for:

- Filtering
- Searching
- Sorting
- Pagination
- Data customization

### Example URL

```http
GET /projects?status=active&limit=10
```

Here:

- `status=active`
- `limit=10`

These are query parameters.

### Controller Example

```typescript
import { Controller, Get, Query } from '@nestjs/common';

@Controller('projects')
export class ProjectsController {

  @Get()
  getProjects(
    @Query('status') status: string,
    @Query('limit') limit: string,
  ) {
    return {
      status,
      limit,
    };
  }
}
```

### Understanding the Code

```typescript
@Query('status') status: string
```

Extracts the `status` query parameter.

```typescript
@Query('limit') limit: string
```

Extracts the `limit` query parameter.

### Request

```http
GET /projects?status=active&limit=10
```

### Response

```json
{
  "status": "active",
  "limit": "10"
}
```

### Extracting All Query Parameters

Instead of extracting individual query parameters, we can extract all of them.

```typescript
@Get()
getProjects(@Query() query: any) {
  return query;
}
```

### Request

```http
GET /projects?status=active&limit=10&sort=name
```

### Response

```json
{
  "status": "active",
  "limit": "10",
  "sort": "name"
}
```

### When to use @Query()?

Use `@Query()` when you want to customize the data returned by an API.

Examples:

- Pagination
- Search
- Filtering
- Sorting

---

# 5. @Body()

## What is @Body()?

`@Body()` is used to extract data from the request body.

It is commonly used with HTTP methods such as:

- POST
- PUT
- PATCH

When a client sends data to the server, that data is usually included in the request body.

### Example Request

```http
POST /projects
Content-Type: application/json
```

### Request Body

```json
{
  "name": "Shree Cement",
  "status": "active"
}
```

### Controller Example

```typescript
import { Controller, Post, Body } from '@nestjs/common';

@Controller('projects')
export class ProjectsController {

  @Post()
  createProject(@Body() body: any) {
    return body;
  }
}
```

### Understanding the Code

```typescript
@Body() body: any
```

Extracts the entire request body.

### Extracting a Specific Property

```typescript
@Post()
createProject(
  @Body('name') name: string,
) {
  return name;
}
```

This extracts only the `name` property.

### Request Body

```json
{
  "name": "Shree Cement",
  "status": "active"
}
```

### Extracted Value

```typescript
name = "Shree Cement"
```

### When to use @Body()?

Use `@Body()` when the client sends data that the server needs to process.

Examples:

- Creating a user
- Creating a project
- Updating user information
- Updating project details
- Submitting forms

In real applications, DTOs are generally used with `@Body()` for type safety and runtime validation.

---

# 6. @Headers()

## What is @Headers()?

`@Headers()` is used to extract HTTP headers from the incoming request.

HTTP headers contain additional information about the request.

Examples:

- Authorization
- Content-Type
- Accept
- User-Agent

### Example Request

```http
GET /projects
Authorization: Bearer abc123
Content-Type: application/json
```

### Controller Example

```typescript
import { Controller, Get, Headers } from '@nestjs/common';

@Controller('projects')
export class ProjectsController {

  @Get()
  getProjects(
    @Headers('authorization') authorization: string,
  ) {
    return authorization;
  }
}
```

### Understanding the Code

```typescript
@Headers('authorization') authorization: string
```

Extracts the `authorization` header from the request.

### Extracted Value

```text
Bearer abc123
```

### When to use @Headers()?

Use `@Headers()` when you need information from HTTP headers.

Examples:

- Extracting authorization information
- Reading content type
- Reading custom headers
- Reading client-sent metadata

---

# 7. @Req()

## What is @Req()?

`@Req()` provides access to the entire HTTP request object.

Instead of extracting only one specific property, it allows you to access the complete request.

### Controller Example

```typescript
import { Controller, Get, Req } from '@nestjs/common';
import { Request } from 'express';

@Controller('projects')
export class ProjectsController {

  @Get()
  getProjects(@Req() request: Request) {
    return {
      query: request.query,
      params: request.params,
      headers: request.headers,
      body: request.body,
    };
  }
}
```

### Understanding the Code

```typescript
@Req() request: Request
```

Provides access to the request object.

From the request object, we can access:

```typescript
request.query
request.params
request.headers
request.body
request.method
request.url
```

### When to use @Req()?

Use `@Req()` when you need access to multiple request properties or when working with request-specific functionality that is not conveniently available through a dedicated decorator.

However, NestJS generally recommends using dedicated decorators such as `@Param()`, `@Query()`, `@Body()` and `@Headers()` whenever possible.

---

# 8. @Ip()

## What is @Ip()?

`@Ip()` is used to extract the IP address of the client making the request.

### Controller Example

```typescript
import { Controller, Get, Ip } from '@nestjs/common';

@Controller('projects')
export class ProjectsController {

  @Get()
  getProjects(@Ip() ip: string) {
    return {
      clientIp: ip,
    };
  }
}
```

### Example Response

```json
{
  "clientIp": "127.0.0.1"
}
```

The actual IP returned depends on the server, deployment environment and proxy configuration.

### When to use @Ip()?

Examples:

- Request logging
- Audit logging
- Monitoring
- IP-related security controls

Be careful when relying on IP addresses for security, especially when your application is behind proxies.

---

# 9. Difference Between Parameter Decorators

| Decorator | Data Source | Example |
|---|---|---|
| `@Param()` | URL path | `/projects/101` |
| `@Query()` | Query string | `/projects?status=active` |
| `@Body()` | Request body | JSON payload |
| `@Headers()` | HTTP headers | `Authorization` |
| `@Req()` | Entire request | Request object |
| `@Ip()` | Client IP | IP address |

---

# 10. Real-World API Examples

## Get a project by ID

```http
GET /projects/101
```

```typescript
@Get(':id')
getProject(@Param('id') id: string) {
  return this.projectsService.getProject(id);
}
```

Here, `@Param()` identifies the project.

---

## Filter projects

```http
GET /projects?status=active
```

```typescript
@Get()
getProjects(@Query('status') status: string) {
  return this.projectsService.getProjects(status);
}
```

Here, `@Query()` filters projects.

---

## Pagination

```http
GET /projects?page=1&limit=10
```

```typescript
@Get()
getProjects(
  @Query('page') page: string,
  @Query('limit') limit: string,
) {
  return this.projectsService.getProjects(page, limit);
}
```

Here, `@Query()` provides pagination values.

---

## Create a project

```http
POST /projects
```

```json
{
  "name": "Shree Cement",
  "status": "active"
}
```

```typescript
@Post()
createProject(@Body() body: any) {
  return this.projectsService.createProject(body);
}
```

Here, `@Body()` extracts the submitted data.

---

# 11. Important: Query Parameters Are Strings

Query parameters are generally received as strings.

For example:

```http
GET /projects?limit=10
```

Without transformation:

```typescript
limit = "10"
```

This is a string, not a number.

To convert it into a number, you can use `ParseIntPipe`.

```typescript
import { Controller, Get, Query, ParseIntPipe } from '@nestjs/common';

@Controller('projects')
export class ProjectsController {

  @Get()
  getProjects(
    @Query('limit', ParseIntPipe) limit: number,
  ) {
    return limit;
  }
}
```

Now NestJS parses the value into an integer.

If the value cannot be parsed, NestJS throws an HTTP exception.

---

# 12. Request Flow

```text
Client
  |
  | HTTP Request
  |
  | GET /projects/101?status=active
  v
NestJS Controller
  |
  |-- @Param()  ---> 101
  |
  |-- @Query()  ---> status=active
  |
  |-- @Body()  ---> Request payload
  |
  |-- @Headers() ---> Request headers
  |
  v
Controller Handler
  |
  v
Service
  |
  v
Database
  |
  v
Response
```

---

# 13. Interview-Ready Answer

In NestJS, parameter decorators are used to extract specific information from incoming HTTP requests.

`@Param()` is used to extract route parameters from the URL path, such as an ID in `/users/10`.

`@Query()` is used to extract query string parameters, which are generally used for filtering, searching, sorting and pagination, such as `/users?page=1&limit=10`.

`@Body()` is used to extract data from the request body, typically when creating or updating resources.

`@Headers()` is used to access HTTP headers, such as authorization tokens, while `@Req()` provides access to the entire request object.

I generally prefer using specific decorators instead of `@Req()` because they make the controller cleaner, more readable and easier to maintain.

---

# 14. Quick Revision

| Decorator | Remember |
|---|---|
| `@Param()` | Which resource? |
| `@Query()` | How should I filter, search or retrieve it? |
| `@Body()` | What data am I sending? |
| `@Headers()` | What metadata is attached to the request? |
| `@Req()` | Give me the entire request object. |
| `@Ip()` | Give me the client IP. |

---

## Simple Example to Remember

```http
GET /users/10?role=admin
```

- `@Param('id')` → `10`
- `@Query('role')` → `admin`

```http
POST /users
```

```json
{
  "name": "Vipul",
  "email": "vipul@example.com"
}
```

- `@Body()` → Extracts the submitted JSON data.




