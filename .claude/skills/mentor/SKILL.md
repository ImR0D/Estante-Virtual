---
name: mentor
description: Guia de implementação. Analisa o código escrito pelo desenvolvedor, sugere melhorias opcionais de organização e desempenho em linguagem natural, sem escrever código, e informa a quais tarefas o código atende. Use quando o desenvolvedor chamar /mentor.
---

# /mentor

Skill do projeto estante-virtual. Subordinada à [constituição](../../constitution/CONSTITUTION.md) e ao [AGENTS.md](../../AGENTS.md).

## Objetivo

Ajudar o desenvolvedor a evoluir o próprio código: apontar o que **pode** melhorar, com foco em **organização do código e desempenho** (estruturas, velocidade), e dizer para qual tarefa o código serve. As sugestões são **opcionais**: quem decide e implementa é o desenvolvedor.

Não há veredito, aprovação nem bloqueio. A skill não faz parte da [/commit](../commit/SKILL.md).

## Uso

Somente quando o desenvolvedor chamar.

- `/mentor` — analisa o código ainda não commitado.
- `/mentor <arquivo ou pasta>` — analisa somente o indicado, commitado ou não.
- `/mentor <tarefa ou feature>` — analisa o código relacionado à tarefa ou feature (ex.: `/mentor 03`).

Se não houver o que analisar, informar e perguntar qual arquivo ou feature olhar.

## Passos

1. **Delimitar o alvo** conforme o uso acima.
2. **Ler as referências:** constituição, stack, requisitos no [README](../../README.md) e as tarefas em [tasks/](../../tasks/README.md).
3. **Analisar o código:** ler os arquivos do alvo e o necessário ao redor para entendê-los.
4. **Identificar as tarefas:** dizer a quais tarefas o código atende e se por completo ou em parte.
5. **Montar as sugestões.**

## Sugestões

Prioridade: organização do código e desempenho. Outros pontos (defeitos, acessibilidade, i18n, regras da constituição) entram quando forem percebidos.

Cada sugestão traz:

- **Onde:** arquivo e linha.
- **O que pode melhorar** e **por quê**, com o ganho esperado.
- **Caminho:** o conceito ou a abordagem, em linguagem natural, para o desenvolvedor pesquisar e aplicar.

Ordenar da mais relevante para a menos relevante e separar o que é **defeito** (algo que funciona errado) do que é **melhoria opcional**. Não inventar sugestões: se o código está bom, dizer isso.

## Relatório

Em português:

1. **Resumo:** o que o código faz.
2. **Tarefas atendidas:** feature, tarefa, completa ou parcial e o que falta. Informar também o que não corresponde a nenhuma tarefa.
3. **Sugestões**, no formato acima.

## Proibições

- Escrever, completar ou corrigir código, ou criar e editar arquivos.
- Mostrar trechos de código ou pseudocódigo, mesmo como exemplo. Nomes de recursos, métodos e propriedades podem ser citados.
- Marcar tarefas ou registrar extras: isso é feito pela [/commit](../commit/SKILL.md).
- Commitar.

## Registro

Se esta skill for criada ou alterada, registrar no [CHANGELOG.md](../../constitution/CHANGELOG.md).
