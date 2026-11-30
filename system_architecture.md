# System Design Specifications

## Overview

The system uses a React Native mobile application backed by a Node.js and Express API, with PostgreSQL as its relational database.

## Technology Stack

| Layer | Technology |
| --- | --- |
| **Mobile application** | **React Native** |
| **Backend runtime** | **Node.js** |
| **API framework** | **Express** |
| **Database** | **PostgreSQL** |

## High-Level Architecture

1. The React Native application sends requests to the Express API over HTTPS.
2. The API validates requests, applies business logic, and accesses data through the backend.
3. PostgreSQL stores the application's relational data.

## Frontend Architecture

| Layer | Technology |
| --- | --- |
| **Mobile application** | **React Native** |
| **UI framework** | **React Native** |
| **State management** | **Zustand** |
| **Navigation** | **React Navigation** |
| **Styling** | **Tailwind CSS** |

## Backend Architecture

| Layer | Technology |
| --- | --- |
| **Backend runtime** | **Node.js** |
| **API framework** | **Express** |
| **Database** | **PostgreSQL** |
| **ORM** | **Prisma** |
| **Authentication** | **Better-Auth** |

## Component Diagram

```mermaid
graph TD
    A[React Native App] -->|HTTPS Requests| B[Express API]
    B --> C[PostgreSQL Database]
    A -->|S3 Connection| D[S3 Bucket]
    B -->|S3 Connection| D
```
