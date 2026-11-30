# Project Enterprise/NCC-1701-D

## Exercise Brief

The objective of this exercise is to design the computing, information, and control systems of the USS Enterprise NCC-1701-D from the Star Trek universe, using technologies, infrastructure, and software tools available today.

For the purpose of this exercise, the entire AWS cloud will be available as the starship's computing infrastructure. We will treat the Enterprise as a complex, autonomous, distributed system composed of numerous interconnected subsystems operating concurrently.

The system will be responsible for managing all operational aspects of the starship, including propulsion, energy, navigation, sensors, communications, environmental control, life support, maintenance, security, scientific research, and crew command interfaces.

These systems must process massive volumes of real-time data and telemetry, make autonomous decisions, detect anomalies, handle failures, manage shared resources, and allow human intervention at any time.

The primary challenge is addressing the engineering complexity of a mission-critical and life-critical system while ensuring scalability, availability, resilience, data consistency, responsiveness, security, and disaster recovery.

The exercise is not intended to reproduce the fictional physics of the starship, but rather to design the software systems required to operate it, assuming that the underlying physical systems exist and provide communication, control, and telemetry interfaces.

<img alt="star-trek-schematics-enterprise-d" src="https://github.com/user-attachments/assets/61aa0105-3cff-43b1-b814-a4df8922f649" />

## Architecture Deliverables

The exercise will produce the following architectural artifacts:

- **High-Level Architecture** — A system-wide architectural blueprint, including major components, boundaries, dependencies, and interactions.
- **Subsystem Architecture** — Identification and decomposition of the starship's operational domains, responsibilities, and service boundaries.
- **Infrastructure Architecture** — AWS service selection, compute, networking, storage, deployment topology, and infrastructure isolation.
- **Communication Architecture** — Synchronous and asynchronous communication patterns, event streaming, messaging, and inter-service contracts.
- **Data Architecture** — Telemetry ingestion, stream processing, data ownership, persistence, retention, and historical analysis.
- **Command and Control Architecture** — Autonomous decision-making, command execution, prioritization, safety mechanisms, and manual overrides.
- **Resilience and Safety Architecture** — Redundancy, fault isolation, failover, graceful degradation, emergency operation, and disaster recovery.
- **Security Architecture** — Identity management, authorization, trust boundaries, network segmentation, and auditing.
- **Observability Architecture** — Metrics, logging, distributed tracing, anomaly detection, and system-wide operational visibility.
- **Capacity and Performance Model** — Explicit assumptions regarding sensor volumes, event throughput, storage requirements, computational resources, and latency constraints.
- **Architecture Decision Records (ADRs)** — Documentation of significant architectural decisions, alternatives, assumptions, and trade-offs.
- **Architecture Diagrams** — System context, component, deployment, data flow, and sequence diagrams illustrating normal and emergency operational scenarios.

All architectural decisions must be grounded in existing technologies and realistic engineering constraints. Where today's technologies cannot satisfy a requirement, the limitation must be explicitly documented rather than resolved through fictional capabilities.

Ultimately, the Enterprise will serve as an engineering thought experiment for exploring the capabilities and boundaries of modern software architecture in a highly distributed, autonomous, and mission-critical environment.

## Exercise Brief — Limited Scope

The objective of this exercise is to design a simplified version of the computing and control systems of the USS Enterprise NCC-1701-D, using modern software technologies and AWS infrastructure.

The exercise will focus on four core operational subsystems:

- **Sensor Management** — collecting and processing continuous telemetry from distributed sensors.
- **Energy Management** — monitoring energy production, consumption, and allocation between subsystems.
- **Environmental Control** — monitoring and maintaining temperature, atmospheric conditions, and life support.
- **Command and Control** — providing a centralized interface for monitoring, issuing commands, and overriding automated decisions.

The Enterprise will be treated as a distributed, event-driven system capable of autonomous operation, real-time data processing, anomaly detection, and manual intervention.

The primary engineering challenges are inter-service communication, event processing, state management, fault tolerance, scalability, and observability.

All physical systems and sensors will be simulated, allowing the exercise to focus exclusively on software architecture and distributed system design.

### Credits

[Enterprise image taken from](https://pixeldreams.vn/sandbox/star-trek-schematics/)

