<div align="center">

# Hi, I’m *Sakshi.* I build backend systems.

**Sakshi Kripalani · Backend Software Engineer · Java and Go · Mumbai**

[![Portfolio](https://img.shields.io/badge/Portfolio-7259c4?style=for-the-badge)](https://sakshikripalanii.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-eee8ff?style=for-the-badge)](https://www.linkedin.com/in/sakshi-kripalani-26a228214)
[![Blog](https://img.shields.io/badge/Blog-ffdccd?style=for-the-badge)](https://code-and-compliance.hashnode.dev)
[![Email](https://img.shields.io/badge/Email-cdeee1?style=for-the-badge)](mailto:sakshikripalani@gmail.com)

</div>

---

## 👋 About

I write backend services in Java/Spring Boot and Go. Right now that means a consent platform for India’s DPDP Act, where a change of consent has to reach every system that depends on it.

I like problems where correctness and performance both matter: concurrent webhook delivery with timeouts, bounded parallel exports and idempotent event processing.

## 💼 Experience

**Software Developer · Repute Network** (Jul 2025 – Present)
- REST APIs in Go (Echo, GORM) for consent data, with filtering, sorting and pagination
- Concurrent webhook delivery with a 10s timeout, so one slow recipient doesn’t hold up the rest
- Spring Boot batch import and export with bounded parallelism and clear errors
- Password authentication in front of email-code login, with lockout and rate limiting
- Docker, Jenkins and Kubernetes deployments, and production support

**Software Developer · BITCOLLAGE** (Apr 2025 – Jul 2025)
- Excel batch import in Spring Boot that cut a manual process from about 1 hour to about 10 minutes

> My work at Repute Network lives in private repositories, so the projects below are personal ones.

## 🚀 Projects

### [Statement Insights](https://github.com/sakshikripalanii/statement-assistant)
Upload a CSV or PDF bank statement and ask about your spending in plain English. Card and account numbers are masked, and all figures are calculated in code.

```mermaid
flowchart LR
  Q[Question] --> M["Gemini or keyword rules<br>pick a function"] --> A[Analytics code does the maths] --> R[Answer]
```
`Next.js` `TypeScript` `Gemini API` `PostgreSQL` `Docker` `Vitest`

### [Event-Driven Order & Payment System](https://github.com/sakshikripalanii/kafka-order-payment-demo)
Two Spring Boot services talking over Kafka, built to cope with duplicate messages and failures.

```mermaid
flowchart LR
  O[Order Service] -->|publish after commit| K[(Kafka)] --> P[Payment Service<br>idempotent consumer]
  P -->|after retries fail| D[Dead-letter topic]
```
`Java` `Spring Boot` `Kafka` `JUnit` `Mockito`

### [AI Travel Planner](https://github.com/sakshikripalanii/AI-Travel-Planner)
Turns a destination, trip length, budget style and interests into a mapped, day-by-day itinerary.

`Next.js` `React` `Gemini API` `Google Maps`

## ✍️ Writing: Code & Compliance

- [Building a Consent Manager under India’s DPDP Rules](https://code-and-compliance.hashnode.dev/building-consent-manager-dpdp-developers-guide)
- [Designing an Append-Only Consent Ledger in Go](https://code-and-compliance.hashnode.dev/designing-an-append-only-consent-ledger-in-go)
- [Content Blindness: Routing Personal Data You Cannot Read](https://code-and-compliance.hashnode.dev/content-blindness-dpdp-consent-manager-encryption)
- [Consent APIs: Request, Approve, Withdraw (and the Routed Flow)](https://code-and-compliance.hashnode.dev/consent-apis-idempotency-state-machine-outbox)
- [Breach Response and Audit Logging for Consent Platforms](https://code-and-compliance.hashnode.dev/breach-response-audit-logging-consent-platforms)

## 🛠️ Skills

| Area | Tools |
|---|---|
| Languages | Java, Go, TypeScript, Python, SQL |
| Backend | Spring Boot, Spring MVC, Echo, GORM, Kafka |
| Frontend | Next.js, React, Vite |
| Data | PostgreSQL, MySQL, SQL Server |
| Cloud and DevOps | AWS, Azure, Docker, Kubernetes, Jenkins, Grafana |
| Testing | JUnit, Mockito, Vitest, Postman |

## 🎓 Education

- **MSc Computer Science**, Queen Mary University of London (2023 – 2024), Merit
- **BSc Information Technology**, Mumbai University (2020 – 2023), CGPA 9.52/10

---

<div align="center">

Open to backend roles (Java, Spring Boot, Go) in Mumbai and Bengaluru, and to relocating to Dubai or London (visa sponsorship required).

</div>
