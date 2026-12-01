# 02 — Arquitetura

## Visão de contexto

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    SM["Time de social media"]
    MK["Marketing e liderança"]
    DT["Time de dados"]
    SYS["Matrix<br/>(bases + motores de simulação)"]
    IG["Instagram<br/>(Graph API)"]
    MX["Mixpanel<br/>(comportamento)"]
    AL["Base de alunos<br/>(dados agregados)"]
    LLM["Anthropic<br/>(Claude Haiku e Sonnet)"]
    CHAT["Canal do time no chat"]

    SM -- "post, variações, contexto da semana" --> SYS
    SYS -- "score, reações simuladas, sugestões" --> CHAT --> SM
    DT -- "seed de cenário estratégico" --> SYS
    SYS -- "relatório de simulação" --> MK
    IG --> SYS
    MX --> SYS
    AL --> SYS
    SYS <--> LLM

    class SM,MK,DT,CHAT canal
    class SYS destaque
    class IG,MX ext
    class AL dados
    class LLM ia
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Componentes

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph ING["Ingestão e preparo (sob demanda, mensal)   "]
        EX["Extração do Instagram<br/>(posts + insights, 2 anos)"]
        EN["Enriquecimento<br/>(hashtags, pergunta, CTA, emoji, tema por LLM)"]
        DR["Regras de distribuição<br/>(estatística + interpretação por LLM)"]
        CL["Clusterização do público<br/>(K-Means)"]
        PG["Geração de personas<br/>(LLM por cluster)"]
    end

    subgraph DB["Supabase (Postgres)   "]
        T1[("instagram_posts")]
        T2[("personas")]
        T3[("distribution_rules")]
        T4[("post_evaluations")]
        T5[("mirofish_simulations")]
        T6[("content_suggestions")]
        V1["vw_model_performance"]
    end

    subgraph LEVE["Sistema leve (n8n)   "]
        W4["Avaliar post<br/>(webhook)"]
        W5["Sugerir conteúdo<br/>(segunda 8h + webhook)"]
        W6["Comparar copies<br/>(webhook)"]
    end

    subgraph PROF["Simulação profunda   "]
        SEED["Seed em 5 blocos<br/>(templates por cenário)"]
        MF["MiroFish<br/>(agentes com memória)"]
    end

    VAL["Validação do modelo<br/>(previsto x real)"]

    EX --> T1 --> EN --> T1
    T1 --> DR --> T3
    CL --> PG --> T2
    T2 --> W4
    T3 --> W4
    T2 --> W5
    T3 --> W5
    T1 --> W5
    T2 --> W6
    T3 --> W6
    W4 --> T4
    W6 --> T4
    W5 --> T6
    T2 --> SEED --> MF --> T5
    T4 --> VAL
    T1 --> VAL
    T4 --> V1

    class EX,EN,DR,CL,PG,W5,W6,SEED app
    class W4 destaque
    class T1,T3,T4,T5,T6 dados
    class T2 destaque
    class V1,VAL obs
    class MF ia
    style ING fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style DB fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style LEVE fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style PROF fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Responsabilidades

| Componente | Responsabilidade |
|---|---|
| Extração | Lê a conta pela Graph API com paginação por cursor, busca insights por post, calcula a taxa de engajamento e grava por upsert (sem duplicar) |
| Enriquecimento | Extrai hashtags e detecta pergunta, chamada para ação e emoji por regras; classifica o tema de cada post com um modelo leve, em lotes |
| Regras de distribuição | Calcula desempenho por formato, tema, dia e faixa horária, impacto de atributos do texto e correlação de salvamentos com alcance; pede ao modelo uma leitura estruturada e grava uma nova versão ativa |
| Clusterização | Codifica e normaliza atributos agregados do público e agrupa em 9 clusters com K-Means |
| Geração de personas | Gera as 50 personas por cluster, na proporção definida, validadas e mapeadas para a tabela |
| Sistema leve | Três fluxos n8n que carregam personas e regras ativas, chamam o modelo e gravam a resposta estruturada |
| Simulação profunda | Monta o seed a partir dos templates e das personas exportadas; o MiroFish simula a interação entre agentes e gera o relatório |
| Validação | Compara score e engajamento previstos com o real, mede erro e aponta pontos cegos do modelo |

## Sequência: avaliar um post

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
    autonumber
    box rgb(224,242,254) Pessoa
        participant SM as Social media
    end
    box rgb(220,252,231) Aplicação
        participant N8N as n8n
    end
    box rgb(254,243,199) Dados
        participant DB as Supabase
    end
    box rgb(243,232,255) IA
        participant CL as Claude Haiku
    end
    SM->>N8N: POST com formato, slides, caption, visual, objetivo e data
    N8N->>DB: carrega as 50 personas
    N8N->>DB: carrega a versão ativa das regras
    N8N->>CL: prompt com post, personas, regras e schema de saída
    CL-->>N8N: reação por persona e consolidado em JSON
    N8N->>N8N: parse e normalização
    N8N->>DB: grava a avaliação (entrada, saída, score, modelo)
    N8N-->>SM: score 0–100, reações, comentários simulados, forças, riscos, sugestões
```

O modelo avalia cada persona (para, ignora, curte, comenta, salva, compartilha; com comentário no tom dela) e depois
consolida: taxa de engajamento estimada, score de 0 a 100, três forças, três riscos e sugestões de copy, visual ou
horário, sempre ancoradas nas regras da conta.

## Sequência: sugestão semanal

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
    autonumber
    box rgb(220,252,231) Aplicação
        participant CR as Agendador (segunda 8h)
        participant N8N as n8n
    end
    box rgb(254,243,199) Dados
        participant DB as Supabase
    end
    box rgb(243,232,255) IA
        participant CL as Claude Haiku
    end
    box rgb(224,242,254) Canal
        participant CH as Canal do time
    end
    CR->>N8N: dispara (ou webhook manual)
    N8N->>DB: personas, regras ativas e últimos 30 posts com métricas
    N8N->>CL: contexto da semana, restrições, quantidade de posts
    CL-->>N8N: calendário com formato, tema, ângulo, caption, visual, horário, score e personas-alvo
    N8N->>DB: grava as sugestões com status pendente
    N8N->>CH: envia o calendário
```

Cada sugestão é rastreada até a publicação: pendente, aprovada, modificada, rejeitada ou publicada, ligada ao post
real quando sai.

## Sequência: construção das bases

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
    autonumber
    box rgb(224,242,254) Pessoa
        participant DT as Time de dados
    end
    box rgb(220,252,231) Aplicação
        participant SC as Scripts / n8n
    end
    box rgb(245,245,244) Externo
        participant IG as Graph API
    end
    box rgb(254,243,199) Dados
        participant DB as Supabase
    end
    box rgb(243,232,255) IA
        participant CL as Claude
    end
    DT->>SC: extração (período de 2 anos)
    SC->>IG: mídia paginada + insights por post (com espera entre chamadas)
    SC->>DB: upsert dos posts
    SC->>CL: tema por lote de posts (Haiku)
    SC->>DB: atributos calculados
    SC->>SC: estatística por formato, tema, horário e atributos
    SC->>CL: leitura das estatísticas (Sonnet)
    SC->>DB: desativa a versão anterior e insere a nova
    DT->>SC: clusterização e geração de personas
    SC->>CL: personas por cluster (Sonnet)
    SC->>DB: upsert das personas
```

## Sequência: simulação profunda

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
    autonumber
    box rgb(224,242,254) Pessoa
        participant DT as Time de dados
    end
    box rgb(254,243,199) Dados
        participant DB as Supabase
        participant SD as Template de seed
    end
    box rgb(243,232,255) Simulação multiagente
        participant MF as MiroFish
        participant LLM as Claude (API compatível)
    end
    box rgb(245,245,244) Externo
        participant ZP as Zep (memória)
    end
    DT->>DB: exporta personas em JSON (função SQL)
    DT->>SD: preenche contexto, estímulo, requisito de previsão e variáveis
    DT->>MF: carrega o seed e define agentes (50–200) e rodadas (20–40)
    loop rodadas
        MF->>LLM: ação e reação de cada agente
        MF->>ZP: memória de longo prazo dos agentes
    end
    MF-->>DT: relatório de previsão
    DT->>DB: arquiva seed, configuração, resultado e custo
```

## Implantação

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph LOCAL["Máquina de desenvolvimento (Docker Compose)   "]
        KONG["Kong 2.8<br/>(gateway, key-auth + ACL)"]
        REST["PostgREST 12"]
        AUTH["GoTrue"]
        RT["Realtime"]
        STO["Storage API"]
        META["postgres-meta"]
        STU["Studio"]
        PGS[("Postgres 15<br/>(init SQL na 1ª subida)")]
        PY["Scripts Python 3.11"]
        MF["MiroFish<br/>(Node 18 + Python, fora do repo)"]
    end

    subgraph g_ext["Serviços externos   "]
        N8N["Instância n8n do time"]
        ANT["Anthropic API"]
        GAPI["Meta Graph API"]
        MXP["Mixpanel API"]
        ZEP["Zep Cloud"]
        CHAT["Chat do time"]
    end

    N8N --> KONG
    PY --> KONG
    KONG --> REST --> PGS
    KONG --> AUTH --> PGS
    KONG --> RT --> PGS
    KONG --> STO --> PGS
    KONG --> META --> PGS
    STU --> META
    N8N --> ANT
    N8N --> GAPI
    N8N --> CHAT
    PY --> ANT
    PY --> GAPI
    PY -.-> MXP
    MF --> ANT
    MF --> ZEP

    class KONG infra
    class REST,RT,META,STU,PY app
    class AUTH seg
    class STO,PGS dados
    class MF destaque
    class N8N,GAPI,MXP,ZEP ext
    class ANT ia
    class CHAT canal
    style LOCAL fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style g_ext fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Detalhes de configuração em [05 — Infraestrutura e deploy](05-infraestrutura-e-deploy.md).

## Decisões estruturais

| Decisão | Alternativa | Motivo |
|---|---|---|
| Dois motores sobre a mesma base | Um único motor | Avaliar uma copy não precisa de interação entre agentes; um patrocínio precisa. Custo e tempo diferem em ordens de grandeza |
| Personas e regras como ativos centrais versionados | Contexto montado a cada chamada | A mesma base alimenta o sistema leve (no prompt) e o MiroFish (no seed); atualizar uma vez vale para os dois |
| Supabase self-hosted em Docker para desenvolvimento | Projeto gerenciado desde o início | Ambiente reproduzível com um comando, migrações automáticas, reset total sem custo |
| n8n para os fluxos do dia a dia | Serviço próprio | O time já opera n8n; webhooks, agendamento e integração com o chat vêm prontos |
| Scripts Python equivalentes aos fluxos de preparo | Só n8n | Análise estatística e clusterização com pandas, SciPy e scikit-learn; o preparo é sob demanda e não precisa de orquestração |
| MiroFish fora do repositório | Vendorizar o código | Projeto open source com licença AGPL-3.0; mantido como dependência separada, consumida pelo seed |
