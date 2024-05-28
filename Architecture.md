# Architecture of Prognostika Project

- Last Modified: 2024-05-26
- Author: Phill Weston

## Table of Contents

- [Architecture of Prognostika Project](#architecture-of-prognostika-project)
  - [Table of Contents](#table-of-contents)
  - [Introduction](#introduction)
  - [Main Diagram](#main-diagram)
    - [Explanation of the Diagram](#explanation-of-the-diagram)
  - [User Registration Diagram](#user-registration-diagram)
  - [Training Service Diagram](#training-service-diagram)

## Introduction

The Prognostika project is a web-based application that predicts hard disk failures using SMART (Self-Monitoring, Analysis, and Reporting Technology) metrics. The architecture of the Prognostika project consists of multiple services that interact with each other to provide a seamless user experience. The main components of the architecture include the User Service, Cloud Server, Training Service, and Database. This document provides an overview of the architecture and the interactions between the components.

## Main Diagram

```mermaid
sequenceDiagram
    participant U as User Service
    participant S as Cloud Server
    participant T as Training Service
    participant D as Database

    U->>S: Start Authentication <br>GET /start-auth
    S-->>U: Request OAuth token
    S->>D: Check user in database
    D-->>S: Return user data
    U->>S: Send SMART data <br>POST /send-data
    S->>D: Log SMART data into database
    D-->>S: Confirmation
    S->>T: Infer model <br>POST /infer-model
    T->>D: Fetch SMART data
    D-->>T: Return SMART data
    note over T: Infer model
    T-->>S: Return infer result
    S-->>U: Return predicted result to user
```

### Explanation of the Diagram

- **User Service**: The Prognostika dashboard service that interacts with the user, written in Golang.
- **Cloud Server**: The cloud server that handle the user requests and responses, and log into database, written in Node.js.
- **Training Service**: The service that trains the model and returns the prediction, written in Python.
- **Database**: The database that stores the user data and SMART data, written in MySQL.

## User Registration Diagram

```mermaid
sequenceDiagram
    participant F as Frontend
    participant C as Cloud Server
    participant DB as Database

    F->>C: Request Registration Page <br>GET /register
    C-->>F: Provide Registration Form
    F->>C: Submit Registration Details <br>POST /register
    C->>DB: Store User Data
    DB-->>C: Data Stored Confirmation
    C->>F: Send Registration Code
```

## Training Service Diagram

```mermaid
sequenceDiagram
    participant D as Training Dashboard
    participant T as Training Service
    participant DB as Database

    D->>T: Start Training <br>Parameters: epochs, batch_size, etc.
    T->>DB: Fetch SMART Data
```