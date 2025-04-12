This document provides an overview of the database schema and design used in the Mursica-FM project. The database is managed using [Prisma](https://www.prisma.io/), a modern ORM that simplifies database interactions and migrations.

### Overview

The database schema is defined in the [`schema.prisma`](../backend/prisma/schema.prisma) file located in the `backend/prisma/` directory. It uses PostgreSQL as the database provider, with the connection URL specified in the `DATABASE_URL` environment variable.

### Key Features

- **UUID-based Primary Keys**: All models use UUIDs as primary keys for better scalability and uniqueness.
- **Timestamps**: Each model includes `createdAt` and `updatedAt` fields to track record creation and updates.
- **Unique Constraints**: Certain fields, such as `email` in the `User` model and `token` in the `OAuthToken` model, are marked as unique to ensure data integrity.

---

## Models

### 1. **ClientToken**

This model stores tokens for client authentication.

| Field        | Type      | Attributes                  | Description                     |
|--------------|-----------|-----------------------------|---------------------------------|
| `id`         | `String`  | `@id @default(uuid())`      | Primary key.                    |
| `token`      | `String`  | `@unique`                  | Unique client token.            |
| `validUntil` | `DateTime`|                             | Expiration date of the token.   |
| `createdAt`  | `DateTime`| `@default(now())`           | Timestamp of record creation.   |
| `updatedAt`  | `DateTime`| `@updatedAt`               | Timestamp of last update.       |

---

### 2. **OAuthToken**

This model manages OAuth tokens for third-party integrations.

| Field           | Type      | Attributes                  | Description                     |
|------------------|-----------|-----------------------------|---------------------------------|
| `id`            | `String`  | `@id @default(uuid())`      | Primary key.                    |
| `token`         | `String`  | `@unique`                  | Unique OAuth token.             |
| `refreshToken`  | `String`  | `@unique`                  | Unique refresh token.           |
| `validUntil`    | `DateTime`|                             | Expiration date of the token.   |
| `createdAt`     | `DateTime`| `@default(now())`           | Timestamp of record creation.   |
| `updatedAt`     | `DateTime`| `@updatedAt`               | Timestamp of last update.       |

---

### 3. **State**

This model stores application states or configurations.

| Field        | Type      | Attributes                  | Description                     |
|--------------|-----------|-----------------------------|---------------------------------|
| `id`         | `String`  | `@id @default(uuid())`      | Primary key.                    |
| `state`      | `String`  | `@unique`                  | Unique state identifier.        |
| `createdAt`  | `DateTime`| `@default(now())`           | Timestamp of record creation.   |
| `updatedAt`  | `DateTime`| `@updatedAt`               | Timestamp of last update.       |

---

### 4. **User**

This model represents users of the application.

| Field        | Type      | Attributes                  | Description                     |
|--------------|-----------|-----------------------------|---------------------------------|
| `id`         | `String`  | `@id @default(uuid())`      | Primary key.                    |
| `name`       | `String`  |                             | User's name.                    |
| `email`      | `String`  | `@unique`                  | Unique email address.           |
| `password`   | `String`  |                             | Hashed password.                |
| `createdAt`  | `DateTime`| `@default(now())`           | Timestamp of record creation.   |
| `updatedAt`  | `DateTime`| `@updatedAt`               | Timestamp of last update.       |

---

## Design Principles

1. **Scalability**: The use of UUIDs ensures that the database can scale horizontally without primary key conflicts.
2. **Data Integrity**: Unique constraints and timestamps help maintain data consistency and traceability.
3. **Extensibility**: The schema is designed to be easily extendable for future requirements.

---

## Managing the Database

### Applying Migrations

To apply schema changes to the database, run the following command in the `backend` directory: `npm run prisma:migrate`. More details can be found on the [Developing](https://github.com/Dominicdaniel86/Mursica-FM/wiki/Developing) page.
