# System Design Specifications

## Overview

The system uses a React Native mobile application backed by a Node.js and Express API, with PostgreSQL as its relational database.

## Technology Stack

| Layer | Technology |
| --- | --- |
| **Mobile application** | React Native |
| Backend runtime | Node.js |
| API framework | Express |
| Database | PostgreSQL |

## High-Level Architecture

1. The React Native application sends requests to the Express API over HTTPS.
2. The API validates requests, applies business logic, and accesses data through the backend.
3. PostgreSQL stores the application's relational data.
