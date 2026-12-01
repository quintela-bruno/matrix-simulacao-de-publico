# 06 — Segurança e privacidade

## Privacidade por desenho: personas sem dado pessoal

O risco central do projeto é de privacidade: as personas são derivadas de dados de alunos e seguidores. As regras:

- **Nenhum dado identificável entra nas personas.** Nome, CPF e e-mail de alunos nunca são usados; a entrada da
  geração são estatísticas agregadas por cluster (faixa etária, região, produto, status, nível de engajamento).
- **Nomes e cidades das personas são fictícios ou genéricos**, gerados pelo modelo para dar verossimilhança. Não
  correspondem a pessoas.
- **Amostras de linguagem vêm de conteúdo público** da própria conta (posts com mais comentários), não de mensagens
  privadas.
- **Saídas geradas ficam fora do Git:** o JSON local das personas e os relatórios de validação estão no `.gitignore`,
  assim como os volumes de dados do banco.
- **Este portfólio não reproduz nenhuma persona:** descreve só os atributos e o método (ver
  [10](10-metodo-das-personas.md)).

## Controle de acesso aos dados

| Camada | Controle |
|---|---|
| Gateway | Kong com key-auth em todas as rotas e ACL por grupo; a introspecção do banco só para o consumidor administrativo |
| Banco | Row Level Security habilitado em todas as tabelas, com política que permite acesso apenas à service role |
| Clientes | Fluxos n8n e scripts usam a service role; a chave anônima não tem escrita (regra do projeto) |
| Funções SQL | Somente leitura (`stable`), expostas para exportar personas e ler regras ativas |

## Segredos

- Todos em arquivo de ambiente local, ignorado pelo Git; o repositório versiona só um modelo com os nomes das
  variáveis (banco, JWT, chaves anônima e de service role, Anthropic, Meta, Mixpanel, MiroFish, Zep, chat).
- Os fluxos exportados não carregam nenhuma chave: leem token da Meta, chave da Anthropic e IDs de conta de variáveis
  de ambiente da instância n8n. Migrar para o cofre de credenciais nativo do n8n é um passo antes de produção.
- O token da Meta é de longa duração com validade de 60 dias; o vencimento é guardado como variável para a renovação
  planejada antes do prazo.

## Ameaças e respostas

| Ameaça | Resposta no projeto | Situação |
|---|---|---|
| Reidentificação de aluno a partir de uma persona | Só agregados na entrada; atributos fictícios na saída | Regra do projeto |
| Exposição de chave | Segredos fora do Git; service role só no servidor | Aplicado |
| Acesso direto ao banco pela API pública | RLS em todas as tabelas; key-auth e ACL no gateway | Aplicado |
| Modelo inventando números de desempenho | Regra explícita no prompt para ancorar toda afirmação nas regras de distribuição | Aplicado |
| Decisão automatizada sem revisão | Score baixo sinaliza revisão humana; o guia proíbe usar o score como justificativa única | Regra do projeto |

## Licenciamento

O MiroFish é AGPL-3.0. O projeto o mantém como dependência separada, sem incorporá-lo ao código, e o uso previsto é
interno e self-hosted.
