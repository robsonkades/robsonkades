![Robson Kades · Arquiteto de software](./assets/banner.svg)

[LinkedIn](https://www.linkedin.com/in/robsonkades/) · [English](./README.md)

Sou o Robson, arquiteto de software na [Ambev Tech](https://github.com/ambevtech), no Brasil.
Desenvolvo sistemas distribuídos com **Java**, **Spring Boot** e **Kafka** na **AWS**.
Nos meus projetos de código aberto, meço como as decisões de implementação afetam o uso de memória
e a latência na JVM.

## Meus projetos em Java

### [UUIDv7](https://github.com/robsonkades/uuidv7) · Geração de IDs

Em um [teste com JMH e uma única thread][uuid-bench], gerar o UUID como string e copiar os bytes ASCII
para um buffer exigiu **112 bytes por ID**. Ao gravar os 36 bytes ASCII diretamente em um buffer
reutilizável, a alocação caiu para **quase zero**.

### [Fletch](https://github.com/robsonkades/fletch) · Do XML aos records Java

No XML de um pedido, o total vem antes dos itens. Com o [cursor do Fletch](https://github.com/robsonkades/fletch#quick-start),
você pode ler os itens primeiro e voltar ao total sem montar uma árvore DOM.

### [Chronel](https://github.com/robsonkades/chronel) · Agendador para Spring Boot

O Chronel coordena a execução de tarefas entre instâncias por meio de uma tabela SQL compartilhada.
Nos [testes de 60 segundos com cinco JVMs][chronel-bench], cada tarefa apenas incrementava um contador.
Os três testes chegaram a cerca de **75 mil tarefas por segundo**. O p95 do atraso até o início
da execução foi de **146 ms** no SQL Server, **359 ms** no MySQL e **561 ms** no PostgreSQL.

## Outras ferramentas

- [Spring Boot mTLS Client](https://github.com/robsonkades/spring-boot-starter-mtls-client) troca certificados de cliente sem reiniciar o serviço.
- [xmldsig](https://github.com/robsonkades/xmldsig/blob/master/README.pt-BR.md) assina notas fiscais eletrônicas e verifica a integridade dos elementos assinados no XML.
- [agent-skills](https://github.com/robsonkades/agent-skills) instala e gerencia versões de skills em agentes de programação como Claude Code e Codex.

[uuid-bench]: https://github.com/robsonkades/uuidv7/blob/854609fd43345a752d3e099660ff601083de2eab/docs/benchmarks.md#ascii-output-on-one-platform-thread
[chronel-bench]: https://github.com/robsonkades/chronel/blob/9488633b30b4286ec84de03a15458cc0d3184dd5/docs/pt-BR/benchmarks.md
