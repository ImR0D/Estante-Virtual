---
name: tasks
description: Lista as tarefas das features do projeto (pasta .claude/tasks), agrupadas por feature, com ícones para implementadas, não implementadas e pendentes de detalhamento/especificação. Aceita uma ou várias features separadas por vírgula, exibidas na ordem digitada. Use quando o desenvolvedor chamar /tasks.
---

# /tasks

Skill do projeto estante-virtual. Subordinada à [constituição](../../constitution/CONSTITUTION.md) e ao [AGENTS.md](../../AGENTS.md).

## Objetivo

Mostrar ao desenvolvedor o andamento das tarefas descritas em [tasks/](../../tasks/README.md). Esta skill **somente lê e relata**: não implementa tarefas, não gera código e não altera os arquivos de tarefas (a menos que o desenvolvedor peça explicitamente para atualizar uma caixa, e então apenas a marcação).

## Uso

- `/tasks` — todas as features.
- `/tasks <feature>` — somente uma feature, informada pelo número (ex.: `06`), pelo nome do arquivo ou por parte do título (ex.: `shelf`, `comunidade`). Se a busca casar com mais de uma feature, listar as opções e pedir que o desenvolvedor escolha. Se não casar com nenhuma, informar e listar as features disponíveis.
- `/tasks <feature>, <feature>, ...` — várias features separadas por vírgula (ex.: `/tasks 02, 04, 05`), exibidas **na ordem digitada** (`/tasks 05, 03, 01` mostra 05, 03 e 01). Item repetido aparece uma vez; item não encontrado é informado, e os demais são exibidos. Uma categoria informada vale para todas.
- `/tasks <categoria>` — todas as features, somente a categoria informada.
- `/tasks <feature> <categoria>` — uma feature, somente a categoria informada (ex.: `/tasks 02 não implementadas`, `/tasks 03 implementadas`).

**Categorias aceitas** (sem diferenciar maiúsculas, acentos nem singular/plural):

| Categoria | Formas aceitas |
|-----------|----------------|
| Implementadas | `implementadas`, `implementada`, `implementado` |
| Não implementadas | `não implementadas`, `nao implementadas`, `não implementada` |
| Pendentes de detalhamento / especificação | `pendentes`, `pendente`, `detalhar`, `detalhamento` |

A categoria e a feature podem vir em qualquer ordem. Se a categoria for omitida, o comportamento padrão é mantido: exibir as três categorias. Se o argumento de categoria não for reconhecido, informar e listar as categorias aceitas.

## Passos

1. Ler o [README.md](../../tasks/README.md) das tarefas para obter o índice das features.
2. Ler todos os arquivos `NN-*.md` da pasta `tasks` (ou apenas os das features pedidas). O arquivo `00-out-of-scope.md`, se existir, só é lido no `/tasks` global (sem feature informada).
3. Para cada linha que começa com uma caixa de tarefa, classificar:
   - `[ X ]` → **implementada**.
   - `[   ]` com a marca `**[detalhar]**` → **pendente de detalhamento / especificação** (status exibido: não implementado).
   - `[   ]` sem a marca → **não implementada**.
4. Opcionalmente, conferir por leitura no código de `estante-virtual/` se alguma tarefa marcada como implementada deixou de existir, ou se alguma não marcada já existe, e apontar a divergência ao final (sem corrigir nada).
5. Montar o relatório.

## Relatório

Em português. Primeiro um resumo de uma linha com os totais (implementadas, não implementadas, pendentes de detalhamento) e a porcentagem concluída; o resumo traz sempre os totais das três categorias do escopo pedido (todas as features ou as escolhidas), sem contar os extras, mesmo quando uma categoria é filtrada. Em seguida, a legenda dos ícones.

No `/tasks` global, se houver itens fora de escopo, o primeiro bloco, antes de todas as features, é `00 - Fora de Escopo (Extras)`, com os itens marcados com ✅ (omitido nos filtros de não implementadas e de pendentes). Sem itens, o bloco não aparece. Ele nunca aparece quando uma ou mais features são informadas.

Depois, **um bloco por feature**, sem tabelas, na ordem numérica no `/tasks` global e na ordem digitada quando features são informadas. Cada bloco tem um título no formato `NN - Nome da feature` e, abaixo, uma lista com **todas** as tarefas da feature, uma por linha, começando pelo ícone de status e seguida da descrição detalhada do que é para ser feito (o texto da tarefa, sem a caixa e sem a marca `[detalhar]`).

| Ícone | Significado |
|-------|-------------|
| ✅ | Implementada |
| ⬜ | Não implementada |
| ⚠️ | Não definida ou com pendência de detalhamento / especificação |

Exemplo:

```markdown
### 01 - Fundação do projeto

- ✅ Instalar o Angular Material e o CDK.
- ⬜ Exibir o logo no topo do menu lateral, como link para a Estante.
- ⚠️ Definir o fluxo de autenticação simulado.
```

As tarefas seguem a ordem do arquivo da feature, sem reagrupar por status. Com filtro de categoria, mostrar somente as tarefas dela e omitir as features sem nenhuma; se nenhuma feature tiver, escrever "Nenhuma.". A divergência do passo 4 só é relatada quando diz respeito às tarefas exibidas. Terminar com as divergências encontradas no passo 4, se houver.

## Proibições

- Não gerar, completar, sugerir nem corrigir código.
- Não criar nem editar arquivos fora de `.claude/`.
- Não marcar tarefa como implementada sem verificar no código.
