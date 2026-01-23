# Lab 2 – Cloud Deployment Models (IaaS vs PaaS)

## Application Overview
The application consists of:
- A frontend written in React
- A backend API written in Flask
- A PostgreSQL database

---

## Question 1: Deploying the Application Using IaaS

### IaaS Architecture Diagram

```
Users
|
v
Internet / DNS
|
v
Load Balancer
|
v
Virtual Machine (React Frontend)
|
v
Virtual Machine (Flask Backend)
|
v
Virtual Machine (PostgreSQL Database)
```

### Description

In an Infrastructure as a Service (IaaS) deployment, the application is hosted on cloud-based virtual machines. The React frontend runs on its own virtual machine and serves the user interface. The Flask backend runs on a separate virtual machine and processes API requests. PostgreSQL is installed and managed on another virtual machine.

A cloud load balancer distributes incoming traffic to the frontend and backend servers. The cloud provider manages the physical hardware, while the application owner is responsible for managing the operating system, software installation, security updates, scaling, and database maintenance.

---

## Question 2: Deploying the Application Using PaaS

### PaaS Architecture Diagram

```
Users
|
v
Managed Frontend Hosting (React)
|
v
Managed Application Service (Flask API)
|
v
Managed Database Service (PostgreSQL)
```


### Description

In a Platform as a Service (PaaS) deployment, the cloud provider manages the underlying infrastructure, operating system, and runtime environment. The React frontend is deployed to a managed frontend hosting service. The Flask backend is deployed to a managed application service that automatically handles scaling and availability. PostgreSQL is provided as a fully managed database service.

The cloud platform handles system updates, monitoring, security patches, and backups automatically. This allows developers to focus on writing and deploying application code rather than managing servers.

---

## Comparison Summary

IaaS provides greater control over infrastructure but requires more management effort. PaaS simplifies deployment by abstracting infrastructure responsibilities and reducing operational overhead.
