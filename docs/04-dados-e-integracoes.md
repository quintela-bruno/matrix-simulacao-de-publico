# 04 — Dados e integrações

## Pipeline de dados

Fontes agregadas e públicas alimentam dois ativos versionados (regras de distribuição e personas); os fluxos do dia a
dia e a simulação profunda consomem esses ativos e gravam cada previsão, que depois é comparada com o post real.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph FON["Fontes   "]
        f1["Instagram<br/>(Graph API: mídia, insights,<br/>comentários)"]
        f2["Meta Business Suite<br/>(demografia, exportação manual)"]
        f3["Mixpanel<br/>(comportamento no app e no site)"]
        f4["Base de alunos<br/>(agregada)"]
        f5["Atendimento e CRM<br/>(dúvidas, objeções)"]
        f6["Pedidos do time<br/>(webhooks e cron semanal)"]
    end

    subgraph TRA["Transformação   "]
        t1["Extração paginada<br/>e enriquecimento<br/>(regras + tema por Haiku)"]
        t2["Estatística e leitura<br/>das regras (Sonnet)"]
        t3["Clusterização<br/>(K-Means, 9 clusters)"]
        t4["Personas por cluster<br/>(Sonnet + validação)"]
        t5["Fluxos leves<br/>(Haiku com personas e regras)"]
        t6["Seed + MiroFish"]
    end

    subgraph DES["Destinos (Postgres do Supabase)   "]
        d1[("instagram_posts")]
        d2[("distribution_rules<br/>(uma versão ativa)")]
        d3[("personas")]
        d4[("post_evaluations")]
        d5[("content_suggestions")]
        d6[("mirofish_simulations")]
        d7["vw_model_performance<br/>(previsto x real)"]
    end

    f1 --> t1 --> d1
    d1 --> t2 --> d2
    f2 --> t3
    f3 --> t3
    f4 --> t3
    t3 --> t4
    f5 --> t4
    f1 -.->|"tom e linguagem"| t4
    t4 --> d3
    f6 --> t5
    d2 --> t5
    d3 --> t5
    t5 --> d4
    t5 --> d5
    d2 --> t6
    d3 --> t6
    t6 --> d6
    d4 --> d7
    d1 --> d7

    class f1,f2,f3,f5 ext
    class f4 dados
    class f6 canal
    class t1,t3 app
    class t2,t4,t5,t6 ia
    class d1,d2,d4,d5,d6 dados
    class d3 destaque
    class d7 obs
    style FON fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style TRA fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style DES fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Modelo de dados

Seis tabelas, uma view e duas funções no Postgres do Supabase, criadas por migrações numeradas que rodam
automaticamente na primeira subida do banco.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
erDiagram
    INSTAGRAM_POSTS ||--o{ POST_EVALUATIONS : "valida (post real)"
    INSTAGRAM_POSTS ||--o{ CONTENT_SUGGESTIONS : "publicada como"
    POST_EVALUATIONS ||--o{ CONTENT_SUGGESTIONS : "origina"
    PERSONAS }o--o{ POST_EVALUATIONS : "contexto do prompt"
    DISTRIBUTION_RULES }o--o{ POST_EVALUATIONS : "versão ativa no prompt"
    PERSONAS }o--o{ MIROFISH_SIMULATIONS : "bloco 2 do seed"

    INSTAGRAM_POSTS {
        text post_id UK
        text media_type
        timestamptz published_at
        int reach
        int saved
        int shares
        numeric engagement_rate
        text detected_theme
        bool has_question
        bool has_cta
    }
    PERSONAS {
        text persona_id UK
        text relationship_status
        text cluster_journey_stage
        numeric default_weight
        jsonb full_json
    }
    DISTRIBUTION_RULES {
        int version
        bool is_active
        int total_posts_analyzed
        jsonb rules_json
    }
    POST_EVALUATIONS {
        text evaluation_type
        jsonb input_json
        jsonb output_json
        smallint overall_score
        numeric estimated_engagement_rate
        text actual_post_id FK
        numeric actual_engagement_rate
        text model_used
        numeric cost_usd
    }
    MIROFISH_SIMULATIONS {
        text simulation_type
        text seed_markdown
        jsonb persona_weights
        int agent_count
        int round_count
        text report_markdown
        numeric estimated_cost_usd
        text status
    }
    CONTENT_SUGGESTIONS {
        date week_start
        text suggested_format
        smallint estimated_score
        text status
        text published_post_id FK
    }
```

### Tabelas

| Tabela | Papel | Detalhes de modelagem |
|---|---|---|
| Posts do Instagram | Dois anos de histórico com métricas | Métricas brutas (curtidas, comentários, impressões, alcance, salvamentos, compartilhamentos, views) e campos calculados (taxa de engajamento, hashtags, tema, dia, hora, slides, tamanho da caption, pergunta, CTA, emoji). Restrição de tipo de mídia; índices por data, formato, tema e taxa de engajamento |
| Personas | As 50 personas | Colunas para filtro (status de relação, estágio da jornada, cluster de origem, peso padrão) e o JSON completo para injeção direta em prompt e seed. Origem rastreável (`generated_by`, datas) |
| Regras de distribuição | Versões das regras | Período e volume analisados, JSON completo e campos desnormalizados (melhor formato, dia, faixa horária, limiar de engajamento, correlação salvamentos-alcance, temas). **Índice único parcial garante uma só versão ativa** |
| Avaliações | Histórico do sistema leve | Tipo (único, comparação, sugestão), entrada e saída completas, score, classificação, variação vencedora; validação posterior (post real, engajamento e alcance reais, acurácia); custo (tokens, modelo, custo da chamada); quem pediu |
| Simulações profundas | Histórico estratégico | Tipo (patrocínio, lançamento, reposicionamento, crise, campanha), seed completo, personas e pesos usados, agentes, rodadas, variáveis injetadas, relatório em Markdown e JSON, achados, risco, recomendação, custo, duração e status |
| Sugestões de conteúdo | Calendário semanal | Uma linha por sugestão, com ciclo de status (pendente, aprovada, modificada, rejeitada, publicada), vínculo ao post real e feedback do time |

### Funções e view

| Objeto | Função |
|---|---|
| Exportar personas | Devolve as personas como um array JSON, com filtro opcional por estágio da jornada e limite. Usada pelo sistema leve e para montar o bloco 2 do seed |
| Regras ativas | Devolve o JSON da versão ativa das regras |
| Performance do modelo | Por semana: avaliações validadas, score médio previsto, engajamento real médio, erro médio absoluto e percentual de avaliações com erro abaixo de 30% |

## Fontes de dados

| Fonte | O que entra | Como |
|---|---|---|
| Instagram (Graph API) | Mídia e insights por post; comentários como amostra de linguagem | Token de página de longa duração (60 dias, com renovação planejada antes do vencimento); permissões de leitura básica e de insights; paginação por cursor de 50 itens; rate limit de 200 chamadas por hora |
| Meta Business Suite | Demografia dos seguidores, horários de atividade, crescimento | Exportação manual |
| Mixpanel | Comportamento no app e no site: páginas, sessões, funcionalidades, funil | API com service account |
| Base de alunos | Faixa etária, gênero, região, produto, status, engajamento | Agregada; a carga é um ponto de adaptação do script de clusterização |
| Atendimento e CRM | Dúvidas frequentes, objeções na matrícula, motivos de cancelamento | Extração para enriquecer motivações e objeções |

## Contratos de entrada e saída

Três JSON Schemas versionados definem os contratos:

| Schema | Uso | Campos obrigatórios |
|---|---|---|
| Entrada de post | Avaliação | Formato e caption (opcionais: slides, visual, objetivo, data, duração do vídeo, CTA) |
| Saída da avaliação | Resposta do modelo | Score, engajamento estimado, classificação, reações, forças, riscos, sugestões |
| Persona | Geração | 14 blocos: identificador, nome fictício, idade, gênero, localização, background, relação com a marca, motivações, objeções, comportamento no Instagram, tom de linguagem, gatilhos positivos e negativos, cluster de origem |

## Prompts versionados

Quatro templates de prompt em Markdown (avaliar post, comparar copies, sugerir conteúdo, gerar personas), cada um com
seção de sistema, template do usuário com variáveis (personas, regras, post, variações, contexto da semana, últimos
posts) e o schema de saída esperado. O prompt de avaliação traz uma regra explícita: nunca inventar dado estatístico;
toda afirmação de desempenho se apoia nos números das regras de distribuição.

## Integrações

| Serviço | Uso | Modelo de acesso |
|---|---|---|
| Anthropic (Claude Haiku 4.5) | Fluxos do dia a dia e classificação de tema | API de mensagens, modelo configurável por variável |
| Anthropic (Claude Sonnet 4) | Regras de distribuição e geração de personas; simulação final no MiroFish | Idem; também via endpoint compatível no MiroFish |
| Meta Graph API | Extração do Instagram | HTTP com versão fixada |
| Supabase | Persistência e funções | Nó nativo do n8n e cliente Python, via gateway, com service role |
| n8n | Orquestração dos seis fluxos | Instância já operada pelo time |
| MiroFish | Simulação multiagente | Self-hosted, alimentado por seed |
| Zep Cloud | Memória de longo prazo dos agentes do MiroFish | Plano gratuito |
| Chat do time | Notificações e calendário semanal | Nó do n8n |
