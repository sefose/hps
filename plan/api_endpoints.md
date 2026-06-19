# API Endpoints Documentation

## Authentication Endpoints

### POST /api/auth/register
- **Request Body:**
  ```typescript
  {
    email: string;
    password: string;
    name: string;
  }
  ```
- **Response:**
  ```typescript
  {
    user: {
      id: string;
      email: string;
      name: string;
      role: 'ADMIN' | 'USER';
    };
    token: string;
  }
  ```
- **Description:** Registers a new user and returns an auth token.

### POST /api/auth/login
- **Request Body:**
  ```typescript
  {
    email: string;
    password: string;
  }
  ```
- **Response:**
  ```typescript
  {
    user: {
      id: string;
      email: string;
      name: string;
      role: 'ADMIN' | 'USER';
    };
    token: string;
  }
  ```
- **Description:** Logs in a user and returns an auth token.

## User Management Endpoints

### GET /api/users
- **Auth Required:** Admin
- **Response:**
  ```typescript
  {
    users: {
      id: string;
      email: string;
      name: string;
      role: 'ADMIN' | 'USER';
      points: number;
    }[];
  }