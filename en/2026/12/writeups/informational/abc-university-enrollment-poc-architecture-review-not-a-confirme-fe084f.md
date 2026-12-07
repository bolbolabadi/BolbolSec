# ABC University Enrollment POC: Architecture Review, Not a Confirmed Exploit

![ABC University Enrollment POC: Architecture Review, Not a Confirmed Exploit](abc-university-enrollment-poc-architecture-review-not-a-confirme-fe084f.png)

## Executive summary

A repository-style page indexed under the title “abc-university-enrollment-poc exploit” presents the **ABC University — Enrollment & Student Records Integration System**, a course project for **INTE 301 – Systems Integration and Architecture 1**. The material describes a containerized microservices platform with identity, student records, enrollment, payment status, notification, messaging, observability, mock payment, email, and fault-injection services.

Despite the source label, the supplied content does not establish a software vulnerability or security incident. There is no CVE identifier, affected upstream product, vulnerable version, exploit payload, failed security boundary, or evidence of exploitation. The listed test cases focus on event delivery, load handling, failover, compensating transactions, rate limiting, and role-based access control.

The most apparent risk is operational: several seeded accounts share the password `password123`, including the `admin1` IT Administrator account. This matters only if such accounts remain valid in an environment reachable by untrusted users. The architecture also creates a broad sensitive-data surface spanning student records, enrollment data, payment-status information, identity data, event streams, and observability systems, but the context does not demonstrate that any of these surfaces can be accessed improperly.

## What the project contains

The POC uses a service-oriented, event-driven architecture. Its principal components are:

- **Kong API Gateway** on port `8000`
- **Identity & Access Service** on `3001`, backed by PostgreSQL
- **Student Records Service** on `3002`, backed by PostgreSQL
- **Course & Section Service** on `3003`, implemented in Go and backed by PostgreSQL
- **Enrollment Processing Service** on `3004`, backed by PostgreSQL and Redis
- **Payment Status Service** on `3005`, implemented in Go and backed by PostgreSQL
- **Notification Service** on `3006`, using an in-memory store and dead-letter queue
- **Kafka/Redpanda** message broker on `9092`
- Mock payment, email, and **Shopify Toxiproxy** services on `4001-4003`
- **Prometheus**, **Grafana**, and **Jaeger** observability components on `9090`, `3000`, and `16686`

The implementation mixes Node.js/TypeScript and Go services, with PostgreSQL for relational persistence, Redis for enrollment processing, and event-driven messaging for workflows such as enrollment and payment-status changes.

## Security claims are not exploit evidence

The project describes several security-related controls and tests:

- **RBAC** is intended to enforce role-based permissions.
- **Kong rate limiting** is intended to control request volume.
- Unauthorized requests are reportedly rejected.
- The enrollment saga includes compensating rollback behavior.
- Toxiproxy and chaos-test manifests are used to simulate failures.

These features show architectural intent, but the supplied material does not prove that the controls work correctly. It provides no complete endpoint inventory, token format, authorization policy, request trace, or proof that a student, staff member, or unauthenticated caller can cross an intended boundary.

In particular, the context does not establish the presence of:

- Authentication or authorization bypasses
- Horizontal or vertical privilege escalation
- Cross-student record access
- Injection vulnerabilities
- Token replay or session fixation issues
- Race conditions in enrollment workflows
- Gateway-to-service identity spoofing
- Rate-limit bypasses
- Remote code execution or service disruption

The referenced `enrollment.status.changed` and `payment.status.updated` events demonstrate event-driven testing, not malicious event publication or subscription.

## Seeded credentials are the clearest visible concern

The quick-start documentation publishes six seeded identities:

| Username | Password | Role |
|---|---|---|
| `student1` | `password123` | `Student` |
| `student2` | `password123` | `Student` |
| `registrar1` | `password123` | `Registrar Staff` |
| `academic1` | `password123` | `Academic Staff` |
| `accounting1` | `password123` | `Accounting Staff` |
| `admin1` | `password123` | `IT Administrator` |

Predictable credentials are acceptable only in a controlled demonstration when they cannot affect real data and cannot reach production systems. If an externally reachable deployment retained these accounts, an attacker would not need to exploit a subtle flaw; ordinary authentication could provide access to whatever the associated role permits.

The risk is especially relevant for `admin1`, because administrative privileges can amplify the consequences of subsequent misconfiguration. The context does not establish whether the account has access to secrets, infrastructure management, user administration, or sensitive records, so no specific impact can be assigned.

## Exposure of internal services would increase impact

The platform assigns direct ports to identity, student records, enrollment, payment, notifications, databases, messaging, observability, and fault-injection tooling. If those interfaces were exposed directly rather than confined behind **Kong**, an attacker could bypass gateway controls or interact with internal services under different assumptions.

Potential consequences include unauthorized reads of academic or identity records, manipulation of enrollment or payment-status workflows, exposure of operational telemetry, and disruption caused by intentionally disruptive components. These are architecture-dependent exposure risks, not confirmed weaknesses in the implementation.

The **Student Records Service**, **Identity & Access Service**, and **Enrollment Processing Service** appear to be the most data-sensitive components. The source does not reveal their actual schemas, encryption controls, retention settings, or audit coverage, so the presence and sensitivity of specific personal information cannot be confirmed.

## Event integrity and transactional consistency remain untested questions

The POC addresses compensating rollback for the enrollment saga, which is a sound architectural pattern for distributed workflows. The supplied test material, however, does not explain how the system behaves under duplicate deliveries, delayed responses, concurrent requests, retries, or partial downstream failures.

Those conditions can create inconsistent states even when the services contain no conventional memory-corruption or injection flaw. Examples include enrollment records showing a status that conflicts with the corresponding payment state, or repeated events producing duplicate side effects. No such defect is demonstrated in the context, but these are relevant assurance-test areas for an enrollment system.

## Version risk cannot be assessed

The source names **Kong**, **PostgreSQL**, **Redis**, **Kafka**, **Redpanda**, **Node.js**, **TypeScript**, **Go**, **Shopify Toxiproxy**, **Prometheus**, **Grafana**, and **Jaeger**, but it does not provide their specific versions. Therefore:

- Affected product: not established
- Affected versions: not established
- Fixed versions: not established
- Vulnerability class: not established
- CVE: none provided

A component-level advisory review is not possible until the deployed versions and configuration are inventoried.

## Overall assessment

The available intelligence is best treated as an educational integration-platform POC with a **informational** security risk rating. The word “exploit” in the indexed title does not overcome the absence of exploit code or a demonstrated vulnerability. The source’s own risk assessment assigns a technical score of 0/100 because no vulnerability records are linked.

The project may still be useful as an architectural artifact. Its documentation illustrates how a university workflow can be distributed across domain services, how Kong can mediate API traffic, how Kafka/Redpanda can coordinate state changes, and how observability and fault injection can support resilience testing. Its principal weakness from a public-indexing perspective is that sensitive design details and test credentials may be exposed without context about the deployment boundary.

[Full story](http://127.0.0.1:8090/en/writeup.php?slug=abc-university-enrollment-poc-architecture-review-not-a-confirme-fe084f)

#ApplicationSecurity #MicroservicesSecurity #RBAC #CyberSecurity #SoftwareSupplyChain