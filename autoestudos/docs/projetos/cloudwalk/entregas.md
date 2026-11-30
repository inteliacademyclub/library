---
secao: entregas
sidebar_position: 2
sidebar_label: 'Entregas da turma'
title: 'Entregas da turma'
description: 'As entregas do case CloudWalk, com os repositórios originais, as demonstrações e um panorama das soluções.'
---

# Entregas da turma

Entregas do **Case CloudWalk**, realizado de 26 de outubro a 25 de novembro de 2026 em parceria entre o **Inteli Academy** e a **CloudWalk**. Dez participantes enviaram a entrega; nove repositórios públicos estão reunidos no repositório central.

- **Repositório central:** [inteliacademyclub/entregas-case-cloudwalk](https://github.com/inteliacademyclub/entregas-case-cloudwalk)

## Participantes

| Aluno | Repositório | Demonstração |
|---|---|---|
| Antônio Augusto Tavares Ribeiro André | [GitHub](https://github.com/antonioatra/case_CLOUDWALK) | [Google Drive](https://drive.google.com/drive/folders/1MWjXqdl2oK3mMbxukMsTUkCZkh5B9Gl5?usp=sharing) |
| Christian Vinicius Gandra dos Santos | [GitHub](https://github.com/ChristianGandra21/cloudwalk-helpdesk) | Não informada |
| Guilherme Holanda Marques | [GitHub](https://github.com/Gui0206/case-cloudwalk) | [YouTube](https://youtu.be/81wBnNjF_jw) |
| Igor da Silva Rodrigues | [GitHub](https://github.com/igor-rodriguess/Case_CloudWalk) | [Google Drive](https://drive.google.com/drive/folders/13w83T6TnxL7EcElW3AsNMdQ1aT3eCsNT?usp=drive_link) |
| Isaac Nicolas Alves da Silva | [GitHub](https://github.com/Isaacpk1/cloude_walk) | [Google Drive](https://drive.google.com/drive/folders/13b2PMGmJvYAtj8fWgqT9s8wfXGVDKNzA?usp=drive_link) |
| Leunam Sousa de Jesus | [GitHub](https://github.com/leeunam/case-CLOUDWALK-IA) | [YouTube](https://youtu.be/nnKIwE7T-Vk) |
| Lorena Cordeiro Kopke | [GitHub](https://github.com/lcordeirokopke/Cloudesk) | [YouTube](https://youtu.be/HTrd5D8ReQI) |
| Lucas Andrade Silva | [GitHub](https://github.com/Lucas-Andrade-Silva/caseCloudWalk) | [Google Drive](https://drive.google.com/drive/folders/1-tnSsN5Wku_WHWWdQjIAqU_JN-8R897a?usp=sharing) |
| Pedro Jorge Alves Soares | [GitHub](https://github.com/PedroJorgeSA/cirrus-helpdesk) | [Apresentação](https://claude.ai/artifact/YC6iPBFQe1KVrQziXQXaXF) |
| Pedro Siqueira | [GitHub](https://github.com/pesiqueiraa/cloudwalk_case) | Não informada |

O repositório de Pedro Jorge Soares estava privado ou indisponível na consolidação e não faz parte do repositório central.

## Panorama das soluções

Todas as entregas mantêm o desenho pedido pela CloudWalk (canais simulados, help desk, webhook, broker, Kafka e agente mock) e usam PostgreSQL. O que muda é a linguagem principal e onde cada pessoa colocou o diferencial.

| Aluno | Stack principal | Destaque |
|---|---|---|
| Antônio André | FastAPI, React, Redpanda | Marcas, equipes e regras versionadas; triagem e assistente de fila com LLM, sempre sob decisão humana |
| Christian Gandra | Django, Next.js, Redpanda | Experimento de escala com pico de referência calculado (~17 msg/s): 100% das mensagens com desfecho e p95 de até 177 ms a 50 msg/s; acima disso forma fila, sem perder mensagens |
| Guilherme Marques | Go, Redpanda | Laboratório de filas: testa uma mudança de roteamento contra casos fictícios antes de publicar; carga de 120 mil conversas em 5 minutos |
| Igor Rodrigues | FastAPI, Kafka | Confiabilidade: outbox transacional, deduplicação e *fencing* para que uma resposta atrasada do agente não atropele o humano |
| Isaac Silva | Rails 8, Sidekiq, Kafka | Webhooks no formato da Meta e do Gmail, auditoria só de inserção com `trace_id` e indicadores de SLA por fila |
| Leunam de Jesus | Rails, React, ponte Python | Classificação de categoria e prioridade com SetFit, com revisão humana quando a confiança é baixa |
| Lorena Kopke | Rails 8.1, Redpanda | Simulador dos três canais, testes de conformidade do agente e experimento de carga e falhas com observabilidade |
| Lucas Silva | Rails 8.1, React 19, Kafka | "Por que a IA decidiu" por ticket, modo incidente para casos repetidos e *dry-run* de regras |
| Pedro Siqueira | Python, Redpanda | Triagem com probabilidades calibradas e agente com LLM; nenhuma mensagem perdida com o agente fora do ar por 10 s no pico |

### O que a turma mostrou

- **Rails foi a escolha mais comum**, alinhada à stack de atendimento da CloudWalk; Python e Go aparecem onde o foco era o experimento ou o desempenho.
- **O volume não foi o gargalo.** Vários experimentos mostram que milhares de atendimentos por dia cabem com folga; o desafio real é garantir que nenhuma mensagem se perca, duplique ou saia de ordem diante de falhas e reentregas.
- **Regras versionadas** foram a resposta mais frequente ao requisito de filas editáveis pela operação, muitas vezes com prévia ou simulação antes de publicar.
- **IA na triagem, não só no atendimento.** Parte da turma usou modelos para classificar e priorizar, sempre com a decisão final em código ou nas mãos de um humano.
