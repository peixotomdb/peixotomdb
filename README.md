<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Luís Peixoto · Backend Software Engineer" width="100%">
</picture>

<p align="center">
  <a href="https://peixotomdb.com"><img alt="Website" src="https://img.shields.io/badge/peixotomdb.com-121212?style=for-the-badge&logo=safari&logoColor=white"></a>&nbsp;
  <a href="https://www.linkedin.com/in/peixotomdb"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-d9261c?style=for-the-badge&logo=linkedin&logoColor=white"></a>&nbsp;
  <a href="mailto:peixotomdb@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-121212?style=for-the-badge&logo=gmail&logoColor=white"></a>
</p>

---

Nearly four years and 30+ microservices built or owned, across mobility, sustainability and defence platforms.

- **Now** · lead engineer of a defence geospatial intelligence platform: 20 Kotlin and Spring Boot services, gRPC and Kafka, PostGIS and TimescaleDB, self-hosted and air-gapped.
- **Before** · most of a sustainability platform's backend, 10+ services, including its OAuth2/OIDC authorization server. Cached authentication in Redis: every request from **300 ms to 14 ms**.
- **Earlier** · an award-winning mobility platform of 25+ services over hundreds of millions of records. Became the go-to engineer when the lead developers left, and mentored the two who came next.

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://nexo.peixotomdb.com/landing/"><img src="assets/nexo-map.jpg" alt="Nexo" width="100%"></a>
      <h3><a href="https://nexo.peixotomdb.com/landing/">Nexo</a></h3>
      Portugal's public transport on one live map. 34 operators merged into one network and a RAPTOR router written from scratch: <b>3 ms median</b> per trip plan, <b>98.8 % optimal</b> against an oracle on 480 real trips.<br/>
      <sub><code>Go</code> <code>Svelte</code> <code>deck.gl</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://deadletter.peixotomdb.com"><img src="assets/deadletter-ui.png" alt="Dead Letter" width="100%"></a>
      <h3><a href="https://github.com/peixotomdb/DeadLetter">Dead Letter</a></h3>
      SMTP sink for local development. Catches outgoing mail so nothing ever leaves your machine. <b>4.7k+ Docker pulls.</b><br/>
      <sub><code>Go</code> <code>Docker</code> <code>Next.js</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://tools.peixotomdb.com"><img src="assets/tools-cover.jpg" alt="Tools" width="100%"></a>
      <h3><a href="https://tools.peixotomdb.com">Tools</a></h3>
      33 developer and design utilities that run entirely in the browser. JSON, SQL, CSS, JWT, QR, and friends.<br/>
      <sub><code>Next.js</code> <code>TypeScript</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/peixotomdb/Pulse"><img src="assets/pulse-ui.png" alt="Pulse" width="100%"></a>
      <h3><a href="https://github.com/peixotomdb/Pulse">Pulse</a></h3>
      macOS menu bar system monitor. A quick snapshot of the machine, no dashboards, no noise.<br/>
      <sub><code>Tauri</code> <code>Rust</code> <code>React</code></sub>
    </td>
  </tr>
</table>

## Stack

| | |
|:--|:--|
| **Languages** | Java 21 · Kotlin · SQL · TypeScript · Go |
| **Backend** | Spring Boot · Spring Security · Spring Cloud · JPA/Hibernate · REST · gRPC · OpenAPI |
| **Security** | OAuth2/OIDC · JWT/JWKS · Keycloak · RBAC · mandatory access control |
| **Data & messaging** | PostgreSQL · PostGIS · TimescaleDB · MongoDB · Redis · Apache Kafka · RabbitMQ · MQTT |
| **Infrastructure** | Docker · Docker Compose · ArgoCD · GitLab CI/CD · GCP · Grafana · Prometheus · SonarQube |

## How I work

Security and authentication done properly, not bolted on. Event pipelines that stay up.
Databases at hundreds of millions of rows. Claude Code as a pair: the architecture, the tests
and the benchmarks are mine to defend.

<p align="center"><sub><a href="https://peixotomdb.com/cv">CV</a></sub></p>
