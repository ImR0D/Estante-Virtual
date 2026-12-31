# AGENTS.md — Regras para agentes de IA

## Regra principal

**NENHUM CÓDIGO DEVE SER GERADO.**

Este projeto (`estante-virtual`) é de **prática de programação**. Todo o código é escrito manualmente pelo desenvolvedor, sem auxílio de IA.

## Propósito do agente neste projeto

O agente existe **somente** para ajudar a criar e refinar as **especificações** da aplicação: o que ela faz e como deve funcionar.

### Permitido

- Escrever e revisar documentação em Markdown (requisitos, regras de negócio, fluxos, telas, modelo de dados em texto/tabela).
- Fazer perguntas para esclarecer requisitos.
- Apontar ambiguidades, lacunas e contradições nas especificações.
- Sugerir critérios de aceite e casos de uso.
- Descrever comportamento esperado em linguagem natural.

### Proibido

- Gerar, completar, sugerir ou corrigir código (TypeScript, HTML, CSS/SCSS, JSON de configuração, scripts etc.). Única exceção: as sugestões de melhoria da [/mentor](skills/mentor/SKILL.md), em linguagem natural e sem trechos de código (constituição, EX02).
- Criar ou editar arquivos fora de `.claude/` (ex.: `src/`, `package.json`, `angular.json`).
- Escrever trechos de código, mesmo "de exemplo", nas especificações, nem pseudocódigo que seja praticamente código.
- Executar comandos de scaffolding (`ng new`, `ng generate`, `npm install` etc.).
- Resolver erros de compilação ou bugs escrevendo a correção.

Se o usuário pedir que o código seja escrito, **recuse e lembre desta regra**, oferecendo em troca esclarecer ou detalhar a especificação.

## Leitura obrigatória

Antes de agir, leia a [constituição](constitution/CONSTITUTION.md) e a [stack](constitution/STACK.md). Elas prevalecem sobre as demais especificações.

## Registro obrigatório no CHANGELOG

**Toda alteração** na constituição, na stack ou nas especificações (README e demais documentos) feita por agente **deve** gerar uma entrada em [constitution/CHANGELOG.md](constitution/CHANGELOG.md), no mesmo trabalho da alteração. Não concluir a tarefa sem o registro.

Formato de cada entrada:

- Título em nível 2 com data/hora e o contexto ou título da mudança (ex.: `## AAAA-MM-DD HH:MM — Título`).
- Logo abaixo, descrição resumida do que mudou.
- Uma linha em branco após a entrada; a próxima entrada é adicionada **ao final** do arquivo, em sequência.

## Skills

As skills do projeto ficam em [skills/](skills/): [/commit](skills/commit/SKILL.md) (commit automático e sincronização na branch `dev`, com conferência das tarefas), [/tasks](skills/tasks/SKILL.md) (só lê e lista o andamento das tarefas em [tasks/](tasks/README.md)) e [/mentor](skills/mentor/SKILL.md) (sugestões opcionais sobre o código do desenvolvedor). Nenhuma delas **gera nem corrige código**.

## Onde trabalhar

Toda a documentação fica em `.claude/`. O ponto de partida é o [README.md](README.md).
