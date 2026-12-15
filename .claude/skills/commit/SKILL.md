---
name: commit
description: Cria commits adequados separados por contexto, cada um em uma worktree/branch feature/<nome-da-funcionalidade>, e sincroniza com o repositório remoto após verificar se a branch está atualizada. Use quando o desenvolvedor chamar /commit.
---

# /commit

Skill do projeto estante-virtual. Subordinada à [constituição](../../constitution/CONSTITUTION.md) e ao [AGENTS.md](../../AGENTS.md).

## Objetivo

Criar o commit mais apropriado para o trabalho pendente, **separando por contexto**: cada commit contém somente arquivos e trechos relacionados entre si. Esta skill **apenas versiona** o código escrito pelo desenvolvedor; nunca cria, altera nem corrige código.

## Quando usar

Somente quando o desenvolvedor chamar `/commit`. A chamada autoriza commit e sincronização (push) das branches de feature e, **somente quando a revisão aprovar, com ou sem ressalvas** (passo 10), a mesclagem local da feature na `main`; nada além disso.

## Passos

1. **Ler o estado:** identificar tudo o que está modificado, novo ou removido. Se não houver alterações, informar e encerrar.
2. **Agrupar por contexto:** dividir as alterações em grupos coerentes (uma funcionalidade, uma correção, uma documentação, uma configuração). Arquivos sem relação não entram no mesmo commit. Se um mesmo arquivo mistura contextos, separar por trechos.
3. **Nomear a funcionalidade:** dar a cada grupo um nome curto, em inglês, minúsculo, com palavras separadas por hífen. A branch é `feature/` + nome (exemplo: `feature/book-form`).
4. **Isolar em worktree:** cada contexto é commitado em sua própria worktree, vinculada à sua própria branch de feature. Se a branch ou a worktree já existir para aquele contexto, reutilizá-la. Nunca commitar direto na `main`.
5. **Verificar se está atualizado (antes de qualquer sync):** consultar o remoto e comparar a branch correspondente com sua versão remota e com a `main`.
   - Se estiver atrasada, trazer as atualizações antes de seguir.
   - Se houver conflito, **parar** e relatar ao desenvolvedor; não resolver sozinho nem forçar.
6. **Commitar:** adicionar somente os arquivos/trechos do contexto e criar o commit conforme as regras abaixo. Repetir para cada contexto.
7. **Sincronizar:** só depois da verificação do passo 5, enviar cada branch ao remoto. Proibido forçar envio (force push).
8. **Relatar:** listar, por contexto, a branch, a worktree, o commit criado e o resultado do sync (e, após o passo 10, o resultado da mesclagem em cada branch).
9. **Acionar revisão:** ao terminar o envio, chamar [/feature-review-constitution](../feature-review-constitution/SKILL.md) para cada branch enviada.
10. **Mesclar na `main` (somente se aprovada):** para cada branch cujo veredito for **aprovada** ou **aprovada com ressalvas**, sem problema bloqueante, sem erro de compilação e sem violação da constituição, mesclar a feature na `main` (as ressalvas, como sugestões e problemas não bloqueantes, são relatadas ao desenvolvedor, mas não impedem a mesclagem):
    - Condições: a revisão cobriu a versão exata enviada; a `main` está atualizada com o remoto; o diretório da `main` não tem alterações não commitadas (se tiver, parar e relatar, sem descartar nada).
    - Mesclagem local com commit de merge (sem fast-forward), mensagem `Merge feature/<nome>`, na ordem em que as branches foram revisadas.
    - Se houver conflito, **parar** e relatar; não resolver sozinho. Veredito "reprovada": **não mesclar**, e relatar o motivo. Ao mesclar com ressalvas, listar as ressalvas no relatório final.
    - Não enviar a `main` ao remoto, não apagar branches nem worktrees: isso só ocorre com pedido explícito do desenvolvedor.

## Regras da mensagem de commit

- Padrão Conventional Commits, **em inglês**: tipo, escopo opcional e resumo curto no imperativo (tipos: feat, fix, docs, refactor, style, chore, build, ci, test).
- Resumo com até cerca de 72 caracteres, sem ponto final.
- Corpo opcional explicando o *porquê*, quando não for óbvio.
- Uma única intenção por commit.
- Sem misturar português e inglês.

## Proibições

- Commitar arquivos que provavelmente contêm segredos (credenciais, variáveis de ambiente) ou arquivos gerados (dependências, saída de build).
- Commitar direto na `main` (a `main` só recebe commits de merge, e apenas conforme o passo 10), forçar envio, reescrever histórico publicado, pular verificações do repositório.
- Mesclar feature com veredito "reprovada", ou sem a revisão ter sido feita.
- Resolver conflitos ou erros alterando código.

## Registro

Se esta skill for criada ou alterada, registrar no [CHANGELOG.md](../../constitution/CHANGELOG.md).
