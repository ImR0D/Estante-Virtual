# Tarefas do estante-virtual

> Especificação de **afazeres** por feature. Subordinada à [constituição](../constitution/CONSTITUTION.md) e à [stack](../constitution/STACK.md). Nenhum código é gerado por agentes: o desenvolvedor implementa cada tarefa à mão (ver [AGENTS.md](../AGENTS.md)).

## Legenda

- `[   ]` — não implementado
- `[ X ]` — implementado (e verificado no código da aplicação)

- `**[detalhar]**` — tarefa ainda sem especificação suficiente (decisão ou detalhe em aberto). Aparece na seção "pendente detalhamento / especificação" da skill [/tasks](../skills/tasks/SKILL.md). Ao detalhar a tarefa, remover a marca.

Para listar o andamento, use `/tasks` (todas as features) ou `/tasks <feature>`.

Cada feature vira uma branch `feature/<nome-em-inglês>` (constituição, seção 8). Os requisitos citados (RFxx, RNxx) estão no [README](../README.md).

## Como a situação foi verificada

Em 2026-12-15, lendo o código de `estante-virtual/` (somente leitura) e o histórico do git. Só foi marcado `[ X ]` o que existe de fato no código. Itens apenas esboçados (arquivo vazio, estilos comentados) ficam `[   ]`.

## Índice e andamento

| # | Feature | Branch sugerida | Situação |
|---|---------|-----------------|----------|
| 01 | [Fundação do projeto](01-project-foundation.md) | feature/project-foundation | Concluída |
| 02 | [i18n e rotas por idioma](02-i18n-and-language-routing.md) | feature/i18n-language-routing | Parcial |
| 03 | [Layout e navegação](03-layout-and-navigation.md) | feature/sidebar-layout | Parcial |
| 04 | [Tema e acessibilidade](04-theme-and-accessibility.md) | feature/theme-accessibility | Parcial |
| 05 | [Camada de dados e mock de API](05-data-layer-mock-api.md) | feature/mock-api | Pendente |
| 06 | [Estante e livros](06-shelf-books.md) | feature/shelf-books | Pendente |
| 07 | [Busca, filtros e favoritos](07-search-filter-favorites.md) | feature/search-favorites | Pendente |
| 08 | [Acompanhamento de leitura e metas](08-reading-tracking-goals.md) | feature/reading-goals | Pendente |
| 09 | [Adicionar livro e escrita](09-add-book-and-writing.md) | feature/add-book-writing | Pendente |
| 10 | [Publicação, versões e volumes](10-publishing-versions-volumes.md) | feature/publishing-volumes | Pendente |
| 11 | [Comunidade](11-community.md) | feature/community | Pendente |
| 12 | [PDF: envio e leitor](12-pdf-upload-reader.md) | feature/pdf-upload-reader | Pendente |
| 13 | [Moderação, reportes e remoção](13-moderation-reports-removal.md) | feature/moderation-removal | Pendente |
| 14 | [Contas, notificações e Sobre](14-accounts-notifications-about.md) | feature/accounts-notifications | Pendente |
| 15 | [Qualidade e ferramentas](15-quality-tooling.md) | feature/quality-tooling | Parcial |

Ordem recomendada: 01 → 05 → 03 → 02 → 04 → 06 → 07 → 08 → 14 → 09 → 12 → 10 → 11 → 13, com 15 em paralelo.
