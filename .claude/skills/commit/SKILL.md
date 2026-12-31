---
name: commit
description: Commit automático na branch dev, com mensagem sugerida no padrão Conventional Commits (tipo em inglês, texto em pt-BR) e sincronização com o repositório remoto. Só é bloqueado se a aplicação não compilar ou tiver erro de debug. Use quando o desenvolvedor chamar /commit.
---

# /commit

Skill do projeto estante-virtual. Subordinada à [constituição](../../constitution/CONSTITUTION.md) e ao [AGENTS.md](../../AGENTS.md).

## Objetivo

Fazer o commit automático de todo o trabalho pendente na branch `dev`, escrevendo a mensagem do commit. Esta skill **apenas versiona** o código escrito pelo desenvolvedor; nunca cria, altera nem corrige código.

Não há mais branches por contexto, worktrees, revisão de código nem mesclagem na `main`.

## Quando usar

Somente quando o desenvolvedor chamar `/commit`. A chamada autoriza o commit e a sincronização (fetch, pull e push) da branch `dev`; nada além disso.

## Passos

1. **Ler o estado:** identificar tudo o que está modificado, novo ou removido. Se não houver alterações, informar e encerrar.
2. **Verificar a aplicação:** compilar o projeto e conferir se há erro de compilação ou de debug. Se houver, **não commitar nem fazer pull**: relatar o erro, com arquivo e local, e encerrar.
3. **Usar a branch `dev`:** se não estiver nela, mudar para `dev` levando as alterações pendentes. Se `dev` não existir, criá-la a partir da `main` e publicá-la no remoto.
4. **Sincronizar antes do commit:** fazer fetch, pull e push da `dev` (o push envia commits locais ainda pendentes), preservando as alterações não commitadas.
5. **Conferir as tarefas:** comparar o código pendente com as tarefas de [tasks/](../../tasks/README.md), conforme a seção "Verificação das tarefas".
6. **Commitar:** adicionar as alterações e commitar com a mensagem conforme as regras abaixo, separando a documentação conforme a seção "Separação de contexto".
7. **Sincronizar depois do commit:** fazer fetch e pull da `dev`; se o pull trouxer novidades, compilar novamente; então fazer o push. Se a compilação falhar, não enviar e relatar (o commit fica apenas local).
8. **Relatar:** mostrar a mensagem usada e o identificador de cada commit, o resultado da sincronização e o das tarefas (atendidas, parciais e fora de escopo).

Se houver conflito em qualquer passo, **parar** e relatar; não resolver sozinho nem forçar.

## Verificação das tarefas

Feita em todo `/commit` que tenha código pendente:

1. Para cada alteração, verificar se existe uma tarefa correspondente nos arquivos `NN-*.md` de [tasks/](../../tasks/README.md).
2. **Tarefa atendida por completo:** marcar `[ X ]`, somente após conferir no código, e atualizar a situação da feature no arquivo e no índice.
3. **Tarefa atendida em parte:** não marcar; citar no relatório o que falta.
4. **Item sem tarefa correspondente (fora de escopo):** registrar em `tasks/00-out-of-scope.md`, sob o título `00 - Fora de Escopo (Extras)`, uma linha `[ X ]` por item, sem repetir os já registrados. Criar o arquivo apenas quando houver o primeiro item. Ajustes internos de uma tarefa (formatação, pequenas refatorações) não contam.

Essas atualizações entram no commit de documentação. A verificação não bloqueia o commit.

## Separação de contexto

Alterações em skills, CHANGELOG, constituição e demais documentação (a pasta `.claude/` e outros arquivos de documentação) vão em um **commit isolado**, do tipo `docs`, sempre na própria branch `dev`.

- Há documentação e código: dois commits, primeiro o do código e depois o da documentação.
- Há só documentação: um commit `docs`.
- Há só código: um único commit.

Esta é a única separação: o código não é dividido por funcionalidade.

## Regras da mensagem de commit

- Padrão Conventional Commits. O **tipo** em inglês: feat, fix, docs, refactor, style, chore, build, ci, test etc. (escopo opcional).
- O **texto** em português (pt-BR).
- Primeira linha: tipo e resumo breve do que foi feito.
- Corpo: explicação detalhada em lista numerada por assunto, cada assunto com seus itens. Nomes e termos em destaque ficam entre crases.
- Quando houver mais de um tipo de alteração, o tipo da primeira linha é o da alteração principal.

Exemplo:

```text
feat: implementado menu vertical

1. `Menu lateral`:
- adicionado botão de clique para rota `/menu`
- adicionado barra vertical para separação de contextos

2. `Outra informação`:
- informação 1
- informação com `destaque` de alguma coisa
```

## Bloqueios

O **único** motivo para não fazer o commit e o pull é a aplicação não compilar ou apresentar erro de debug. Lint, formatação, revisão de código e conformidade com a especificação não bloqueiam.

## Proibições

- Incluir no commit arquivos que provavelmente contêm segredos (credenciais, variáveis de ambiente) ou arquivos gerados (dependências, saída de build): eles ficam de fora e são citados no relatório.
- Commitar ou mesclar na `main`.
- Forçar envio, reescrever histórico publicado ou pular verificações do repositório.
- Resolver conflitos ou erros alterando código.

## Registro

Se esta skill for criada ou alterada, registrar no [CHANGELOG.md](../../constitution/CHANGELOG.md).
