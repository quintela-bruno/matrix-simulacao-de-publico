# 09 — Decisões e aprendizados

## Decisões (ADRs resumidos)

| # | Decisão | Alternativas | Por quê | Trade-off aceito |
|---|---|---|---|---|
| 1 | Dois motores: sistema leve e simulação profunda | Só um LLM avaliando tudo; só simulação multiagente | Avaliar uma copy não exige interação entre agentes; um patrocínio exige. Segundos e uma chamada leve contra minutos e uma simulação multiagente | Dois caminhos para manter |
| 2 | Base comum de personas e regras | Contexto montado a cada chamada | Um ativo central serve aos dois motores; atualizar uma vez vale para ambos | A qualidade de tudo depende da qualidade das personas |
| 3 | Personas derivadas de dados agregados, não inventadas | Personas "de marketing" escritas à mão ou geradas sem dados | Proporção e atributos vêm do público real; o modelo só dá voz e detalhe | Exige acesso a dados internos e cuidado de privacidade |
| 4 | 50 personas em 9 clusters com pesos | Centenas de personas | Cabe no contexto de uma chamada do sistema leve; a simulação profunda escala os agentes a partir delas | Granularidade limitada por cluster |
| 5 | Regras de distribuição versionadas, com uma ativa | Recalcular a cada consulta | Consulta rápida e reprodutível; cada avaliação sabe qual regra usou | Regras envelhecem entre recálculos (bimestral) |
| 6 | Modelo por tarefa (Haiku no dia a dia, Sonnet no estruturante) | Um modelo só | Custo e latência baixos onde a frequência é alta; qualidade onde a tarefa é rara | Dois comportamentos de modelo para calibrar |
| 7 | Supabase self-hosted em Docker para desenvolver | Projeto gerenciado | Reprodutível com um comando, sem custo, reset total trivial | Migrar para gerenciado ou servidor antes de produção |
| 8 | n8n para os fluxos do dia a dia | Serviço próprio | Webhooks, agendamento e chat prontos, numa ferramenta que o time já opera | Lógica dividida entre nós de código e scripts |
| 9 | Validação contra o resultado real desde o desenho | Confiar no score | Um preditor sem medição vira opinião; o schema já guarda previsão e realidade lado a lado | Precisa do time informando qual post real corresponde a cada avaliação |
| 10 | MiroFish como dependência separada | Incorporar o código | Licença AGPL-3.0 e projeto externo em evolução | Integração por seed, não por API |

## Aprendizados do desenho

- **O ativo é a base, não o modelo.** O mesmo LLM com personas e regras ruins dá respostas convincentes e erradas. Por
  isso o projeto começa pelas fases de dados (histórico e personas) e só depois pelos fluxos de uso.
- **Previsão de tendência, não de número.** O guia do time diz isso com todas as letras: o sistema não promete curtidas;
  ele ordena alternativas e aponta riscos. É o que um LLM sobre dados agregados consegue sustentar.
- **Saída de LLM precisa de contrato.** Schemas de entrada e saída, parse defensivo e validação estrutural evitam que um
  JSON malformado vire registro no banco.
- **Medir custo por chamada desde o primeiro dia.** As colunas de tokens, modelo e custo fazem parte do schema, não de
  um relatório posterior.
- **Exemplos ilustrativos ficam marcados como tal.** O documento de desenho traz números de exemplo para as regras de
  distribuição e avisa que os reais serão derivados da análise; nenhum número do desenho é tratado como resultado.

## Próximos passos para produção

No retrato de novembro de 2026, o projeto, em fase de testes, rodou só com amostra sintética. O caminho até a produção:

1. Ligar a carga da base de alunos à fonte real, com agregação antes da saída do ambiente de dados, e gerar as 50
   personas a partir do resumo da clusterização.
2. Validar a saída dos modelos contra os JSON Schemas no código, com esteira de CI cobrindo schemas, fluxos e scripts,
   e fazer os fluxos lerem os prompts dos arquivos versionados.
3. Montar o fluxo de erro para o canal de alertas e a sinalização de score baixo.
4. Endurecer o acesso antes de expor o sistema fora do ambiente de desenvolvimento, com as credenciais no cofre nativo
   do n8n, e ligar os comandos do chat do time aos fluxos.
5. Rodar a primeira simulação profunda no MiroFish com as personas geradas a partir de dados reais.
6. Acompanhar um mês de uso, rodar a validação contra os critérios de sucesso e só então decidir a ida para produção.
