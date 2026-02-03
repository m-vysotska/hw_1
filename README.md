## Project setup

```bash
$ npm install
```

## Compile and run the project

```bash
# development
$ npm run start

# watch mode
$ npm run start:dev


## Architectural Overview

This project is built on **NestJS** with **TypeScript** using a modular architecture.  
The goal is to create a **scalable, maintainable, and environment-aware** structure.

Key principles:

- **Modularity:** Each feature (Users, etc.) is encapsulated in its own module.
- **Separation of Concerns:** Controllers handle API routes, services contain business logic, modules manage dependencies.
- **Environment Configuration:** All environment-specific settings are centralized in a single configuration file and loaded via environment variables.
- **TypeScript:** Ensures type safety and better IDE support.

---

## Project Structure
src/
├─ main.ts # Application entrypoint
├─ app.module.ts # Root module
├─ config/
│ └─ configuration.ts # Centralized environment configuration
├─ users/
│ ├─ users.module.ts # Users feature module
│ ├─ users.service.ts
│ └─ users.controller.ts

**Explanation of Structure:**

- **`AppModule`**  
  Acts as the root of the application. It imports all feature modules, providing a single place to manage the core dependencies.
  
- **`UsersModule`**  
  Encapsulates all user-related logic. Its service handles business rules, while the controller handles API endpoints. This pattern can be repeated for other domains like Orders or Products.

- **`config/configuration.ts`**  
  Stores environment-specific variables, such as database connection strings, ports, and secrets. Centralizing configuration ensures all parts of the application can access the same settings safely.

- **`main.ts`**  
  The bootstrap file for the NestJS server. It initializes the application and loads the modules and configuration.

## Environment Configuration

Environment variables allow **flexible deployment** across local, development, and production environments.

Example `.env.local`:

PORT=3000
JWT_SECRET=dev_secret
