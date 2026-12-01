<!-- portfolio:topo:inicio -->
<div align="center">

<a href="https://github.com/quintela-bruno"><img src="https://img.shields.io/badge/Portfolio-Bruno%20Quintela-4F46E5?style=flat-square&logo=github&logoColor=white" alt="Portfolio of Bruno Quintela"></a>
<img src="https://img.shields.io/badge/Track%204-Applied%20AI%20and%20agents-9333EA?style=flat-square" alt="Track 4: Applied AI and agents">
<img src="https://img.shields.io/badge/project-16%20of%2018-64748B?style=flat-square" alt="Project 16 of 18">
<a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/"><img src="https://img.shields.io/badge/LinkedIn-Bruno%20Quintela-0A66C2?style=flat-square" alt="LinkedIn of Bruno Quintela"></a>

# 🧪 Matrix

### Audience simulation with synthetic personas before publishing

🇧🇷 Simulação da reação do público antes de publicar

<p>
  <img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/claude-color.png" height="40" alt="Anthropic Claude" title="Anthropic Claude">&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/n8n" height="40" alt="n8n" title="n8n">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/supabase/supabase-original.svg" height="40" alt="Supabase" title="Supabase">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/postgresql/postgresql-original.svg" height="40" alt="PostgreSQL" title="PostgreSQL">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/docker/docker-original.svg" height="40" alt="Docker" title="Docker">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/python/python-original.svg" height="40" alt="Python" title="Python">&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/pandas/white"><img src="https://cdn.simpleicons.org/pandas" height="40" alt="pandas" title="pandas"></picture>&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/scikitlearn/scikitlearn-original.svg" height="40" alt="scikit-learn" title="scikit-learn">&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/meta" height="40" alt="Meta Graph API" title="Meta Graph API">
</p>

<img src="https://img.shields.io/badge/status-prototype-D97706?style=for-the-badge" alt="status: prototype">
<img src="https://img.shields.io/badge/my%20role-author-4F46E5?style=for-the-badge" alt="my role: author">
<img src="https://img.shields.io/badge/snapshot-Nov%202026-475569?style=for-the-badge" alt="snapshot: Nov 2026">

**[👀 Quick view](#quick-view--visão-rápida)** &nbsp;·&nbsp; **[🛠️ Technical view](#technical-view--visão-técnica)** &nbsp;·&nbsp; **[📚 Docs](#full-documentation--documentação-completa)** &nbsp;·&nbsp; **[🧭 Other projects](#keep-exploring--continue-navegando)**

</div>

> [!NOTE]
> This repository documents the project: what it does, how it was built and what my role was. The source code is
> proprietary and not published; identifiers, secrets and personal data were removed.
>
> 🇧🇷 Este repositório documenta o projeto: o que ele faz, como foi construído e qual foi o meu papel. O código-fonte
> é proprietário e não é publicado; identificadores, segredos e dados pessoais foram removidos.

<!-- portfolio:topo:fim -->
## Quick view · Visão rápida

### What it is · O que é

A content-intelligence platform that predicts how the audience will react to social media content before it goes
live, using synthetic personas and large language models (LLMs). Built at Descomplica, the Brazilian edtech where I
work as Lead AI Engineer.

🇧🇷 Plataforma de inteligência de conteúdo que prevê a reação do público a posts e campanhas antes da publicação, com
personas sintéticas e modelos de linguagem (LLMs). Construída na Descomplica, edtech onde atuo como Lead AI Engineer.

### The problem · Que problema resolve

The company publishes dozens of posts a week and invests in campaigns and sponsorships, but performance was only known
after publishing, when budget and effort were already committed. Matrix moves that feedback before publication: score a
post, compare copy variants, get a weekly content plan and, for high-stakes decisions, run a multi-agent simulation of
how opinion spreads.

🇧🇷 A empresa publica dezenas de posts por semana e investe em campanhas e patrocínios, mas só sabia o desempenho
depois de publicar, quando verba e esforço já estavam comprometidos. O Matrix antecipa esse retorno: dá nota a um post,
compara variações de copy, sugere o plano de conteúdo da semana e, em decisões de alto impacto, roda uma simulação
multiagente de como a opinião se espalha.

### How it works · Como funciona

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    n1["✍️ Post, copies<br/>or campaign"] --> n2["👥 50 personas<br/>+ rules"]
    n2 --> n3["🧪 LLM or multi-agent<br/>simulation"]
    n3 --> n4["📊 Score, risks,<br/>recommendations"]
    n4 --> n5["✅ Team iterates<br/>before publishing"]

    class n1,n5 canal
    class n2 dados
    class n3 destaque
    class n4 app
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Two engines share the same context: 50 synthetic personas derived by K-Means clustering of aggregated, non-identifiable
audience attributes, and versioned distribution rules learned from two years of post history. The fast engine is a set
of n8n workflows that inject that context into Claude Haiku 4.5 and answer in seconds. The deep engine feeds a
five-block seed into MiroFish, a multi-agent simulator with long-term memory, configurable from 50 to 200 agents.

🇧🇷 Dois motores compartilham o mesmo contexto: 50 personas sintéticas derivadas por clusterização K-Means de atributos
agregados e não identificáveis do público, e regras de distribuição versionadas, aprendidas com dois anos de histórico
de posts. O motor rápido é um conjunto de fluxos n8n que injeta esse contexto no Claude Haiku 4.5 e responde em
segundos. O motor profundo alimenta o MiroFish, simulador multiagente com memória de longo prazo, com um seed de cinco
blocos, configurável de 50 a 200 agentes.

### Results · Resultados

- Two engines designed and implemented: fast inference (seconds), validated end to end on a synthetic sample, and deep multi-agent simulation (minutes to hours), ready but not yet executed.<br>🇧🇷 Dois motores desenhados e implementados: inferência rápida (segundos), validada de ponta a ponta com amostra sintética, e simulação multiagente profunda (minutos a horas), pronta e ainda não executada.
- Cost-aware model routing: a small model for high-frequency calls, a larger one only for rare structuring tasks, a local-model option and self-hosted or free-tier services, so operating cost was designed to stay well below the market average for this kind of tool.<br>🇧🇷 Roteamento de modelos orientado a custo: modelo pequeno nas chamadas frequentes, modelo maior só nas tarefas estruturantes raras, opção de modelo local e serviços self-hosted ou em plano gratuito, com custo de operação desenhado para ficar bem abaixo da média de mercado para uma ferramenta desse tipo.
- Three tools for the social media team: post scoring, copy A/B comparison and a weekly content calendar.<br>🇧🇷 Três ferramentas para o time de social media: nota de post, comparação A/B de copies e calendário semanal de conteúdo.
- Privacy-by-design persona method built only on aggregated data, in line with LGPD (Brazil's data protection law).<br>🇧🇷 Método de personas com privacidade desde a concepção, construído só sobre dados agregados, em linha com a LGPD.
- Built-in evaluation loop: every prediction is stored next to the post's actual performance to measure error and bias.<br>🇧🇷 Ciclo de avaliação embutido: cada previsão fica gravada ao lado do desempenho real do post, para medir erro e viés.

### My role · Meu papel

I conceived and own the project end to end. I designed the architecture (both engines, the persona method, the data
model and the accuracy metrics) and built the prototype: n8n workflows, the self-hosted Supabase stack, the Python
analytics pipeline, versioned prompts and JSON Schema contracts, and the usage guide for the social media team. I used
Claude Code as an AI pair programmer, driven by versioned project instructions.

🇧🇷 Idealizei o projeto e respondo por ele de ponta a ponta. Desenhei a arquitetura (os dois motores, o método das
personas, o modelo de dados e as métricas de acerto) e construí o protótipo: fluxos n8n, a stack Supabase self-hosted,
o pipeline de análise em Python, prompts versionados e contratos em JSON Schema, e o guia de uso para o time de social
media. Usei o Claude Code como par de programação com IA, guiado por instruções de projeto versionadas.

### Skills · Habilidades demonstradas

- Applied generative AI and LLM engineering.<br>🇧🇷 IA generativa aplicada e engenharia de LLMs.
- Multi-agent simulation with synthetic personas.<br>🇧🇷 Simulação multiagente com personas sintéticas.
- Data science: clustering (K-Means) and statistics.<br>🇧🇷 Ciência de dados: clusterização (K-Means) e estatística.
- Data engineering: ETL and API ingestion.<br>🇧🇷 Engenharia de dados: ETL e ingestão por API.
- Workflow automation with n8n.<br>🇧🇷 Automação de processos com n8n.
- Database design on PostgreSQL with Row Level Security.<br>🇧🇷 Modelagem de banco em PostgreSQL com Row Level Security.
- Privacy by design (LGPD).<br>🇧🇷 Privacidade desde a concepção (LGPD).
- Product experimentation: A/B testing and model evaluation loops.<br>🇧🇷 Experimentação de produto: testes A/B e ciclos de avaliação de modelo.

### Status · Status

**Internal prototype in testing phase**, built in April 2026 with a complete local environment. It has run only on a
synthetic sample: no real data has been processed, the 50 personas exist as a specified method (not yet generated from
real data) and the deep simulation has not been executed. Snapshot: November 2026.

🇧🇷 **Protótipo interno em fase de testes**, construído em abril de 2026 com ambiente local completo. Rodou só com
amostra sintética: nenhum dado real foi processado, as 50 personas existem como método especificado (ainda não geradas
a partir de dados reais) e a simulação profunda não foi executada. Retrato de novembro de 2026.

---

## Technical view · Visão técnica

### Technical summary · Resumo técnico

Content-intelligence system with two engines on a shared foundation. The foundation holds the account's distribution
rules (statistics by format, topic, weekday and hour, copy attributes and the saves-to-reach correlation, interpreted by
Claude Sonnet and versioned with a single active version) and 50 synthetic personas specified per cluster (K-Means over
aggregated attributes) with a 14-block JSON schema. The fast engine is three n8n workflows (post scoring and copy
comparison via webhook; weekly suggestion via cron) that inject personas and rules into the Claude Haiku 4.5 prompt and
persist input, output, score and cost in Postgres. The deep simulation uses MiroFish (multi-agent, memory in Zep) fed by
a five-block seed. Persistence runs on self-hosted Supabase (Docker Compose: Postgres 15, Kong, GoTrue, PostgREST,
Realtime, Storage, postgres-meta, Studio), with RLS on every table and a closed predicted-vs-actual validation loop. As
of the snapshot, the prototype has run end to end only on a synthetic sample: persona generation from real data and the
MiroFish simulation have not been executed.

🇧🇷 Sistema de inteligência de conteúdo com dois motores sobre uma base comum. A base tem as regras de distribuição da
conta (estatística por formato, tema, dia e hora, atributos do texto e correlação salvamentos-alcance, interpretadas
pelo Claude Sonnet e versionadas com uma única versão ativa) e 50 personas sintéticas especificadas por cluster
(K-Means sobre atributos agregados) com schema JSON de 14 blocos. O motor rápido são três fluxos n8n (avaliar post e
comparar copies por webhook; sugestão semanal por cron) que injetam personas e regras no prompt do Claude Haiku 4.5 e
gravam entrada, saída, score e custo no Postgres. A simulação profunda usa o MiroFish (multiagente, memória no Zep)
alimentado por seed em cinco blocos. Persistência em Supabase self-hosted (Docker Compose: Postgres 15, Kong, GoTrue,
PostgREST, Realtime, Storage, postgres-meta, Studio), com RLS em todas as tabelas e ciclo fechado de validação previsto
x real. No retrato, o protótipo rodou de ponta a ponta só com amostra sintética: a geração das personas a partir de
dados reais e a simulação no MiroFish não foram executadas.

### Architecture · Arquitetura completa

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph USR["👥 Users   "]
        SM["Social media team"]
        DT["Data team"]
        CHAT["Team chat channel"]
    end

    subgraph SRC["🌐 Sources   "]
        GAPI["Meta Graph API<br/>(Instagram)"]
        MXP["Mixpanel"]
        AGG["Aggregated<br/>audience base"]
    end

    subgraph PREP["🧮 Base building · n8n + Python   "]
        EX["Extraction and<br/>enrichment"]
        DR["Distribution rules"]
        CL["K-Means clustering"]
        PG["Persona generation"]
    end

    subgraph LEVE["⚡ Fast engine · n8n   "]
        W4["Score post<br/>(webhook)"]
        W6["Compare copies<br/>(webhook)"]
        W5["Weekly suggestions<br/>(cron + webhook)"]
    end

    subgraph PROF["🌀 Deep simulation   "]
        SEED["5-block seed"]
        MF["MiroFish<br/>multi-agent"]
    end

    subgraph IA["🤖 Models   "]
        HK["Claude Haiku 4.5"]
        SN["Claude Sonnet 4"]
        ZEP["Zep Cloud<br/>agent memory"]
    end

    subgraph DAT["🗄️ Supabase self-hosted   "]
        KONG["Kong → PostgREST<br/>(key-auth + ACL)"]
        PGDB[("Postgres 15<br/>posts, personas, rules,<br/>scores, simulations")]
    end

    subgraph SEG["🔐 Security   "]
        RLS["RLS on every table<br/>(service role only)"]
        ENV["Secrets in<br/>environment"]
    end

    subgraph OBS["📈 Measurement   "]
        CUSTO["Tokens, model and<br/>cost per call"]
        VAL["Weekly view:<br/>predicted vs actual"]
    end

    SRC -->|"posts, behavior"| PREP
    USR -->|"requests"| LEVE
    USR -->|"strategic scenario"| PROF
    PREP -->|"Sonnet, Haiku"| IA
    LEVE -->|"Haiku"| IA
    PROF -->|"agents, memory"| IA
    PREP -->|"rules, personas"| DAT
    LEVE -->|"read context, persist"| DAT
    DAT -->|"context"| PROF
    DAT ==> OBS
    DAT -.-|"guarded by"| SEG

    class SM,DT,CHAT canal
    class W5,W6,EX,DR,CL,PG,SEED app
    class W4,MF destaque
    class HK,SN ia
    class KONG infra
    class PGDB dados
    class RLS,ENV seg
    class CUSTO,VAL obs
    class GAPI,MXP,AGG,ZEP ext
    style USR fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style SRC fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style PREP fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style LEVE fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style PROF fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style IA fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style DAT fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style SEG fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style OBS fill:#F0FDFA,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

> [!TIP]
> Detailed diagram: on GitHub, hover over it to use the zoom and pan controls.
> 🇧🇷 Diagrama detalhado: no GitHub, passe o mouse sobre ele para usar os controles de zoom e de movimento.

### Main pipeline · Pipeline principal

Both engines read the same foundation: posts become distribution rules, the aggregated audience becomes 50 personas,
and both feed the fast engine's prompt or the deep simulation's seed. Every stored prediction is later compared with
the post's actual performance.

🇧🇷 Os dois motores leem a mesma base: posts viram regras de distribuição, o público agregado vira 50 personas, e ambos
entram no prompt do motor rápido ou no seed da simulação profunda. Cada previsão gravada é depois comparada com o
desempenho real do post.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph BASE["① Foundation · on-demand build   "]
        b1[("2 years of posts<br/>(media and insights)")]
        b2["Distribution rules<br/>(statistics + Sonnet reading,<br/>one active version)"]
        b3["Aggregated audience<br/>(K-Means, 9 clusters)"]
        b4["50 personas<br/>(14-block schema)"]
    end

    subgraph LEVE["②a Fast engine · seconds   "]
        l1["Team request<br/>(post, variants or week)"]
        l2["Prompt with personas<br/>and active rules (Haiku)"]
        l3["Reaction per persona,<br/>score 0–100, risks, suggestions"]
    end

    subgraph PROF["②b Deep simulation · minutes to hours   "]
        p1["5-block seed<br/>(strategic scenario)"]
        p2["MiroFish<br/>(50–200 agents, 20–40 rounds)"]
        p3["Forecast report"]
    end

    subgraph MED["③ Measurement   "]
        v1[("Stored evaluations<br/>(input, output, cost)")]
        v2["Predicted vs actual<br/>(weekly mean error)"]
    end

    b1 --> b2
    b3 --> b4
    b2 --> l2
    b4 --> l2
    b2 --> p1
    b4 --> p1
    l1 --> l2 --> l3 --> v1
    p1 --> p2 --> p3
    v1 --> v2
    b1 -->|"actual published post"| v2

    class b1,v1 dados
    class b2,b3 app
    class b4 destaque
    class l1 canal
    class l2,p2 ia
    class l3,p1,p3 app
    class v2 obs
    style BASE fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style LEVE fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style PROF fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    style MED fill:#F0FDFA,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Stack · Stack

| Layer · Camada | Technologies · Tecnologias | Purpose · Para quê |
|---|---|---|
| LLM | Claude Haiku 4.5, Claude Sonnet 4 (Anthropic API) | Haiku for frequent workflows and topic classification; Sonnet for rules, personas and final simulation<br>🇧🇷 Haiku nos fluxos frequentes e na classificação de tema; Sonnet nas regras, nas personas e na simulação final |
| Multi-agent simulation<br>🇧🇷 Simulação multiagente | MiroFish (AGPL-3.0, self-hosted), Zep Cloud | Agents with long-term memory interacting over rounds<br>🇧🇷 Agentes com memória de longo prazo interagindo por rodadas |
| Orchestration<br>🇧🇷 Orquestração | n8n | Webhooks, weekly scheduling, team chat integration<br>🇧🇷 Webhooks, agendamento semanal, integração com o chat do time |
| Analytics and preparation<br>🇧🇷 Análise e preparo | Python 3.11, pandas, NumPy, SciPy, scikit-learn, httpx, Click, Rich | Extraction, enrichment, statistics, K-Means, model validation<br>🇧🇷 Extração, enriquecimento, estatística, K-Means, validação do modelo |
| Database and API<br>🇧🇷 Banco e API | Supabase self-hosted: Postgres 15, PostgREST, GoTrue, Realtime, Storage, postgres-meta, Studio | Persistence, auto-generated REST API, SQL export functions<br>🇧🇷 Persistência, API REST automática, funções SQL de exportação |
| Gateway | Kong 2.8 (declarative · declarativo) | Key-auth and per-route ACL; introspection for admin only<br>🇧🇷 Key-auth e ACL por rota; introspecção só para admin |
| Local infrastructure<br>🇧🇷 Infraestrutura local | Docker Compose | Full stack with healthchecks and schema bootstrap on first start<br>🇧🇷 Stack completa com healthcheck e bootstrap de schema na primeira subida |
| Contracts<br>🇧🇷 Contratos | JSON Schema, prompts versioned in Markdown | LLM input and output treated as contract-bound data<br>🇧🇷 Entrada e saída do LLM tratadas como dado com contrato |
| Sources<br>🇧🇷 Fontes | Meta Graph API (Instagram), Mixpanel, aggregated student base | Post history, behavior, audience profile<br>🇧🇷 Histórico de posts, comportamento, perfil do público |

### Engineering highlights · Destaques de engenharia

- **Two engines on one foundation** → scoring a copy needs no agent interaction, but a sponsorship does → seconds and one lightweight model call day to day; minutes and multi-agent simulation only when social dynamics matter.<br>🇧🇷 **Dois motores sobre a mesma base** → avaliar uma copy não exige interação entre agentes, mas um patrocínio exige → segundos e uma chamada de modelo leve no dia a dia; minutos e simulação multiagente só quando a dinâmica social importa.
- **Personas and rules as versioned assets in the database** → the same context feeds the prompt and the seed → one update applies to both engines.<br>🇧🇷 **Personas e regras como ativos versionados no banco** → o mesmo contexto alimenta o prompt e o seed → atualizar uma vez vale para os dois motores.
- **Personas from cluster aggregates** → give the audience a voice without exposing anyone → no identifiable data enters generation; the model only adds detail and language.<br>🇧🇷 **Personas a partir de agregados por cluster** → dar voz ao público sem expor ninguém → nenhum dado identificável entra na geração; o modelo só cria detalhe e linguagem.
- **Detractors and skeptics by design** → homogeneous personas make every simulation optimistic → the evaluation surfaces risks, not just praise.<br>🇧🇷 **Detratores e céticos de propósito na distribuição** → personas homogêneas tornam toda simulação otimista → a avaliação aponta riscos, não só elogios.
- **Partial unique index on the active rule version** → two rules can never be active at once → every evaluation is reproducible with the rule of its time.<br>🇧🇷 **Índice único parcial na versão ativa das regras** → nunca pode haver duas regras valendo → cada avaliação é reprodutível com a regra da época.
- **Model per task, configurable by environment variable** → high frequency demands low cost, structuring tasks demand quality → Haiku day to day, Sonnet for rare tasks, with no code change.<br>🇧🇷 **Modelo por tarefa, configurável por variável** → frequência alta pede custo baixo; tarefa estruturante pede qualidade → Haiku no dia a dia, Sonnet no que é raro, sem mudar código.
- **Cost recorded on every evaluation** → LLM spend is only manageable when measured per call → tokens, model and cost stored next to the answer.<br>🇧🇷 **Custo gravado em cada avaliação** → custo de LLM só é gerenciável se for medido por chamada → tokens, modelo e custo ao lado da resposta.
- **Closed predicted-vs-actual loop in the schema** → a predictor without measurement is just opinion → weekly error view and a blind-spot script with an explicit success criterion (70% of evaluations with error below 30%).<br>🇧🇷 **Ciclo fechado previsto x real no schema** → um preditor sem medição vira opinião → view semanal de erro e script de pontos cegos com critério de sucesso explícito (70% das avaliações com erro abaixo de 30%).
- **Contracts for LLM output** → malformed JSON must never become a record → input and output JSON Schemas, defensive parsing with structured errors and persona validation before persisting.<br>🇧🇷 **Contratos para a saída do LLM** → JSON malformado não pode virar registro → JSON Schema de entrada e saída, parse defensivo com erro estruturado e validação das personas antes de gravar.
- **Upserts by natural key** → re-running extraction or generation must not duplicate → idempotent preparation.<br>🇧🇷 **Upserts por chave natural** → reexecutar extração ou geração não pode duplicar → preparo idempotente.

### Technical figures · Números técnicos

| Metric · Métrica | Value · Valor |
|---|---|
| Foundation (design)<br>🇧🇷 Base (desenho) | 50 personas in 9 clusters; 2-year post history; synthetic sample in the prototype<br>🇧🇷 50 personas em 9 clusters; histórico de 2 anos de posts; no protótipo, amostra sintética |
| Database<br>🇧🇷 Banco | 6 tables, 1 view, 2 SQL functions, RLS on every table<br>🇧🇷 6 tabelas, 1 view, 2 funções SQL, RLS em todas as tabelas |
| Workflows<br>🇧🇷 Fluxos | 6 n8n workflows (3 preparation, 3 usage)<br>🇧🇷 6 fluxos n8n (3 de preparo, 3 de uso) |
| Contracts<br>🇧🇷 Contratos | 4 versioned prompts, 3 JSON Schemas, 3 seed templates<br>🇧🇷 4 prompts versionados, 3 JSON Schemas, 3 templates de seed |
| Local infrastructure<br>🇧🇷 Infraestrutura local | 8 services in Docker Compose<br>🇧🇷 8 serviços em Docker Compose |
| Fast engine<br>🇧🇷 Motor rápido | Target response time around 30 s<br>🇧🇷 Meta de resposta em cerca de 30 s |
| Deep simulation<br>🇧🇷 Simulação profunda | 50 to 200 agents and 20 to 40 rounds, from about 5 min to 2 h (estimate); not executed in the prototype<br>🇧🇷 De 50 a 200 agentes e de 20 a 40 rodadas, de cerca de 5 min a 2 h (estimativa); não executada no protótipo |
| Graph API | Pagination of 50 items; 200 calls per hour limit honored with spacing between calls<br>🇧🇷 Paginação de 50 itens; limite de 200 chamadas por hora respeitado com espera entre chamadas |

### Challenges solved · Desafios resolvidos

- **Simulating the audience without exposing students.** Problem: personas must reflect the real audience, which lives in personal data. Solution: cluster aggregated attributes and generate fictional personas per cluster, keeping the audience's proportions. Result: a repeatable monthly method for representative profiles with no identifiers.<br>🇧🇷 **Simular o público sem expor alunos.** Problema: as personas precisam refletir o público real, que está em dados pessoais. Solução: clusterizar atributos agregados e gerar personas fictícias por cluster, com a proporção do público. Resultado: um método repetível mês a mês para gerar perfis representativos sem nenhum identificador.
- **Speed day to day without losing social dynamics in big decisions.** Problem: a multi-agent simulation takes minutes and many model calls; a copy scorer must answer in seconds. Solution: two engines on the same foundation and a decision table for when to use each. Result: heavy simulation is reserved for sponsorships, launches and crises.<br>🇧🇷 **Rapidez no dia a dia sem perder a dinâmica social nas decisões grandes.** Problema: uma simulação multiagente leva minutos e muitas chamadas de modelo; um avaliador de copy precisa responder em segundos. Solução: dois motores com a mesma base e uma tabela de quando usar cada um. Resultado: a simulação pesada fica restrita a patrocínios, lançamentos e crises.
- **Knowing whether the predictor works.** Problem: an LLM score looks reliable even when it is not. Solution: store each prediction next to the actual result and measure error, accuracy and bias. Result: an objective go-to-production criterion.<br>🇧🇷 **Saber se o preditor funciona.** Problema: score de LLM parece confiável mesmo quando não é. Solução: guardar a previsão ao lado do resultado real e medir erro, acurácia e viés. Resultado: critério objetivo de ida para produção.
- **LLM output as data.** Problem: free text cannot feed a database or a report. Solution: schemas, defensive parsing and structural validation. Result: every stored answer has the expected shape or becomes an explicit error.<br>🇧🇷 **Resposta de LLM como dado.** Problema: texto livre não alimenta banco nem relatório. Solução: schemas, parse defensivo e validação estrutural. Resultado: toda resposta gravada tem o formato esperado ou vira erro explícito.

## Full documentation · Documentação completa

| Document · Documento | What the specialist will find · O que o especialista encontra |
|---|---|
| [01 · Overview and scope · Visão geral e escopo](docs/01-visao-geral-e-escopo.md) | Problem, the two engines, goals, scope, success criteria, non-functional requirements<br>🇧🇷 Problema, os dois motores, objetivos, escopo, critérios de sucesso, requisitos não funcionais |
| [02 · Architecture · Arquitetura](docs/02-arquitetura.md) | Context, components, sequences (post scoring, weekly suggestion, base building, deep simulation), deployment<br>🇧🇷 Contexto, componentes, sequências (avaliar post, sugestão semanal, construção das bases, simulação profunda), implantação |
| [03 · Features · Funcionalidades](docs/03-funcionalidades.md) | Phases, the three fast-engine modes, five-block seed, simulation settings, base preparation<br>🇧🇷 Fases, os três modos do sistema leve, seed em cinco blocos, configurações da simulação, preparo das bases |
| [04 · Data and integrations · Dados e integrações](docs/04-dados-e-integracoes.md) | Data model, functions and view, sources, JSON Schema contracts, prompts, integrations<br>🇧🇷 Modelo de dados, funções e view, fontes, contratos JSON Schema, prompts, integrações |
| [05 · Infrastructure and deployment · Infraestrutura e deploy](docs/05-infraestrutura-e-deploy.md) | Self-hosted Supabase on Docker Compose, Kong routes, MiroFish, n8n, environments, cost optimization<br>🇧🇷 Supabase self-hosted em Docker Compose, rotas do Kong, MiroFish, n8n, ambientes, otimização de custo |
| [06 · Security and privacy · Segurança e privacidade](docs/06-seguranca-e-privacidade.md) | Privacy by design in personas, RLS, gateway, secrets, threats, licensing<br>🇧🇷 Privacidade por desenho nas personas, RLS, gateway, segredos, ameaças, licenciamento |
| [07 · Observability and operations · Observabilidade e operação](docs/07-observabilidade-e-operacao.md) | Logs, cost per call, model quality metrics, maintenance routine, known errors<br>🇧🇷 Registros, custo por chamada, métricas de qualidade do modelo, rotina de manutenção, erros conhecidos |
| [08 · Quality and engineering · Qualidade e engenharia](docs/08-qualidade-e-engenharia.md) | LLM contracts, idempotency, validation loop, model choice, conventions, next steps to production<br>🇧🇷 Contratos para LLM, idempotência, ciclo de validação, escolha de modelo, convenções, próximos passos para produção |
| [09 · Decisions and lessons · Decisões e aprendizados](docs/09-decisoes-e-aprendizados.md) | Summarized ADRs with trade-offs, design lessons, next steps<br>🇧🇷 ADRs resumidos com trade-offs, aprendizados do desenho, próximos passos |
| [10 · Persona method · Método das personas](docs/10-metodo-das-personas.md) | Clustering and generation pipeline, segmentation, attributes, use in both engines, caveats<br>🇧🇷 Pipeline de clusterização e geração, segmentação, atributos, uso nos dois motores, cuidados |

<!-- portfolio:rodape:inicio -->

---

<div align="center">

## Keep exploring · Continue navegando

<a href="https://github.com/quintela-bruno/agentes-auditoria-seo-geo-aeo">⬅️ 🔎 <b>Auditoria SEO, GEO e AEO</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno">🏠 <b>Full portfolio · Portfólio completo</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/">💼 <b>LinkedIn</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno/andreia-analyst-extensao-chrome"><b>AndreIA Analyst</b> 🧠 ➡️</a>

</div>

| 🚀 **Product platforms**<br>🇧🇷 Plataformas de produto | 📊 **Data, BI and governance**<br>🇧🇷 Dados, BI e governança | ⚙️ **Automation and infrastructure**<br>🇧🇷 Automação e infraestrutura | 🤖 **Applied AI and agents**<br>🇧🇷 IA aplicada e agentes |
|:--|:--|:--|:--|
| [💬 DescoFlow](https://github.com/quintela-bruno/descoflow-atendimento-omnichannel-ia) | [🗄️ Dataverse](https://github.com/quintela-bruno/dataverse-plataforma-de-dados) | [☸️ n8n no Amazon EKS](https://github.com/quintela-bruno/n8n-queue-mode-eks) | [📣 HQ Agents](https://github.com/quintela-bruno/agentes-marketing-social) |
| [📈 Desco Business](https://github.com/quintela-bruno/desco-business-plataforma-kpis) | [📊 CLI do Power BI](https://github.com/quintela-bruno/power-bi-cli-e-migracao) | [⚡ Catálogo de automações n8n](https://github.com/quintela-bruno/n8n-automacoes-catalogo) | [🔎 Auditoria SEO, GEO e AEO](https://github.com/quintela-bruno/agentes-auditoria-seo-geo-aeo) |
| [🎯 Zé Spot](https://github.com/quintela-bruno/zespot-crm-e-analytics) | [💸 Lens](https://github.com/quintela-bruno/lens-finops-ia) | [✍️ Blog automático](https://github.com/quintela-bruno/n8n-blog-postagem-automatica) | 📍 **🧪 Matrix** |
| [📝 MeuCurri](https://github.com/quintela-bruno/meucurri-curriculo-com-ia) | [🔐 Automação LGPD](https://github.com/quintela-bruno/n8n-lgpd-anonimizacao) | [📱 Agente da Meta](https://github.com/quintela-bruno/meta-business-agente-operacional) | [🧠 AndreIA Analyst](https://github.com/quintela-bruno/andreia-analyst-extensao-chrome) |
| [🏆 Arena](https://github.com/quintela-bruno/arena-jogo-educacional) |   |   | [🎨 Brand kit para IA](https://github.com/quintela-bruno/brand-kit-design-system-para-ia) |

<p align="center"><sub>Portfolio documentation by Bruno Quintela · proprietary source code, publication authorized by the company · snapshot of Nov 2026<br>🇧🇷 Documentação de portfólio de Bruno Quintela · código-fonte proprietário, publicação autorizada pela empresa · retrato de nov/2026</sub></p>

<!-- portfolio:rodape:fim -->
