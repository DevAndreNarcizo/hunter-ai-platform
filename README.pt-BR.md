# HunterAI Platform

[English](README.md) | [Português](README.pt-BR.md)

Plataforma B2B de aquisição, qualificação e abordagem de leads, projetada como uma arquitetura SaaS evolutiva.

> Este repositório público é um estudo de caso de engenharia sanitizado. Configurações operacionais,
> dados de clientes e a implementação privada completa foram intencionalmente excluídos.

## Escopo do produto

- Captura e qualificação de leads
- Regras configuráveis de pontuação
- Geração assistida de mensagens
- Governança de abordagem e limitação anti-spam
- Dashboard inicial de CRM e landing page de conversão
- Organização de produtos e campanhas
- Rastreabilidade da origem e do consentimento dos leads

## Stack tecnológica

| Componente | Tecnologias |
|---|---|
| Web | Next.js, React, TypeScript |
| API | Node.js, TypeScript |
| Worker de qualificação | Python, FastAPI |
| Dados | PostgreSQL |
| Processamento assíncrono | Redis, arquitetura compatível com BullMQ |
| Infraestrutura | Docker Compose |

## Arquitetura

```mermaid
flowchart LR
    Landing["Landing Page Next.js"] --> API["API Node.js"]
    Dashboard["Dashboard CRM"] --> API
    API --> DB["PostgreSQL"]
    API --> Queue["Redis / Fila de tarefas"]
    Queue --> Worker["Worker Python / FastAPI"]
    Worker --> Scoring["Pontuação de leads"]
    Worker --> Messaging["Mensagens assistidas"]
```

## Limites de domínio

- **Leads:** identidade, origem, consentimento, status e qualificação
- **Produtos:** ofertas e propostas de valor utilizadas durante a qualificação
- **Abordagem:** canal, mensagem, limitação de envio e estado da entrega
- **Qualificação:** enriquecimento, pontuação determinística e geração assistida de texto

Esses limites permitem que o monólito modular inicial evolua para serviços independentes somente
quando a escala operacional justificar a complexidade adicional.

## Decisões de engenharia

- Contratos TypeScript compartilhados entre as camadas web e API
- Worker Python isolado para cargas de enriquecimento e qualificação
- Arquitetura orientada a filas para processamento repetível e sujeito a limites de taxa
- PostgreSQL como fonte da verdade e Redis para cargas transitórias
- Evolução multi-tenant gradual, evitando fragmentação prematura em serviços
- Registro explícito de consentimento e origem para apoiar privacidade e conformidade na abordagem
- Pontos de aprovação manual para comunicações externas sensíveis

## Roadmap de evolução

1. Captura de leads, pontuação e fluxo inicial de CRM
2. Filas persistentes, autenticação e métricas operacionais
3. Isolamento multi-tenant, cobrança e módulos de produto configuráveis
4. Observabilidade, fallback de provedores e escalabilidade baseada na carga

## O que este projeto demonstra

Este estudo de caso demonstra decomposição de sistemas, planejamento evolutivo de SaaS, fluxos
assíncronos, design de serviços poliglotas, decisões de produto orientadas à conformidade e
escalabilidade pragmática.

## Autor

André Narcizo — [GitHub](https://github.com/DevAndreNarcizo) ·
[LinkedIn](https://linkedin.com/in/andrenarcizo)
