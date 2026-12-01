# 10 — Método das personas

As personas são o ativo central do projeto: entram no prompt do sistema leve e no bloco 2 do seed da simulação
profunda. Este documento descreve como são construídas e quais atributos têm. Nenhuma persona é reproduzida aqui.

> No retrato de novembro de 2026, o método está desenhado e implementado em scripts, mas as 50 personas ainda não foram
> geradas a partir de dados reais: o projeto, em fase de testes, rodou só com amostra sintética.

## Pipeline

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph FONTES["Fontes (agregadas)   "]
        AL["Base de alunos<br/>(faixa etária, região, produto, status)"]
        SG["Seguidores<br/>(demografia da conta)"]
        CP["Comportamento<br/>(uso do app e do site)"]
        AT["Atendimento<br/>(dúvidas, objeções, cancelamento)"]
        CM["Comentários públicos<br/>(tom e linguagem)"]
    end

    subgraph CLUST["Clusterização   "]
        ENC["Codificação de categóricas"]
        NOR["Normalização"]
        KM["K-Means (9 clusters)"]
        RES["Resumo por cluster<br/>(tamanho, perfil dominante)"]
    end

    subgraph GER["Geração   "]
        DIST["Distribuição de 50 vagas<br/>por cluster"]
        LLM["LLM por cluster<br/>(schema no prompt)"]
        VAL["Validação estrutural"]
        DB[("Tabela de personas<br/>(colunas + JSON completo)")]
    end

    AL --> ENC
    SG --> ENC
    CP --> ENC
    ENC --> NOR --> KM --> RES --> DIST
    AT --> LLM
    CM --> LLM
    DIST --> LLM --> VAL --> DB

    class AL dados
    class SG,CP,AT,CM ext
    class ENC,NOR,KM,RES,DIST,VAL app
    class LLM ia
    class DB destaque
    style FONTES fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style CLUST fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style GER fill:#FAF5FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

1. **Agregar:** os dados de alunos entram como atributos categóricos agregados; nenhum identificador pessoal.
2. **Agrupar:** os atributos são codificados, normalizados e agrupados com K-Means em 9 clusters. Cada cluster recebe um
   resumo com tamanho, participação no total e perfil dominante (faixa etária, gênero, regiões, produto, status,
   engajamento).
3. **Distribuir:** as 50 vagas são repartidas entre os clusters de acordo com a relevância de cada um para a marca.
   No retrato, a repartição é fixa no projeto; ajustá-la pelos tamanhos reais dos clusters é o passo previsto.
4. **Gerar:** para cada cluster, o modelo maior gera a quantidade de personas da sua cota, com o schema obrigatório no
   prompt, os posts de maior engajamento como referência de temas e instruções de diversidade regional, racial e de
   gênero, renda compatível com o público e linguagem de comentário realista.
5. **Validar e gravar:** checagem estrutural, numeração sequencial, gravação por upsert com o JSON completo, e cópia
   local fora do Git.

## Segmentação

Os clusters combinam quatro eixos:

| Eixo | Valores |
|---|---|
| Faixa etária | Cinco faixas, da adolescência ao público acima de 35 anos |
| Momento da jornada | Prospect, aluno ativo, ex-aluno, seguidor não aluno |
| Nível de engajamento | Observador silencioso, engajador casual, super fã, detrator |
| Motivação | Vestibular, graduação, pós-graduação, concurso, curiosidade |

A distribuição recomendada reserva a maior parte das vagas aos públicos centrais das unidades de negócio (pré-vestibular,
graduação e pós-graduação, incluindo a transição de ex-aluno do pré-vestibular para graduação) e mantém, de propósito,
perfis minoritários que tornam a simulação realista: seguidores sem vínculo, pais e mães que influenciam a decisão,
detratores e céticos, seguidores de concorrentes e educadores que amplificam mensagens. Sem detratores, toda simulação
seria otimista.

## Atributos de cada persona

| Bloco | O que descreve |
|---|---|
| Identificação | Identificador sequencial, nome fictício, idade, gênero |
| Localização | Cidade, estado e tipo (capital, interior, região metropolitana) |
| Background | Profissão, faixa de renda, escolaridade, situação de vida |
| Relação com a marca | Como conheceu, status (prospect, aluno, ex-aluno, seguidor, responsável), interesse atual, sentimento |
| Motivações | Lista específica, não genérica |
| Objeções | O que a impede de comprar ou engajar |
| Comportamento no Instagram | Frequência de uso, tipo de interação, conteúdo que consome, horário de pico |
| Tom de linguagem | Estilo e exemplos de comentário positivo e negativo |
| Gatilhos | O que a faz engajar e o que a faz ignorar ou criticar |
| Cluster de origem | Faixa etária, momento da jornada, nível de engajamento e motivação do cluster que a originou (rastreabilidade) |
| Peso padrão | Ajustável por simulação, para refletir a audiência de cada canal |

## Uso nos dois motores

- **Sistema leve:** as 50 personas entram inteiras no prompt. O modelo avalia o post persona a persona (para ou não,
  qual ação, que comentário faria) antes de consolidar o score.
- **Simulação profunda:** as personas são exportadas por uma função SQL e coladas no bloco 2 do seed, com pesos
  redistribuídos conforme o canal do cenário. O MiroFish cria a partir delas de 50 a 200 agentes com memória, que
  interagem por 20 a 40 rodadas.

## Cuidados

- **Privacidade:** entrada só agregada; nomes e cidades das personas não correspondem a pessoas reais; saídas locais
  fora do Git.
- **Viés:** a instrução de diversidade e a presença deliberada de detratores combatem personas homogêneas e otimistas.
- **Frescor:** atualização mensal com dados novos; o identificador estável permite comparar versões.
- **Calibração:** a validação contra posts reais mede se as previsões acompanham o público; os pontos cegos orientam
  os ajustes (fator de correção do score, enriquecimento dos atributos comportamentais das personas).
