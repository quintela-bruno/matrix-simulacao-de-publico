# 05 — Infraestrutura e deploy

## Ambiente local: Supabase self-hosted em Docker Compose

A stack completa do Supabase sobe com um comando, numa rede bridge dedicada:

| Serviço | Imagem (versão fixada) | Papel |
|---|---|---|
| Banco | `supabase/postgres` 15.6 | Postgres com as extensões do Supabase; dados em volume local, migrações montadas como scripts de inicialização |
| Gateway | Kong 2.8 (modo declarativo) | Ponto único de entrada; autenticação por chave e ACL por rota |
| Auth | GoTrue 2.164 | Emissão e validação de JWT |
| REST | PostgREST 12.2 | API REST automática sobre o schema |
| Realtime | Realtime 2.33 | Assinaturas de mudanças |
| Storage | Storage API 1.11 | Arquivos |
| Meta | postgres-meta 0.84 | Introspecção do banco para o Studio |
| Studio | Studio (build de dezembro de 2024) | Painel de administração |

### Configuração relevante

- **Saúde e ordem de subida:** o banco tem healthcheck com `pg_isready` a cada 5 s (10 tentativas); os demais serviços
  esperam a condição `service_healthy` do banco antes de subir.
- **Bootstrap do schema:** a pasta de inicialização é montada no ponto de entrada do Postgres; as migrações rodam só na
  primeira subida. Reset total = derrubar com remoção de volumes e subir de novo.
- **Portas parametrizadas** por variável de ambiente (gateway, banco e Studio), com padrões convencionais.
- **Política de reinício** `unless-stopped` em todos os serviços.
- **Dados fora do versionamento:** volumes de dados do banco e do storage estão no `.gitignore`.

### Gateway (Kong)

| Rota | Upstream | Plugins | Grupos permitidos |
|---|---|---|---|
| REST | PostgREST | CORS, key-auth, ACL | admin, anon |
| Auth | GoTrue | CORS, key-auth, ACL | admin, anon |
| Realtime | Realtime | CORS, key-auth, ACL | admin, anon |
| Storage | Storage API | CORS, key-auth, ACL | admin, anon |
| Meta do banco | postgres-meta | key-auth, ACL | **só admin** |

A chave anônima e a service role são consumidores distintos do Kong; a introspecção do banco fica restrita ao
consumidor administrativo.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph CLI["Consumidores do Kong   "]
        srv["Fluxos n8n e scripts Python<br/>(service role)"]
        anon["Chave anônima"]
    end

    subgraph CMP["Docker Compose (rede bridge dedicada, unless-stopped)   "]
        kong["Kong 2.8<br/>(modo declarativo)"]
        rest["PostgREST 12.2"]
        auth["GoTrue 2.164"]
        rtm["Realtime 2.33"]
        sto["Storage API 1.11"]
        meta["postgres-meta 0.84"]
        stu["Studio"]
        db[("Postgres 15.6<br/>(volume local, migrações<br/>na primeira subida)")]
        hc["Healthcheck pg_isready a cada 5 s:<br/>os demais serviços só sobem<br/>com o banco saudável"]
    end

    srv -->|"key-auth"| kong
    anon -->|"key-auth"| kong
    kong -->|"admin, anon"| rest
    kong -->|"admin, anon"| auth
    kong -->|"admin, anon"| rtm
    kong -->|"admin, anon"| sto
    kong -->|"só admin"| meta
    stu --> meta
    rest --> db
    auth --> db
    rtm --> db
    sto --> db
    meta --> db
    db -.- hc

    class srv app
    class anon canal
    class kong destaque
    class rest,rtm,meta,stu app
    class auth seg
    class sto,db dados
    class hc obs
    style CLI fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style CMP fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Simulação profunda: MiroFish

- Projeto open source (AGPL-3.0) com frontend em Node.js 18 e backend em Python 3.11, rodando localmente por Docker ou
  pelo código-fonte. Mantido fora deste repositório (o clone é ignorado pelo Git).
- LLM configurável por qualquer endpoint compatível com a API da OpenAI: Claude por padrão, com a alternativa de um
  modelo local via Ollama (sem cobrança por chamada, mais lento, exige GPU com memória suficiente para modelos
  maiores).
- Memória de longo prazo dos agentes no Zep Cloud.

## Orquestração: n8n

- Os seis fluxos são exportados em JSON no repositório e importados na instância n8n já operada pelo time.
- Acessos configurados no n8n: Supabase (URL do gateway e service role), Anthropic, Meta Graph API e chat. Nos JSON
  exportados, chaves e IDs são lidos de variáveis de ambiente da instância; nenhum valor fica no arquivo.
- Nomes de fluxo com prefixo comum do projeto, para isolar no catálogo da instância.
- Gatilhos: três manuais (preparo), três webhooks e um agendamento semanal (segunda às 8h).

## Scripts

- Python 3.11 com dependências declaradas (cliente Anthropic, cliente Supabase, httpx, pandas, NumPy, SciPy,
  scikit-learn, Pydantic, Click e Rich para CLI).
- Atalhos de execução declarados no `package.json` (extrair, enriquecer, clusterizar, gerar personas, analisar,
  validar).

## Ambientes

| Ambiente | Situação no retrato |
|---|---|
| Local (Docker Compose) | Definido e documentado; é o ambiente de desenvolvimento |
| Supabase gerenciado | Previsto como alternativa ("local via Docker ou Cloud"); não configurado no repositório |
| Produção | Não há; o projeto é interno e está em fase de testes |
| Execução no retrato | Só com amostra sintética; sem dados reais e sem simulação no MiroFish |

## Otimização de custo

O desenho mantém o custo de operação **bem abaixo da média de mercado** para uma ferramenta desse tipo:

| Técnica | Efeito |
|---|---|
| Modelo por tarefa | Claude Haiku 4.5 nas consultas frequentes; Claude Sonnet 4 só no que é raro e estruturante |
| Iterar barato, decidir com qualidade | a simulação profunda itera com Haiku e roda só a versão final com Sonnet |
| LLM local como alternativa | Ollama elimina a cobrança por chamada, ao preço de mais tempo e de GPU |
| Serviços self-hosted ou em plano gratuito | Supabase local, MiroFish self-hosted, Zep no plano gratuito, Graph API sem custo direto |
| Reúso do que a empresa já opera | n8n e Mixpanel já em uso, sem custo incremental |
| Medição por chamada | cada avaliação grava tokens de entrada e saída, modelo e custo, o que permite medir o custo real por consulta assim que houver uso |

## CI/CD

A esteira de CI é um dos passos previstos para a produção (ver [09](09-decisoes-e-aprendizados.md)). Na fase de testes, as
migrações são a fonte de verdade do schema e rodam no bootstrap do contêiner; os fluxos n8n são versionados como JSON e
importados manualmente. As convenções preveem Conventional Commits e branches
por fase do projeto.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph GIT["Repositório (Conventional Commits, branch por fase)   "]
        mig["Migrações SQL numeradas<br/>(fonte de verdade do schema)"]
        flx["Seis fluxos n8n em JSON<br/>(sem chaves nem IDs)"]
        scr["Scripts Python 3.11<br/>(atalhos de execução)"]
        tpl["Templates de seed<br/>(5 blocos por cenário)"]
    end

    subgraph RUN["Onde cada artefato roda   "]
        db[("Postgres do Supabase local<br/>(bootstrap do contêiner)")]
        n8n["Instância n8n do time<br/>(chaves em variáveis<br/>de ambiente)"]
        py["Estação do time de dados<br/>(preparo sob demanda)"]
        mf["MiroFish<br/>(clone fora do repositório)"]
    end

    mig -->|"primeira subida ou reset<br/>com remoção de volumes"| db
    flx -->|"importação manual"| n8n
    scr --> py
    tpl -->|"seed preenchido"| mf

    class mig,tpl dados
    class flx,scr app
    class db dados
    class n8n,py infra
    class mf ia
    style GIT fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style RUN fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
```
