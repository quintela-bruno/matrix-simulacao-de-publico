# 08 — Qualidade e engenharia

## Contratos explícitos para saída de LLM

Saída de modelo de linguagem é texto; o projeto a trata como dado com contrato:

- **JSON Schema** para a entrada de post, a saída da avaliação e a persona. O schema da persona vai dentro do prompt de
  geração, e o modelo é instruído a responder só JSON.
- **Parse defensivo:** os fluxos removem cercas de código antes de interpretar o JSON e devolvem um erro estruturado
  (com um trecho da resposta bruta) quando o parse falha, em vez de gravar lixo.
- **Validação estrutural das personas:** identificador no padrão esperado, idade dentro da faixa plausível, cidade e
  status de relação presentes. O lote é rejeitado se houver mais de cinco erros; abaixo disso, as personas são mapeadas
  coluna a coluna para a tabela, com o JSON completo preservado.
- **Ancoragem em dados:** o prompt de avaliação proíbe inventar estatística; toda afirmação de desempenho deve citar os
  números das regras de distribuição.

## Idempotência e versionamento

| Mecanismo | Efeito |
|---|---|
| Upsert de posts pelo ID da mídia | Reexecutar a extração não duplica |
| Upsert de personas pelo identificador | Regerar personas substitui em vez de acumular |
| Índice único parcial na versão ativa das regras | É impossível ter duas versões ativas; a geração desativa a anterior e insere a nova |
| Migrações numeradas como fonte de verdade | O schema local é recriado do zero de forma determinística |

## Ciclo fechado de validação

Cada avaliação guarda a previsão e tem campos para o resultado real. Quando o post sai, o vínculo com o post real
permite medir o erro, e a view de performance e o script de validação transformam isso em métricas semanais e pontos
cegos. Os critérios de sucesso do projeto são expressos nessas mesmas métricas (por exemplo, 70% das avaliações com
erro abaixo de 30%).

## Escolha de modelo por tarefa

| Tarefa | Modelo | Motivo |
|---|---|---|
| Avaliar, comparar, sugerir; classificar tema | Claude Haiku 4.5 | Tarefas frequentes, resposta em segundos, custo baixo por chamada |
| Regras de distribuição; geração de personas | Claude Sonnet 4 | Tarefas raras e estruturantes, em que a qualidade vale o custo |
| Simulação profunda | Haiku para iterar, Sonnet para a rodada final | Itera barato, decide com qualidade |

Os modelos são configuráveis por variável de ambiente, sem mudar código.

## Convenções

- SQL em snake_case, funções com prefixo `fn_`; chaves de JSON em camelCase.
- Código e variáveis em inglês; documentação, prompts e seeds em português.
- Prompts em arquivos Markdown versionados, nunca escondidos no fluxo como regra do projeto.
- Conventional Commits e uma branch por fase.
- Instruções de projeto versionadas para desenvolvimento assistido por IA (Claude Code), com stack, estrutura,
  convenções, comandos e regras de negócio.

## Próximos passos para produção

O projeto, em fase de testes, foi escrito para ser completado e rodou só com amostra sintética. Os passos que levam o código ao desenho
completo:

- **Dados reais:** ligar a função de leitura da base de alunos à fonte real (é um ponto de adaptação; na fase de testes, o
  script de clusterização usa uma amostra sintética e avisa isso no log) e gerar as 50 personas a partir dela.
- **Personas a partir do resumo dos clusters:** fazer a geração consumir o resumo produzido pela clusterização, no lugar
  da distribuição fixa por cluster definida no projeto.
- **Schema no código:** validar a saída do modelo contra os JSON Schemas no código, além da checagem estrutural.
- **Prompts só nos arquivos versionados:** fazer os fluxos n8n lerem os arquivos de prompt, como a convenção pede.
- **Esteira de CI** cobrindo schemas, fluxos e scripts a cada mudança.
- **Sinalização de score baixo** e **alertas de falha** montados nos fluxos, como a regra já define.
- **Endurecimento de acesso** antes de expor o sistema fora do ambiente de desenvolvimento, com as credenciais no cofre
  nativo do n8n.
- **Primeira simulação profunda** no MiroFish, com as personas geradas a partir de dados reais.
