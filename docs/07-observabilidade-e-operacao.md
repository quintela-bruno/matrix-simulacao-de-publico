# 07 — Observabilidade e operação

## O que fica registrado

| Registro | Onde | Para quê |
|---|---|---|
| Cada avaliação, comparação e sugestão | Tabela de avaliações e de sugestões | Auditoria do que o sistema recomendou e base da calibração |
| Tokens, modelo e custo de cada chamada | Colunas de custo da avaliação | Custo real por consulta e por modo |
| Cada simulação profunda | Tabela de simulações | Seed, pesos, configuração, relatório, custo, duração e status (rascunho, rodando, concluída, falhou) |
| Versões das regras | Tabela de regras, com uma única ativa | Saber qual regra estava em vigor em cada avaliação |
| Ciclo de vida das sugestões | Status da sugestão | Taxa de aproveitamento das sugestões pelo time |

## Notificações

- As etapas de preparo (extração, análise, personas) avisam no canal do time quando terminam, com o volume processado.
- O calendário semanal é entregue no canal de social media.
- O padrão do projeto prevê enviar as falhas de todos os fluxos para o canal de alertas de automação do time; montar
  esse envio nos fluxos é um dos passos para a produção.

## Qualidade do modelo

A view de performance agrega por semana o score médio previsto, o engajamento real médio, o erro médio absoluto e o
percentual de avaliações com erro abaixo de 30%. O script de validação complementa com:

| Métrica | Leitura |
|---|---|
| Erro absoluto médio da taxa de engajamento | Tamanho típico do erro |
| Erro percentual médio | Erro relativo ao valor real |
| Acurácia dentro de 20% e de 30% | Comparação direta com o critério de sucesso (70% dentro de 30%) |
| Correlação entre score e performance | Se o ranking do score acompanha o ranking real |
| Pontos cegos | Posts com erro acima de 50%; tendência a superestimar ou subestimar, com sugestão de fator de correção de 10% a 15% |

O resultado é salvo em relatório local (fora do Git) e comparado com a meta.

## Rotina de manutenção

| Tarefa | Frequência |
|---|---|
| Atualizar os dados do Instagram | Mensal |
| Recalcular as regras de distribuição | Bimestral |
| Atualizar as personas com dados novos | Mensal |
| Validar o modelo preditivo | Após o primeiro mês de uso, depois periodicamente |
| Renovar o token da Meta | Antes do vencimento de 60 dias |
| Arquivar cada simulação profunda com seed e resultado | A cada simulação |

## Erros conhecidos e resposta

| Sintoma | Causa | Resposta |
|---|---|---|
| Permissão insuficiente na Graph API | Permissão não aprovada no app | Submeter ao review da Meta |
| Limite de requisições atingido | Rate limit por hora | Aguardar a janela ou reduzir a frequência; o script já espera entre chamadas |
| Requisição não suportada | Token expirado | Renovar o token |
| Conta não encontrada | ID da conta business errado | Refazer a descoberta da conta a partir da página |
| Agentes do MiroFish respondendo em inglês | Idioma não fixado no seed | Instrução de idioma no seed |
| Agentes genéricos demais | Personas pouco detalhadas no seed | Enriquecer atributos comportamentais |
| Memória dos agentes não persiste | Conexão com o Zep | Verificar chave e conectividade |
| Simulação lenta | Agentes, rodadas ou modelo | Reduzir agentes ou rodadas; usar Haiku na iteração |
