# ADR-01: Decision to Use a Laravel-Based Monolithic Architecture

## Status  
Accepted

## Date  
01.12.2025

## Context  
The Complaint Management System (CMS) requires a backend architecture capable of supporting multiple user roles, secure authentication, role-based access control, complaint lifecycle management, and future integration with external services. The system is being developed within strict academic time constraints and does not require full enterprise-level scalability, but must deliver a working proof of concept demonstrating functionality across different actors (consumer, agent, support, manager, admin).  
To support these requirements, a decision had to be made regarding the backend framework and architectural style.

## Decision  
The development team has chosen to implement the CMS backend using Laravel (PHP) in a monolithic architecture. Laravel provides extensive built-in features such as authentication scaffolding, routing, request validation, middleware, security protections, and an ORM (Eloquent), all of which significantly reduce development time.  
The monolithic approach was selected over a microservices architecture due to the smaller project scope, reduced operational complexity, and the need to deliver functionality efficiently within the academic timeframe.

## Rationale  
- Laravel provides out-of-the-box authentication and security, including password hashing, CSRF protection, and input validation.
- The framework’s Eloquent ORM simplifies database operations and aligns well with the CMS data model.
- A monolithic architecture accelerates development and is the simplest approach for building and deploying a proof of concept.
- Microservices introduce unnecessary complexity (service orchestration, networking, containerisation) that is unsuitable for a university assignment with limited development time.
- Laravel has extensive documentation and a strong community, supporting rapid problem-solving and learning.

## Consequences  
### Positive  
- Faster development, easier debugging, and simpler deployment.
- Strong built-in security measures reduce risk and implementation effort.
- Clear structure for routes, controllers, models, and middleware improves maintainability.
- Straightforward to extend with APIs or modular components in future versions.

### Negative  
- Monolithic systems can become harder to scale when expanded significantly.
- Tight coupling may require refactoring if the system evolves into a distributed architecture.
- Large enterprise organisations would eventually require migration to modular or service-based architecture.

## Summary  
Laravel's monolithic architecture provides the best balance of speed, maintainability, and built-in security for delivering a working CMS proof of concept within the required timeline.

