# Week 11 - Eureka Server (Spring Cloud Microservices)

## Overview
This project is part of my Week 11 learning in a Spring Boot Microservices architecture.  
It implements a **Spring Cloud Netflix Eureka Server**, which acts as a **Service Registry** for managing and discovering microservices dynamically.

---

## Architecture Role
Eureka Server acts as the **central registry** where microservices (like User Service, Order Service, etc.) register themselves and discover other services.

---

## Features
- Spring Boot-based Eureka Server
- Service Registry & Discovery mechanism
- Prevents self-registration (server does not register itself)
- Ready for microservices integration
- Lightweight and scalable configuration

---

## Tech Stack
- Java 17+
- Spring Boot
- Spring Cloud Netflix Eureka Server
- Maven

---

## Configuration

### application.yml
```yaml
server:
  port: 8761

eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
