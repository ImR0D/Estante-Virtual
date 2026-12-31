---
name: feature-review-constitution
description: OBSOLETA. Antiga revisão de feature; não usar até ser redefinida.
---

# /feature-review-constitution

> **Obsoleta.** Não é mais chamada pela [/commit](../commit/SKILL.md) e não deve ser usada até o desenvolvedor redefini-la. O conteúdo abaixo é mantido apenas como referência.

Skill do projeto estante-virtual. Subordinada à [constituição](../../constitution/CONSTITUTION.md) e ao [AGENTS.md](../../AGENTS.md).

## Objetivo

Revisar por completo uma feature depois que ela foi commitada e enviada ao repositório, respondendo: **está de acordo com a constituição e as especificações? Há erros ou problemas de compilação?**

Esta skill **somente revisa e relata**. Nunca escreve, altera ou corrige código; os achados são entregues ao desenvolvedor, que corrige à mão.

## Quando usar

- Automaticamente, ao final do [/commit](../commit/SKILL.md), uma vez para cada branch `feature/...` enviada.
- Manualmente, quando o desenvolvedor chamar `/feature-review-constitution` (opcionalmente informando a branch).

## Passos

1. **Delimitar o alvo:** identificar a branch da feature e todas as alterações dela em relação à `main`.
2. **Ler as referências:** constituição, stack, README (requisitos e regras de negócio) e o AGENTS.md.
3. **Verificar compilação e qualidade automática:** executar a compilação do projeto e as verificações de lint e formatação definidas na stack. Registrar qualquer erro ou aviso relevante, com arquivo e local. Lint e formatação: enquanto a stack não definir nenhuma ferramenta, essa verificação não bloqueia e as alterações passam (registrar apenas como observação, nunca como problema). A partir do momento em que a stack definir a ferramenta, executá-la e exigir que o código siga a formatação dela; código fora da formatação é apontado como violação da constituição (seção 4, item 4) e impede o veredito "aprovada". Se a ferramenta estiver definida mas não instalada, informar como limitação, não como aprovação.
4. **Revisar conformidade com a constituição**, item a item:
   - Tipagem estrita, sem `any` ou equivalente.
   - Clean Code e SOLID.
   - Todo código em inglês, sem mistura com português.
   - Interface totalmente acoplada ao i18n: nenhum texto fixo; textos existentes em en, pt e es.
   - Branch e commits no padrão (branch `feature/nome-com-hifen`; Conventional Commits em inglês; um contexto por commit).
   - Uso do mock de API conforme a fase atual, sem decisões que contrariem a stack.
   - Responsividade, acessibilidade básica, estados vazios e mensagens de erro claras.
5. **Revisar conformidade com a especificação:** a feature cumpre os requisitos (RFxx), regras de negócio (RNxx) e critérios de aceite relacionados? Apontar o que falta e o que foi feito fora do especificado.
6. **Procurar defeitos:** erros de lógica, casos de borda, tratamento de falhas, código morto, duplicação, segredos expostos e riscos de segurança.
7. **Emitir o relatório.**

## Relatório

Entregar ao desenvolvedor, em português:

- **Veredito:** aprovada, aprovada com ressalvas ou reprovada.
- **Compilação e verificações automáticas:** resultado e limitações.
- **Conformidade com a constituição:** lista de itens atendidos e violados.
- **Conformidade com a especificação:** requisitos atendidos, pendentes e fora do escopo.
- **Problemas encontrados:** cada um com severidade (bloqueante, importante, sugestão), local (arquivo e linha) e explicação do que está errado e por quê. Sem trechos de código corrigido.
- **Ambiguidades ou lacunas na especificação** descobertas durante a revisão, sugerindo ajuste de documentação quando for o caso.

## Proibições

- Alterar código, aplicar correções ou sugerir trechos de código.
- Aprovar sem ter lido as referências e sem verificar a compilação.
- Integrar ou apagar branches.

## Registro

Se esta skill for criada ou alterada, ou se a revisão levar a mudança em especificações, registrar no [CHANGELOG.md](../../constitution/CHANGELOG.md).
