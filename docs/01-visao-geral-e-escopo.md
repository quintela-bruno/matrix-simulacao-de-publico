# 01 — Visão geral e escopo

> Retrato de novembro de 2026. O Matrix é um projeto interno em fase de testes e rodou só com amostra sintética: não
> chegou a rodar com dados reais, as 50 personas ficaram no método (desenhadas, não geradas a partir de dados reais) e
> a simulação profunda no MiroFish não foi executada. Este documento descreve o desenho completo.

## Contexto

A edtech publica dezenas de conteúdos por semana no Instagram e investe em campanhas, lançamentos e patrocínios. A
decisão do que publicar vinha da intuição do time e de análise retroativa: o resultado só era conhecido depois de
publicar, quando o custo de produção (e, em patrocínios, o investimento) já tinha sido feito.

## O problema

- Não havia como testar um post, uma copy ou uma campanha **antes** de publicar.
- O conhecimento sobre o que funciona na conta (formato, tema, horário) estava espalhado e não era quantificado.
- Para decisões grandes (patrocínio, mudança de posicionamento, campanha sensível), não havia forma de antecipar a
  dinâmica social: efeito manada, contágio de opinião, risco reputacional.

## A solução proposta

Um sistema de inteligência de conteúdo com **dois motores de simulação** sobre uma **base comum**:

| Motor | Uso | Tempo de resposta | Escala |
|---|---|---|---|
| Sistema leve (Claude + n8n) | Avaliar um post, comparar variações de copy, sugerir o calendário da semana | Segundos | Uma chamada a um modelo rápido por consulta |
| Simulação profunda (MiroFish, multiagente) | Patrocínios, lançamentos, mudança de posicionamento, campanhas de risco | Minutos a horas | De 50 a 200 agentes com memória, por 20 a 40 rodadas, conforme modelo e tamanho |

A base comum tem duas peças, construídas uma vez e atualizadas periodicamente:

1. **Regras de distribuição da conta:** padrões quantificados a partir de dois anos de histórico de posts (formato,
   tema, dia e horário, peso de salvamentos e compartilhamentos no alcance).
2. **Personas sintéticas:** 50 perfis do público, construídos a partir de dados agregados de alunos, seguidores e
   comportamento, com motivações, objeções, gatilhos e tom de linguagem.

## Objetivos

1. Reduzir posts de baixa performance antes da produção.
2. Dar ao time de social media uma segunda opinião em segundos, com sugestões concretas de copy, formato e horário.
3. Simular cenários estratégicos com interação entre agentes antes de comprometer investimento.
4. Fechar o ciclo: comparar a previsão com o resultado real e calibrar o modelo.

## Público

- **Time de social media:** usuário diário do sistema leve, via canal de chat da equipe.
- **Marketing e liderança:** consumidores das simulações profundas.
- **Time de dados:** mantém as bases, roda as simulações profundas e valida o modelo.

## Escopo

**Dentro:**

- Extração do histórico do Instagram pela Graph API e enriquecimento com atributos do conteúdo.
- Análise estatística e geração versionada das regras de distribuição.
- Clusterização do público e geração das 50 personas.
- Três modos do sistema leve: avaliação de post, comparação de variações, sugestão semanal.
- Simulação profunda com MiroFish, a partir de seeds padronizados.
- Persistência de todas as avaliações e simulações, com custo e validação posterior.

**Fora:**

- Publicação automática de conteúdo.
- Outras redes além do Instagram no sistema leve (a simulação profunda cobre outros canais pelo seed).
- Qualquer dado pessoal identificável nas personas.

## Critérios de sucesso definidos no projeto

| Critério | Meta |
|---|---|
| Correlação do score com a performance real | Pelo menos 70% dos posts dentro da faixa, após um mês de uso |
| Erro do modelo de alcance após calibração | Menor que 30% |
| Simulação profunda | Insights considerados acionáveis pelo marketing |
| Adoção | Avaliador usado em pelo menos 80% das publicações após o primeiro mês |

## Requisitos não funcionais

- Avaliação de post em cerca de 30 segundos.
- Nenhum dado sensível de aluno (nome, CPF, e-mail) nas personas: só dados agregados ou anonimizados.
- Toda tabela com Row Level Security; escrita só pela service role.
- Ambiente local reproduzível com um comando (Docker Compose).
- Custo de cada chamada de LLM registrado junto da avaliação.
