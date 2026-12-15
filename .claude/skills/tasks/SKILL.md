---
name: tasks
description: Lista as tarefas das features do projeto (pasta .claude/tasks), divididas em implementadas, não implementadas e pendentes de detalhamento/especificação, em tabelas. Aceita o nome ou número de uma feature para listar só ela. Use quando o desenvolvedor chamar /tasks.
---

# /tasks

Skill do projeto estante-virtual. Subordinada à [constituição](../../constitution/CONSTITUTION.md) e ao [AGENTS.md](../../AGENTS.md).

## Objetivo

Mostrar ao desenvolvedor o andamento das tarefas descritas em [tasks/](../../tasks/README.md). Esta skill **somente lê e relata**: não implementa tarefas, não gera código e não altera os arquivos de tarefas (a menos que o desenvolvedor peça explicitamente para atualizar uma caixa, e então apenas a marcação).

## Uso

- `/tasks` — todas as features.
- `/tasks <feature>` — somente uma feature, informada pelo número (ex.: `06`), pelo nome do arquivo ou por parte do título (ex.: `shelf`, `comunidade`). Se a busca casar com mais de uma feature, listar as opções e pedir que o desenvolvedor escolha. Se não casar com nenhuma, informar e listar as features disponíveis.

## Passos

1. Ler o [README.md](../../tasks/README.md) das tarefas para obter o índice das features.
2. Ler todos os arquivos `NN-*.md` da pasta `tasks` (ou apenas o da feature pedida).
3. Para cada linha que começa com uma caixa de tarefa, classificar:
   - `[ X ]` → **implementada**.
   - `[   ]` com a marca `**[detalhar]**` → **pendente de detalhamento / especificação** (status exibido: não implementado).
   - `[   ]` sem a marca → **não implementada**.
4. Opcionalmente, conferir por leitura no código de `estante-virtual/` se alguma tarefa marcada como implementada deixou de existir, ou se alguma não marcada já existe, e apontar a divergência ao final (sem corrigir nada).
5. Montar o relatório.

## Relatório

Em português. Primeiro um resumo de uma linha com os totais (implementadas, não implementadas, pendentes de detalhamento) e a porcentagem concluída. Depois, três seções nesta ordem, cada uma com uma tabela de **todas** as tarefas daquela categoria:

1. **Implementadas**
2. **Não implementadas**
3. **Pendente detalhamento / especificação**

Colunas de todas as tabelas:

| Feature | Descrição de implementação | Status |
|---------|----------------------------|--------|

- **Feature:** número e nome (ex.: `06 — Estante e livros`).
- **Descrição de implementação:** o texto da tarefa, sem a caixa e sem a marca `[detalhar]`.
- **Status:** `implementado` ou `não implementado`.

Se uma seção estiver vazia, escrever "Nenhuma." em vez da tabela. Em `/tasks <feature>`, repetir o formato apenas com as tarefas daquela feature. Terminar com as divergências encontradas no passo 4, se houver.

## Proibições

- Não gerar, completar, sugerir nem corrigir código.
- Não criar nem editar arquivos fora de `.claude/`.
- Não marcar tarefa como implementada sem verificar no código.
