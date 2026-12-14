---
name: commit
description: Cria commits adequados separados por contexto, cada um em uma worktree/branch feature/<nome-da-funcionalidade>, e sincroniza com o repositório remoto após verificar se a branch está atualizada. Use quando o desenvolvedor chamar /commit.
---

# /commit

Skill do projeto estante-virtual. Subordinada à [constituição](../../constitution/CONSTITUTION.md) e ao [AGENTS.md](../../AGENTS.md).

## Objetivo

Criar o commit mais apropriado para o trabalho pendente, **separando por contexto**: cada commit contém somente arquivos e trechos relacionados entre si. Esta skill **apenas versiona** o código escrito pelo desenvolvedor; nunca cria, altera nem corrige código.

## Quando usar

Somente quando o desenvolvedor chamar `/commit`. A chamada autoriza commit e sincronização (push) das branches de feature, e nada além disso (nunca integrar à `main`).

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
8. **Relatar:** listar, por contexto, a branch, a worktree, o commit criado e o resultado do sync.
9. **Acionar revisão:** ao terminar o envio, chamar [/feature-review-constitution](../feature-review-constitution/SKILL.md) para cada branch enviada.

## Regras da mensagem de commit

- Padrão Conventional Commits, **em inglês**: tipo, escopo opcional e resumo curto no imperativo (tipos: feat, fix, docs, refactor, style, chore, build, ci, test).
- Resumo com até cerca de 72 caracteres, sem ponto final.
- Corpo opcional explicando o *porquê*, quando não for óbvio.
- Uma única intenção por commit.
- Sem misturar português e inglês.

## Proibições

- Commitar arquivos que provavelmente contêm segredos (credenciais, variáveis de ambiente) ou arquivos gerados (dependências, saída de build).
- Commitar na `main`, forçar envio, reescrever histórico publicado, pular verificações do repositório.
- Resolver conflitos ou erros alterando código.

## Registro

Se esta skill for criada ou alterada, registrar no [CHANGELOG.md](../../constitution/CHANGELOG.md).
