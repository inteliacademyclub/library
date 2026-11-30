---
secao: tapi
sidebar_position: 1
sidebar_label: 'Termo de abertura'
title: 'Case CloudWalk: Help Desk Integrado a Agentes de IA'
description: 'O case de novembro com a CloudWalk: construir um help desk próprio, AI first, multi-marca e multi-equipe, em que o agente de IA atende pela mesma estrutura de webhooks, broker e Kafka usada hoje.'
---

# Case CloudWalk: Help Desk Integrado a Agentes de IA

## O negócio da CloudWalk

A CloudWalk é uma fintech brasileira fundada em 2013 que atende micro e pequenos empreendedores. Ela opera, entre outras, duas marcas sobre a mesma base de pagamentos e IA:

- **InfinitePay (Brasil):** maquininha, Pix, link de pagamento, conta digital, cartão, crédito e investimentos (CDB). Lançada em 2019 com taxas bem abaixo das do mercado e repasse rápido, chegou a cerca de 6,3 milhões de clientes no início de 2026, depois de dobrar a base em um ano.
- **JIM (Estados Unidos e dentro do app da InfinitePay):** um agente de IA que trabalha para o empreendedor. Ajusta preços, monta campanhas, revisa contratos, cria sites e resolve pagamentos recusados.

A principal receita vem da taxa cobrada sobre cada transação de cartão (MDR), com crédito, conta e investimentos como produtos adjacentes. Em 2025 a empresa faturou R$ 5,44 bilhões (alta de 104%) com lucro líquido de R$ 602 milhões, e no começo de 2026 passou de US$ 1,7 bilhão de receita anualizada.

O que torna o caso relevante para este case é o modelo operacional. A CloudWalk se descreve como **AI first**: tem cerca de 720 pessoas, perto de R$ 10 milhões de receita por funcionário, e usa agentes de IA em crédito, fraude, onboarding e **atendimento**. O agente de atendimento da InfinitePay resolve sozinho mais de 90% das interações com clientes, e a InfinitePay apareceu pela terceira vez seguida, no início de 2026, como a instituição com menos reclamações por cliente entre as 15 maiores do ranking do Banco Central.

Em outras palavras: o atendimento é um dos lugares onde a estratégia de IA da empresa aparece para o cliente, e a qualidade dele é uma vantagem competitiva medida publicamente.

### Onde o help desk entra

| Peça | Papel na operação |
|---|---|
| Lojista | Abre a solicitação por chat no app, WhatsApp ou e-mail, em marcas diferentes |
| Help desk | Recebe as mensagens, organiza filas, distribui e guarda o histórico |
| Broker + Kafka | Consome do help desk por webhook e entrega ao agente por um tópico; as respostas voltam pelo caminho inverso |
| Agente de IA | Interpreta, consulta sistemas internos por *tools* e decide responder, agir ou escalar |
| Analista humano | Recebe as escalas e resolve os casos complexos |

Com o agente resolvendo a maior parte dos casos, o help desk deixa de ser só a ferramenta do analista e vira **a infraestrutura por onde passa todo o atendimento**. Hoje essa peça é de terceiros: lenta, com defeitos recorrentes e sem prioridade para as funcionalidades que a CloudWalk pede. A empresa não consegue adaptá-la à sua estrutura multi-marca e multi-equipe.

### Por que construir em vez de comprar

- **Controle do gargalo.** Se 90% do atendimento passa pelo agente, latência e falhas do help desk viram latência e falhas para o cliente.
- **Multi-marca de verdade.** InfinitePay e JIM têm produtos, idiomas e equipes diferentes; uma fila única não serve.
- **Configuração pela operação.** Mudar o roteamento não pode depender de um time de desenvolvimento nem do roadmap de um fornecedor.
- **Auditoria.** Em serviços financeiros, cada decisão de atendimento e de escalação precisa ser rastreável.

## Objetivo

Desenvolver uma plataforma de help desk própria, **AI first, multi-equipe e multi-marca**, escalável para o volume da operação: milhares de atendimentos novos por dia, com picos sazonais, para milhões de clientes.

:::tip[Pergunta norteadora]
Como construir uma plataforma de help desk própria, AI first, multi-equipe e multi-marca, que integre agentes de IA como atendentes de ponta a ponta, distribua os casos em filas configuráveis e escale para o volume da operação com priorização e handoff humano adequados?
:::

## Escopo

### Perfis atendidos

| Perfil | O que faz |
|---|---|
| Cliente final (lojista) | Abre a solicitação por chat, WhatsApp ou e-mail |
| Agente de IA | Atende como um usuário da plataforma: recebe, consulta, responde e escala |
| Analista humano | Recebe as escalas e confirma ou apoia os casos complexos |

### O que a plataforma precisa ter

- Recebimento de solicitações de **múltiplos canais** (chat, WhatsApp e e-mail simulados).
- **Múltiplas filas** configuráveis e editáveis pela operação, por marca, equipe, categoria ou prioridade.
- Interface de conversa entre cliente e atendente (agente de IA ou analista).
- **Painel do analista** com fila de escalas, contexto e histórico do atendimento.
- Integração com o atendente por **webhooks e broker**, em estrutura semelhante à atual.
- Triagem, priorização e distribuição entre agente de IA e analistas humanos.
- **Handoff** com resumo e contexto, preservando o histórico da conversa.
- Rastreabilidade e **auditoria** das decisões de atendimento e de escalação.
- Memória e contexto entre interações.

A operação padrão é o atendente simulado como primeiro nível e o analista humano entrando por escalação. Outros desenhos, como copiloto do analista ou fluxos autônomos restritos, valem se forem justificados.

### Recursos e restrições

A CloudWalk forneceu apenas um desenho da arquitetura atual (help desk, broker e agente). Nenhum sistema interno, API ou dado real foi disponibilizado. Cada participante desenhou a própria arquitetura, simulou o agente e os canais e gerou dados sintéticos, em conformidade com a LGPD.

### Fora do escopo

- O desenvolvimento do agente de IA real.
- Dados reais de clientes e integrações com sistemas de produção.
- Apps móveis.

## Arquitetura de referência

1. **Solicitação do cliente** por chat, WhatsApp ou e-mail.
2. **Plataforma de help desk:** multi-filas, triagem e priorização.
3. **Webhooks e broker:** mensageria entre a plataforma e o atendente.
4. **Agente de IA simulado (mock):** responde, orienta, executa ou escala.
5. **Handoff para o analista humano**, quando aplicável.
6. **Trace e resultados do experimento.**

O desenho é indicativo. Variações são bem-vindas, desde que seja possível acompanhar cada mensagem, decisão e escalação por logs, histórico e auditoria.

### Tecnologias sugeridas

Não há stack obrigatória. A CloudWalk roda boa parte dos serviços de atendimento em Ruby, então Rails era uma escolha natural; Python e Rust também se aplicam.

| Componente | Sugestões |
|---|---|
| Aplicação principal | Ruby on Rails, Python (Django ou FastAPI) ou Rust |
| Persistência | PostgreSQL |
| Mensageria | Kafka, Redpanda ou RabbitMQ |
| Processamento assíncrono | Sidekiq, Celery ou equivalente |
| Interface | React, Next.js ou equivalente |
| Empacotamento | Docker |
| Testes | RSpec, pytest ou equivalente |
| Análise do experimento | pandas e Plotly |

## Entregáveis

1. **Plataforma de help desk funcional** com o atendente de IA simulado integrado por webhooks e broker.
2. **Experimento técnico** com hipótese, método justificado e análise de limitações: carga e escalabilidade, distribuição das filas ou fluxo de handoff.
3. **README** com problema e recorte, arquitetura, instalação e execução, modelos e configurações, metodologia experimental, resultados, limitações e possibilidades de evolução.
4. **Vídeo de até 5 minutos** mostrando as funcionalidades desenvolvidas.

## Critérios de avaliação

- Aderência da arquitetura ao desenho fornecido e coerência das escolhas próprias.
- Filas múltiplas de fato configuráveis e editáveis pela operação.
- Robustez da integração entre plataforma, webhooks, broker e atendente, inclusive diante de falhas, reentregas e picos.
- Handoff para o analista humano preservando resumo e contexto.
- Evidências de escalabilidade frente ao volume de referência.
- Clareza do experimento e honestidade na análise de limitações.
- Reprodutibilidade, documentação e qualidade da demonstração.

## Materiais recomendados

- [Chatwoot](https://www.chatwoot.com): plataforma open source de atendimento multi-canal e multi-inbox.
- [Zammad](https://zammad.org): help desk open source com chat, e-mail e canais externos.
- [Apache Kafka: quickstart](https://kafka.apache.org/quickstart).
- [Sidekiq](https://github.com/sidekiq/sidekiq): jobs em background no Ruby.
- [O que são webhooks (Zapier)](https://zapier.com/blog/what-are-webhooks/).
- [AWS Builders' Library: isolamento entre inquilinos em SaaS](https://aws.amazon.com/builders-library/saas-tenant-isolation-strategies/).
- [Kamal](https://kamal-deploy.org): deploy self-hosted.
- [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents).
- [Model Context Protocol](https://modelcontextprotocol.io).
- [PostgreSQL: documentação oficial](https://www.postgresql.org/docs/).

## Fontes sobre o negócio

- [CloudWalk: resultados de 2025 (InfinitePay Newsroom)](https://www.infinitepay.io/newsroom/cloudwalk-alcanca-r-7-16-bilhoes-em-receita-anualizada-e-r-10-milhoes-de-receita-por-funcionario-em-2025)
- [CloudWalk lucra R$ 1,5 bilhão e dobra receita líquida (InfoMoney)](https://www.infomoney.com.br/business/cloudwalk-lucra-r-15-bilhao-e-dobra-receita-liquida-com-infraestrutura-de-ia/)
- [InfinitePay e o ranking de reclamações do Banco Central](https://www.infinitepay.io/newsroom/infinitepay-da-cloudwalk-se-consolida-como-a-instituicao-financeira-com-o-melhor-desempenho-em-ranking-do-bc)
- [CW Academy e o atendimento sem intervenção humana](https://www.infinitepay.io/newsroom/cloudwalk-lanca-cw-academy-plataforma-gratuita-com-aulas-sobre-inteligencia-artificial-automacao-e-criacao-de-agentes)
- [CloudWalk: perfil da empresa (Sacra)](https://sacra.com/c/cloudwalk/)

## Referência

O repositório central reúne as entregas e os links das demonstrações da turma: [inteliacademyclub/entregas-case-cloudwalk](https://github.com/inteliacademyclub/entregas-case-cloudwalk).
