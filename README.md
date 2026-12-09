<!--
README-high-level.md — para Art-rh/Art-rh (renomear para README.md no PR).
Arquivos necessários no repo: assets/banner-light.svg e assets/banner-dark.svg
(gerados por build_banner.py).
Regras deste texto: nenhum cliente, slug de repo privado ou URL interna;
nenhuma métrica numérica (os números, quando existirem, ficam no portfólio).
-->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img src="./assets/banner-light.svg" width="100%" alt="Arthur Rangel — engenharia de software, backend, full-stack e agentes de IA em produção.">
  </picture>
</p>

Projeto e opero sistemas em que IA, integrações e dados trabalham dentro da operação de uma empresa: atendem, agendam, consultam, registram e passam para uma pessoa quando precisam. O foco é o que sustenta isso em produção: contratos, filas, isolamento, observabilidade e recuperação de falhas.

[Portfólio](https://arthurrangelh.com.br) · [LinkedIn](https://www.linkedin.com/in/arthur-rangelr) · [contato@arthurrangelh.com.br](mailto:contato@arthurrangelh.com.br)

---

## Arquitetura e impacto

Sistemas em produção e em desenvolvimento, descritos sem identificar quem os contratou. O código desses projetos é privado.

### 1. Atendimento autônomo com agendamento e handoff humano

**Contexto.** Operação de saúde com alto volume de mensagens, atendimento fora do horário comercial e um sistema de gestão que precisa continuar sendo a fonte da verdade.

**Arquitetura e decisões**
- Agente modelado como grafo (LangGraph): sessão, roteador, loop de *function-calling*, handoff e fallback seguro como nós explícitos, cada um testável isoladamente.
- Entrada por webhook com assinatura verificada (HMAC), processamento assíncrono em fila (Celery) e consumidores idempotentes. Um job de recuperação reprocessa mensagens perdidas.
- Camadas de proteção antes e depois do LLM: bloqueio pré-modelo, detecção de injection, validador anti-alucinação, *LLM judge* de aderência aos fatos, filtro de URLs e redação de PII nos logs.
- RAG híbrido sobre a base de conhecimento, provedor de LLM com fallback e *circuit breaker* nas integrações externas.
- Handoff para atendente com o histórico e uma nota privada de contexto: a pessoa assume sem pedir nada de novo ao cliente.
- Suíte de *evals* e tracing de cada chamada (Langfuse) para mudar prompt ou modelo com evidência. Trilha de auditoria append-only para LGPD.

**Impacto operacional.** A equipe deixa de ser a única porta de entrada: o atendimento passa a funcionar a qualquer hora e a recepção fica com os casos que exigem uma pessoa. O sistema de gestão da empresa não foi trocado nem duplicado.

### 2. Orquestração de agentes e ferramentas via MCP

**Contexto.** Áreas de negócio precisam consultar e operar sistemas por linguagem natural sem depender de alguém do time técnico, e sem que a IA tenha acesso irrestrito.

**Arquitetura e decisões**
- Ferramentas expostas como contratos tipados (servidores MCP e *tool-calling*), com escopo e permissão por ferramenta. Leitura e escrita separadas; escrita só com validação e registro.
- Roteamento de tarefas entre modelos por tipo e custo, atrás de uma abstração de provedor, para trocar de modelo sem reescrever o agente.
- Novos modelos e prompts rodam em *shadow mode*: respondem em paralelo, sem agir, e são comparados com o que está em produção antes de serem promovidos.
- Painel de investigação por conversa (mensagens, rotas, ferramentas, filas, entregas e chamadas ao modelo), em stack separada e com acesso somente leitura ao banco.
- Monitoramento proativo de falhas: o sistema avisa antes de a equipe descobrir pelo usuário.

**Impacto operacional.** Informação operacional acessível sem intermediário técnico, e trocas de modelo ou de prompt tratadas como mudança verificável, não como aposta.

### 3. Produto full-stack para operação de saúde e empresas

**Contexto.** Jornada do usuário espalhada entre canais e sistemas legados, com necessidade de app mobile, portais e indicadores de gestão sem substituir o sistema que a equipe já usa.

**Arquitetura e decisões**
- API própria (NestJS) entre os aplicativos e o sistema de gestão, em vez de acoplar o app ao legado. Funciona como camada anticorrupção: o legado muda, o contrato com o app não.
- App iOS/Android em React Native e Expo, portais web em Next.js, contratos OpenAPI e tipos compartilhados em monorepo.
- Filas (Redis e BullMQ) para sincronização e notificações; webhooks com tratamento de retry e duplicidade.
- Data lake e camada de BI para a gestão, alimentados por rotinas versionadas e validadas.
- CI/CD com testes de contrato e deploy repetível.

**Impacto operacional.** Uma jornada contínua para o usuário final e indicadores consultáveis pela gestão, com o sistema legado preservado.

### 4. Infraestrutura, observabilidade e recuperação

**Contexto.** Serviços de IA e integrações precisam ficar no ar com uma equipe pequena, em servidores próprios, sem depender de plataforma gerenciada.

**Arquitetura e decisões**
- Docker Swarm ou Compose atrás do Traefik, com TLS automático (Let's Encrypt) e atualização rolante de serviços.
- Segredos criptografados no repositório (SOPS) e varredura de vazamento (gitleaks) no CI. Contêineres sem privilégios extras (`no-new-privileges`, `cap_drop: ALL`).
- Métricas (Prometheus e Grafana), regras de alerta, *healthchecks* e página de status com autenticação.
- Rotinas de backup e *restore* testadas, e ensaio de recuperação de desastre antes de o produto ir ao ar.

**Impacto operacional.** Deploys repetíveis, falha percebida antes de virar reclamação e restauração que já foi ensaiada.

### 5. Plataforma SaaS multi-tenant de operação com IA (produto próprio, em finalização)

**Contexto.** Negócios de serviço usam sistemas fragmentados, e um chatbot sem acesso ao núcleo da operação não resolve nada. A IA precisa agir sobre os mesmos dados que a equipe usa.

**Arquitetura e decisões**
- Monolito modular (Next.js e NestJS) com fronteiras entre módulos claras. Sem microsserviços antes da hora.
- Isolamento por tenant no banco com PostgreSQL *row level security*, além da autorização na aplicação.
- *Transactional outbox* e workers idempotentes (BullMQ) conectando módulos: o evento só existe se a transação existiu, e processar duas vezes não duplica efeito.
- A IA como operador com permissões: ferramentas auditadas, sem decisão clínica autônoma e com handoff humano.
- Provedores de IA, mensageria e armazenamento atrás de contratos, com modo degradado explícito quando um provedor cai. Credenciais e mensagens sensíveis criptografadas (AES-256-GCM).
- Portões de qualidade no CI: migrações do zero, testes de segurança do banco, *smokes* de API ponta a ponta, testes de navegador com acessibilidade, teste de carga e ensaio de recuperação.

**Impacto operacional.** Arquitetura base consolidada e verificada pelo CI. O produto ainda está em finalização, e o lançamento depende de infraestrutura, contas de provedores e questões jurídicas.

---

## Como o ecossistema se conecta

```mermaid
flowchart TB
  subgraph IN["Canais"]
    WA["WhatsApp"]
    APP["Apps e portais"]
    EXT["Webhooks de terceiros"]
  end

  subgraph EDGE["Entrada"]
    GW["Traefik<br/>TLS e roteamento"]
    Q[("Filas<br/>retry e idempotência")]
  end

  subgraph ORQ["Orquestração de IA"]
    R["Roteador de intenção"]
    AG["Agentes<br/>grafo de estados"]
    GR["Guardrails e avaliação"]
    HO["Handoff humano"]
  end

  subgraph TOOLS["Ferramentas"]
    MCP["MCP e function-calling<br/>permissão por ferramenta"]
    RAG["RAG<br/>base de conhecimento"]
  end

  subgraph SYS["Sistemas e dados"]
    API["APIs próprias"]
    LEG["Sistemas de gestão e CRM"]
    DB[("PostgreSQL<br/>isolamento por tenant")]
    DL[("Data lake e BI")]
  end

  subgraph OPS["Operação"]
    TEAM["Equipe humana"]
    OBS["Tracing, métricas<br/>e alertas"]
  end

  WA --> GW
  APP --> GW
  EXT --> GW
  GW --> Q --> R --> AG
  AG <--> GR
  AG --> MCP
  AG --> RAG
  MCP --> API
  API --> LEG
  API --> DB
  DB --> DL
  AG --> HO --> TEAM
  AG -.-> OBS
  API -.-> OBS
  Q -.-> OBS
```

---

## Código público

| Repositório | O que mostra |
|---|---|
| [jitterbit-order-api](https://github.com/Art-rh/jitterbit-order-api) | API REST de pedidos em Node.js e Express: autenticação JWT, transformação de contrato, persistência em SQLite e documentação OpenAPI/Swagger. |

<!--
DEMO PÚBLICA — descomentar quando o DNS de demo.arthurrangelh.com.br estiver no ar e testado de fora:

| [Demo de atendente para clínicas](https://demo.arthurrangelh.com.br) | Atendente de WhatsApp com agendamento, em modo demonstração com dados fictícios. |
-->

<!--
VITRINES FUTURAS — adicionar uma linha por repositório quando for publicado
(whatsapp-agent-reference, multitenant-outbox-starter, mcp-tool-gateway).
-->

---

## Princípios de engenharia

- **IA age por ferramentas, não por texto livre.** Toda ação passa por um contrato tipado, com permissão, validação e registro. O modelo propõe; o sistema decide o que executa.
- **Falha faz parte do desenho.** Retry com idempotência, fallback explícito e passagem para uma pessoa valem mais do que uma resposta inventada.
- **O sistema do cliente é a fonte da verdade.** Construo a camada que conversa com ele, e não uma cópia paralela que vai divergir.
- **O que não se observa não está em produção.** Tracing, métricas e a capacidade de reproduzir o que aconteceu em uma conversa vêm antes do lançamento. Mudança de modelo ou de prompt passa por avaliação e *shadow mode* antes de ser promovida.
---

<sub>Rio de Janeiro · BRT</sub>
