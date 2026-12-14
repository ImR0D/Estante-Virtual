# Changelog das especificações

> Registra toda alteração na constituição, na stack e nas especificações. Regras de uso estão no [AGENTS.md](../AGENTS.md).

## 2026-12-14 10:24 — Criação da constituição e da stack
Criadas a pasta `constitution` com CONSTITUTION.md, STACK.md e este CHANGELOG.md. Definidos princípio de qualidade profissional, regras de qualidade de código, i18n (pt-BR e en), fluxo Git com Conventional Commits, evolução MVP com mock de API para backend .NET 10 e PostgreSQL, e stack inicial Angular CLI 19.2.5.

## 2026-12-14 10:24 — Regra de changelog propagada aos agentes
AGENTS.md e README.md passaram a exigir que todo agente registre no CHANGELOG.md qualquer alteração de constituição, stack ou especificações, com data/hora, título e descrição resumida.

## 2026-12-14 10:27 — README alinhado à constituição
Escopo do MVP passou a prever mock de API e i18n (pt-BR e en); backend real movido para Fase 2; persistência local substituída pelo mock; adicionados requisitos não funcionais de i18n e qualidade de código; questão em aberto de persistência trocada pela escolha do mock e contrato da API.

## 2026-12-14 10:29 — Código em inglês e i18n em toda a interface
Constituição (seção 7), README e STACK definem que todo código, comentários, commits e branches são em inglês, sem mistura com português, e que toda a interface é acoplada ao i18n (nenhum texto fixo; novo texto só pronto com pt-BR e en). Removida a questão em aberto sobre idioma dos identificadores.

## 2026-12-14 10:42 — Skills /commit e /code-review
Criada a pasta `skills` com `/commit` (commits separados por contexto, em worktrees/branches `feature/nome-com-hifen`, verificação de atualização da branch antes do sync) e `/code-review` (revisão após o envio: conformidade com constituição e especificação, erros e compilação; somente relata). Constituição (seção 8), AGENTS.md e README atualizados com as referências.

## 2026-12-14 10:45 — Skill /code-review renomeada
A skill `/code-review` foi renomeada para `/feature-review-constitution` (pasta `skills/feature-review-constitution`). Atualizadas as referências em AGENTS.md, README.md, constituição (seção 8) e na skill /commit. Entradas anteriores do changelog preservam o nome antigo por serem histórico.

## 2026-12-14 10:55 — Exceção EX01: template padrão do Angular
Registrada na constituição (seção 12) a exceção EX01: o template padrão gerado pelo Angular CLI, no primeiro commit real da aplicação, é isento das regras de i18n e de limpeza do scaffold. Vale só para esse commit; os módulos serão definidos em sequência e substituirão o template.

## 2026-12-14 12:53 — Decisão de i18n: localização nativa do Angular
Registrada a decisão, já implementada na branch `feature/i18n-setup`, de usar a localização nativa do Angular (pacote de localização oficial) em vez de biblioteca de terceiros, resolvendo a decisão pendente "Biblioteca de i18n do Angular" da STACK. A aplicação é compilada uma vez por idioma, com arquivos de tradução no formato XLIFF 2 na pasta de traduções do projeto e extração automática que mescla as traduções existentes. Idioma-fonte: en-US; idiomas com tradução: pt-BR e es. Pontos **[a confirmar]**: (1) a constituição define pt-BR como padrão e en como segundo idioma, mas o idioma-fonte implementado é en-US; (2) o idioma es não consta na constituição; (3) como a troca de idioma é feita por build separado, a regra de mudar o idioma "sem recarregar" (seção 7) precisa ser reavaliada. STACK e constituição ainda não foram alteradas.

## 2026-12-14 12:54 — STACK atualizada com a decisão de i18n
A STACK passou a registrar a localização nativa do Angular como biblioteca de i18n (build por idioma, traduções em XLIFF 2) e os idiomas implementados (fonte en-US; traduções pt-BR e es), ambos marcados **[a confirmar]**. A decisão pendente "Biblioteca de i18n do Angular" foi substituída pela pendência de confirmar idioma-fonte, inclusão do es e a troca de idioma com builds separados. A constituição não foi alterada.

## 2026-12-14 12:56 — Espanhol (es) adicionado como idioma da interface
Constituição (seção 7, itens 1 e 3) passou a prever o espanhol (es) como terceiro idioma, além de pt-BR (padrão) e en; todo texto novo só está pronto quando existir em pt-BR, en e es. README (requisito de interface multilíngue e requisitos não funcionais), STACK (linha de internacionalização, idiomas implementados e decisões pendentes) e a skill /feature-review-constitution (verificação de i18n) foram alinhados. Permanecem **[a confirmar]** o idioma-fonte en-US versus o padrão pt-BR e a troca de idioma com builds separados.

## 2026-12-14 12:58 — Inglês definido como idioma padrão
Constituição (seção 7, item 1), README e STACK passaram a definir o inglês (en) como idioma padrão da interface; português (pt-BR) e espanhol (es) serão selecionáveis pelo usuário por meio de um seletor de idioma na interface, a ser entregue posteriormente. Isso alinha a especificação ao idioma-fonte já implementado (en-US) e substitui a definição anterior de pt-BR como padrão. Permanecem **[a confirmar]**: se o código do idioma padrão é en ou en-US, e como o seletor conciliará a troca de idioma com builds separados por idioma.

## 2026-12-14 13:00 — Código do idioma padrão definido como en-US
Constituição (seção 7, itens 1 e 3), README, STACK e a skill /feature-review-constitution passaram a definir o código do idioma padrão como en-US (inglês americano), também idioma-fonte dos textos; os textos novos só estão prontos quando existirem em en-US, pt-BR e es. Removida da STACK a pendência sobre o código do idioma (en ou en-US). Permanece pendente como o seletor de idioma conciliará a troca com builds separados por idioma.

## 2026-12-14 13:02 — Seletor de idioma definido; idioma passa a ser escolha do usuário
Constituição (seção 7) passou a definir o idioma como escolha do usuário, com execução padrão em en-US: a restrição de trocar o idioma "sem recarregar" foi removida (a troca pode recarregar a aplicação, sem perda de dados). Adicionado o item 7 com o comportamento do seletor: opções en-US, pt-BR e es identificadas pelo próprio nome, visível em qualquer tela e operável por teclado; primeira execução sempre em en-US, ignorando o idioma do navegador; escolha do usuário lembrada nas visitas seguintes; fallback para en-US quando faltar tradução. README e STACK alinhados; a pendência da STACK foi reformulada para definir como a escolha será lembrada e aplicada com builds por idioma. Marcados **[a confirmar]**: persistência da escolha no mesmo navegador e a garantia de não perder dados do usuário na troca.

## 2026-12-14 13:08 — Idioma definido por rota e seletor na barra de configurações
Constituição (seção 7, item 7) reescrita: o idioma é escolhido por ação na barra de configurações do menu da aplicação e definido pela rota (prefixo /ptBR para pt-BR, /es para espanhol; sem prefixo, o padrão en-US). A escolha não é salva no cliente; cada idioma é servido pelo seu próprio build e a troca leva à rota do novo idioma, recarregando a aplicação. Removidas a persistência no navegador e a regra do idioma do navegador. README e STACK alinhados; a pendência da STACK passou a ser a publicação dos builds sob as rotas por idioma. Marcados **[a confirmar]**: manter a mesma tela ao trocar de idioma e a perda de rascunhos de formulário na recarga.

## 2026-12-14 13:21 — Códigos de idioma com hífen (en-US, pt-BR, es-ES) e redirecionamento
Constituição (seção 7), README, STACK e a skill /feature-review-constitution passaram a usar o padrão com hífen para todos os códigos de idioma: en-US, pt-BR e es-ES (o espanhol deixa de ser "es"). As rotas por idioma passam a ser /pt-BR e /es-ES (substituindo /ptBR e /es), e a rota sem prefixo continua em en-US. Definido que uma rota com idioma sem tradução (ex.: /fr) é redirecionada para a rota padrão, em en-US. Atenção: a configuração do projeto ainda usa "es" e os arquivos de tradução correspondentes, e precisará ser alinhada a es-ES e aos prefixos de rota.

## 2026-12-14 13:39 — Redirecionamento preserva a rota; publicação por idioma em servidores próprios
Constituição (seção 7, item 7) passou a definir que, quando a rota indicar um idioma sem tradução, a aplicação redireciona para o idioma padrão preservando o restante da rota (ex.: fr-FR/book passa a en-US/book), e que cada idioma é um build publicado em servidor próprio (contêineres Docker ou equivalentes), com a troca de idioma feita pela aplicação alterando a rota para o servidor correspondente. STACK atualizada com a linha de publicação por idioma e com a pendência reformulada (roteamento de cada prefixo ao seu servidor). O atributo lang do documento fica sem restrição na especificação: a aplicação o define e informa, inclusive o padrão. Marcado **[a confirmar]**: se a rota padrão é exibida com ou sem o prefixo en-US.

## 2026-12-14 14:36 — Códigos de idioma reduzidos ao prefixo (en, pt, es)
Constituição (seção 7), README, STACK e a skill /feature-review-constitution passaram a usar somente o prefixo do idioma, em minúsculas, sem hífen nem região: en (inglês americano, padrão), pt (português) e es (espanhol). Rotas por idioma passam a ser /pt e /es, e o exemplo de redirecionamento passa a ser fr/book para en/book. Entradas anteriores deste changelog preservam os códigos antigos por serem histórico. Atenção: a configuração do projeto (angular.json, arquivos de tradução e nomes de configuração de build) usa outros códigos e precisará ser alinhada a en, pt e es.

## 2026-12-14 14:37 — Rota padrão aceita /en ou nenhum prefixo
Constituição (seção 7, itens 2 e 7) e STACK passaram a definir que a rota do idioma padrão pode ser usada com o prefixo /en ou sem prefixo, com o mesmo resultado (inglês, en). Removida a marcação [a confirmar] sobre o prefixo da rota padrão; a pendência da STACK passou a considerar essa equivalência no roteamento.

## 2026-12-14 14:46 — /commit passa a mesclar na main após revisão aprovada
A skill /commit ganhou o passo 10: depois da revisão com /feature-review-constitution, cada feature cujo veredito for "aprovada" (sem problemas de qualquer severidade, sem erros de compilação nem divergências com a constituição ou a especificação) é mesclada localmente na main, com commit de merge sem fast-forward. Não mescla com "aprovada com ressalvas" ou "reprovada", para em caso de conflito ou de alterações não commitadas na main, e não envia a main ao remoto nem apaga branches e worktrees sem pedido explícito. Constituição (seção 8, item 2) e AGENTS.md alinhados; a mesclagem manual por pull request continua permitida. A skill /feature-review-constitution continua proibida de integrar branches.

## 2026-12-14 14:49 — Lint e formatação não bloqueiam até a ferramenta ser definida
A skill /feature-review-constitution (passo 3), a constituição (seção 4, item 4) e a STACK passaram a prever que, enquanto nenhuma ferramenta de lint e formatação for definida na stack, a verificação não bloqueia e as alterações passam (apenas observação, não problema). Definida a ferramenta, o código deve seguir a formatação dela, e o desvio é apontado como violação da constituição, impedindo o veredito "aprovada". Ferramenta definida mas não instalada continua sendo limitação. Interpretação adotada para "abrir a exceção": o desvio é registrado como violação na revisão [a confirmar] se a intenção era registrar uma exceção na seção 12 da constituição.
