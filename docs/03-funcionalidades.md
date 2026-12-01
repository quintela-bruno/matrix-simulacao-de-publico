# 03 — Funcionalidades

O projeto está organizado em fases. Cada fase tem um fluxo n8n e, nas de preparo, um script Python equivalente.

| Fase | Entrega | Fluxo n8n | Gatilho | Script |
|---|---|---|---|---|
| 1A | Extração do histórico do Instagram | Extração | Manual (mensal) | Extração de posts |
| 1B | Enriquecimento e regras de distribuição | Análise | Manual (bimestral) | Enriquecimento; regras de distribuição |
| 2 | Personas | Construtor de personas | Manual (mensal) | Clusterização; geração de personas |
| 3A | Sistema leve | Avaliar post; sugerir conteúdo; comparar copies | Webhook; agendamento semanal | — |
| 3B | Simulação profunda | — | Manual, por cenário | Exportação de personas por função SQL |
| Pós-uso | Validação do modelo | — | Após um mês de uso | Validação |

## Sistema leve

### Modo 1 — Avaliar post (reativo)

- **Entrada:** formato (carrossel, reels, estático), número de slides, caption, descrição do visual, objetivo e data
  prevista. Validada por JSON Schema (formato e caption obrigatórios).
- **Processamento:** carrega as 50 personas e a versão ativa das regras; o modelo avalia cada persona e consolida.
- **Saída:** score de 0 a 100, classificação, taxa de engajamento estimada, contagem de reações simuladas (para,
  ignora, curte, comenta, salva, compartilha), comentários simulados no tom de cada persona, três forças, três riscos e
  sugestões de melhoria. Validada por JSON Schema.
- **Persistência:** entrada, saída completa, score, modelo usado e campos para a validação posterior.

Faixas do score comunicadas ao time:

| Score | Leitura |
|---|---|
| 90–100 | Excepcional |
| 75–89 | Acima da média |
| 60–74 | Na média; considerar sugestões |
| 40–59 | Abaixo da média; revisar antes de publicar |
| 0–39 | Fraco; repensar a abordagem |

A regra de negócio do projeto prevê que score abaixo de 40 gere sinalização para revisão humana.

### Modo 2 — Sugerir conteúdo (proativo)

- **Gatilho:** toda segunda-feira às 8h, ou sob demanda por webhook.
- **Entrada:** período, quantidade de posts, contexto especial da semana (datas do calendário acadêmico, campanhas) e
  restrições (por exemplo, limite de posts promocionais diretos).
- **Contexto:** personas, regras ativas e os últimos 30 posts publicados com métricas, para não repetir temas.
- **Saída:** um calendário com formato, tema, ângulo, rascunho de caption, descrição visual para o designer, dia e
  horário, score estimado, personas mais impactadas e justificativa. Pelo menos um post de cada formato.
- **Persistência:** uma linha por sugestão, com ciclo de status até a publicação real.

### Modo 3 — Comparar copies (A/B simulado)

- **Entrada:** contexto, objetivo, formato e duas ou três variações de copy com o tom de cada uma.
- **Saída:** ranking com score, engajamento estimado e justificativa por variação, mais uma recomendação (inclusive
  híbrida, por exemplo uma variação no feed e outra adaptada para stories).
- **Persistência:** gravada como avaliação do tipo comparação, com a variação vencedora.

## Simulação profunda

Para cenários em que a dinâmica entre pessoas decide o resultado:

| Cenário | Sistema leve | Simulação profunda |
|---|---|---|
| Avaliar ou comparar copy de post | Sim | Desnecessária |
| Calendário semanal | Sim | Desnecessária |
| Patrocínio em podcast ou TV | Não | Sim |
| Mudança de posicionamento ou de preço | Não | Sim |
| Lançamento de produto | Não | Sim |
| Campanha potencialmente polêmica ou crise de imagem | Não | Sim |
| Evento grande do calendário acadêmico | Parcial | Sim |
| Entrada em um canal novo | Não | Sim |

### O seed em cinco blocos

| Bloco | Conteúdo | Muda a cada simulação? |
|---|---|---|
| 1. Contexto do ambiente | Canal, perfil da audiência, tom e cultura, histórico de campanhas parecidas, sazonalidade, ações recentes da marca e do mercado | Sim |
| 2. Personas | As 50 personas exportadas do banco, com pesos redistribuídos conforme o canal (mais jovens num podcast, mais público adulto na TV aberta) | Só os pesos |
| 3. O estímulo | Formato, roteiro ou copy, elementos visuais, contexto de exposição | Sim |
| 4. Requisito de previsão | Reação imediata, dinâmica de grupo, percepção de marca, risco reputacional, projeção de longo prazo | Raramente |
| 5. Variáveis de injeção | Alternativas a testar na mesma simulação: tom, oferta, tipo de influenciador, momento | Opcional |

Três templates cobrem os casos recorrentes (post de Instagram, patrocínio, lançamento ou reposicionamento), e um
exemplo completo de patrocínio em um podcast de grande audiência serve de referência.

### Configurações previstas

| Configuração | Modelo | Tempo estimado |
|---|---|---|
| 50 agentes, 20 rodadas | Haiku | cerca de 5 min |
| 50 agentes, 40 rodadas | Haiku | cerca de 10 min |
| 100 agentes, 40 rodadas | Sonnet | cerca de 30 min |
| 200 agentes, 40 rodadas | Sonnet | cerca de 1 h |
| 50 agentes, 40 rodadas | LLM local (Ollama), sem cobrança por chamada | cerca de 2 h |

Estratégia definida: iterar com Haiku, que é mais barato, e rodar a simulação final com Sonnet. Os tempos são
estimativas do desenho; a simulação profunda não foi executada na fase de testes.

## Preparo das bases

| Etapa | O que faz |
|---|---|
| Extração | Descobre a conta business a partir da página, lista a mídia com paginação por cursor, busca insights por post e calcula a taxa de engajamento (engajamento sobre alcance). Respeita o rate limit com espera entre chamadas e grava por upsert |
| Enriquecimento | Hashtags, presença de pergunta, chamada para ação e emoji por regras; tema do post por um modelo leve, em lotes |
| Regras de distribuição | Desempenho médio por formato, tema, dia e faixa horária; impacto de pergunta, CTA e emoji; correlação de Pearson entre salvamentos e alcance e o multiplicador de alcance do quartil superior de salvamentos; leitura estruturada das estatísticas por um modelo maior, com padrões não óbvios |
| Clusterização | Codificação de atributos categóricos, normalização e K-Means com 9 clusters; resumo de cada cluster (tamanho, faixa etária, produto, status e engajamento dominantes) |
| Personas | Geração por cluster na proporção definida; validação estrutural; gravação por upsert com o JSON completo para injeção em prompt e seed |
| Validação do modelo | Erro absoluto médio, erro percentual, acurácia dentro de 20% e de 30%, correlação entre score e performance, e pontos cegos (posts com erro acima de 50%, tendência a super ou subestimar com sugestão de fator de correção) |

## Interface com o time

O guia de uso desenha a experiência pelo canal da equipe no chat: comandos de texto para avaliar e comparar, e o
calendário da semana entregue no mesmo canal. Na fase de testes, avaliar e comparar estão expostos como webhooks HTTP que
devolvem o JSON da análise; a sugestão semanal já publica no canal. A ponte entre o comando de chat e o webhook é um
passo seguinte. O guia explica o score, dá dicas (detalhar o visual melhora a
previsão; informar qual post real corresponde a qual avaliação melhora a precisão) e deixa claro o que não fazer: usar
o score como justificativa única, ou esperar número exato de curtidas. O sistema prevê tendência, não valor absoluto.
