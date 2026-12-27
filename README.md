![Robson Kades · Software Architect](./assets/banner.svg)

[LinkedIn](https://www.linkedin.com/in/robsonkades/) · [Português (Brasil)](./README.pt-BR.md)

I'm Robson, a software architect at [Ambev Tech](https://github.com/ambevtech) in Brazil.
I design distributed systems with **Java**, **Spring Boot** and **Kafka** on **AWS**.
In my open source projects, I measure how design choices affect memory use and latency on the JVM.

## Inside my Java projects

### [UUIDv7](https://github.com/robsonkades/uuidv7) · Time-ordered IDs

In a [single-threaded JMH benchmark][uuid-bench], generating a UUID as a string and copying its ASCII
bytes into a buffer allocated **112 bytes per ID**. Writing the 36 ASCII bytes directly into a reusable
buffer brought allocation down to **nearly zero**.

### [Fletch](https://github.com/robsonkades/fletch) · XML to Java records

An XML order lists the total before the line items. [Fletch's cursor](https://github.com/robsonkades/fletch#quick-start)
lets you read the items first and come back to the total without building a DOM tree.

### [Chronel](https://github.com/robsonkades/chronel) · Spring Boot scheduler

Chronel coordinates workers through a shared SQL table. In [60-second tests with five JVMs][chronel-bench],
the workers completed about **75,000 jobs/s** per database. Each job only incremented a counter.
The p95 start delay was **146 ms** on SQL Server, **359 ms** on MySQL and **561 ms** on PostgreSQL.

## More tools

- [Spring Boot mTLS Client](https://github.com/robsonkades/spring-boot-starter-mtls-client) rotates client certificates without restarting the service.
- [xmldsig](https://github.com/robsonkades/xmldsig) signs Brazilian electronic invoices and verifies the integrity of signed XML elements.
- [agent-skills](https://github.com/robsonkades/agent-skills) installs and tracks skill versions for Claude Code, Codex and other coding agents.

[uuid-bench]: https://github.com/robsonkades/uuidv7/blob/854609fd43345a752d3e099660ff601083de2eab/docs/benchmarks.md#ascii-output-on-one-platform-thread
[chronel-bench]: https://github.com/robsonkades/chronel/blob/9488633b30b4286ec84de03a15458cc0d3184dd5/docs/en/benchmarks.md
