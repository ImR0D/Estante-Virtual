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

## 2026-12-15 10:00 — Escopo ampliado: tipos de livro, escrita, comunidade e menu
Constituição: propósito ampliado (escrever e publicar livros da comunidade); seção 6 ganhou o item 5 (MVP amplo, com backend simulado pelo mock); seção 7 define que o i18n vale só para a aplicação, não para o conteúdo dos livros; seção 11 ganhou questões em aberto (moderação e etapa Autoral); nova seção 13 define tipo pelo ISBN (sem ISBN = comunitário, com ISBN = autoral), ISBN só em Adicionar um livro, livro personalizado com gênero (lista padronizada) e descrição (substitui categoria), rascunho com visibilidade livre, publicação irreversível com modal de confirmação, remoção completa com confirmação por e-mail, moderação a confirmar, etapa Autoral como ideia futura e estrutura do menu. README: escopo do MVP ampliado (contas, favoritos, metas, escrita, comunidade, menu), autenticação e leitura de conteúdo removidas do fora de escopo, novos RF11 a RF21 e RN07 a RN12, modelo de dados e telas atualizados, seção do menu de navegação e novas questões em aberto. STACK: pendência de autenticação e e-mail. Pontos [a confirmar]: papel do ISBN para usuário comum no MVP, categorias do menu Mais, itens do menu mobile, moderação, idioma do conteúdo, efeito da remoção nas estantes de terceiros.

## 2026-12-15 10:20 — Moderação e responsabilidade do autor definidas
Constituição (seção 13, item 7) e README (RN09) passaram a registrar: o autor é totalmente responsável pelo conteúdo publicado e sempre identificado pela conta; aceite dos termos de uso a cada publicação; botão de denúncia em todo livro da comunidade; remoção pela administração com registro de quem removeu e do motivo. A revisão jurídica prévia foi descartada. Removida a marcação [a confirmar] desse item; permanecem em aberto o texto dos termos de uso e o fluxo detalhado de denúncia (README, questões em aberto).

## 2026-12-15 10:45 — Pendências fechadas: ISBN, remoção, colaboração, versões e idioma
ISBN não existe no MVP: todo livro é comunitário e o campo entra só com a etapa Autoral (constituição, seção 13, itens 1 e 2; RF13, RN07). Remoção pelo autor apaga o conteúdo e deixa nas estantes de terceiros um marcador "Livro removido pelo autor" que preserva status, nota e histórico (constituição item 6; RN10). Rascunho passa a ter colaboradores (ler ou ler e alterar), n versões editadas registradas, publicação como versão final única e imutável, nova versão para alterar um livro publicado e volumes, todos a confirmar nos detalhes (constituição item 5.4; RF22 a RF24; RN12; modelo de dados). Idioma do conteúdo passa a ser obrigatório no livro comunitário, para filtro na busca (RF25), sem afetar o i18n da aplicação. Livros só entram na estante de terceiros depois de publicados [a confirmar]. Novas questões em aberto: relação entre versões e volumes, poderes dos colaboradores e cadastro privado sem ISBN.

## 2026-12-15 11:10 — Versões, histórico de alterações e volumes definidos
Constituição (seção 13, itens 5.4 a 5.6) e README (RF23, RF24, RF26, RN12, RN13, modelo de dados): a nova versão substitui a anterior como principal (a última é sempre a principal); lista de versões com comparação de trechos, vermelho para remoção e verde escuro para adição, no estilo do GitHub com adaptações; livros só entram na estante de terceiros depois de publicados e imutáveis; volumes e versões diferentes são tratados como volumes, publicações normais com título, descrição e gênero(s) próprios, associadas a outro livro só pelo próprio autor, a partir de uma lista de publicados (nunca rascunhos). Removidas as marcações [a confirmar] correspondentes. Novas questões em aberto: efeito da nova versão sobre quem já tem o livro (nota e resenha) e ordem e desfazimento da associação de volumes.

## 2026-12-15 11:30 — Notificação de volumes, ordem dos volumes, publicação só pelo autor
Constituição (seção 13, itens 5.4, 5.6, 5.7 e 8) e README (RF27 a RF29, RN13, RN14, ideias futuras, questões em aberto): quem tem o volume anterior em Livros lidos recebe notificação de nova versão no novo volume, e quem não leu não recebe; volumes têm ordem ordinal de 1 a n, com indicativo (Volume 1, Volume 2) discreto no rodapé da capa só a partir do segundo volume; somente o autor publica, colaboradores só leem ou alteram; todo livro publicado é público, sem exceção; compra, licença ou assinatura mensal ficam como sugestão posterior fora do MVP. Pendente: conciliar o cadastro de livro físico para controle pessoal com a regra de publicação sempre pública; coautoria; desfazer associação e reordenar volumes.

## 2026-12-15 11:50 — Livros só digitais, coautoria, ordem dos volumes, termo e reporte de problema
Constituição (seção 13, itens 1, 2, 5.6 e 7) e README (RF13, RF30, RF31, RN09, questões em aberto): não há livros físicos, só versão digital (PDF ou escrito no app), e Adicionar um livro passa a ser o envio de PDF, com ISBN apenas na etapa Autoral; quem altera o rascunho recebe coautoria; volumes seguem a ordem de criação, sem reordenação, e toda nova versão é controlada por volumes (notificação só para novos volumes); o autor assina o termo de uso a cada publicação; botão Reportar um problema no topo, acima da capa, com opção de alertar o autor/editora (lista de problemas visível a eles) ou denunciar à plataforma, com remoção pela administração registrada. Resolvida a pendência do cadastro de livro físico.

## 2026-12-15 12:15 — Pendências fechadas: reporte, contribuições, PDF e sugestões de melhoria
Constituição (seção 13, itens 3, 5.6 e 7) e README (RF08 e RN03 adiados, RF30 a RF33, RN10, RN15, modelo de dados, questões em aberto, nova seção 11): reporte com título e descrição livres, autor pode responder sem status de resolvido; notas e resenhas adiadas, e removidas do modelo de dados e do marcador de livro removido; associação de volume imutável; coautoria exibida como Contribuições abaixo do nome do autor em todas as páginas; limite de PDF de 20 MB (comunitário) e 40 MB (autor/editora, a confirmar); Escrever um livro (rascunho de ideias) distinto de Adicionar um livro (a partir de PDF). Criada a seção Sugestões de melhoria do processo (notas e resenhas, termos de uso, status e motivos de denúncia, monetização). O conteúdo dos menus de desktop e mobile fica para depois de fechadas as demais pendências.

## 2026-12-15 12:30 — Limite de PDF por fase e gestão de contribuintes
Constituição (seção 13, item 7) e README (RF31, RF32, questões em aberto): limite de PDF de 20 MB para todos no MVP, passando a 20 MB para o geral e 40 MB para editoras com a etapa Autoral; somente o autor do rascunho adiciona e remove coautores/contribuintes. Removidas as marcações [a confirmar] e as questões correspondentes. O conteúdo dos menus fica para a última etapa de validação.

## 2026-12-15 12:40 — Leitor de PDF embutido e validação total do envio
Constituição (seção 13, item 7) e README (RF34, RF35, questões em aberto): o PDF é lido em leitor embutido e o envio valida tipo real, tamanho, integridade e proteção por senha, recusando com mensagem clara. Removida a questão em aberto correspondente. Resta em aberto apenas o conteúdo dos menus, para a última etapa de validação.

## 2026-12-15 13:00 — Menu: Comunidade no sidebar, sem estatísticas e tema, item único Adicionar livro
Constituição (seção 13, itens 2, 7 e 9) e README (escopo, RF33, seção 6, questões em aberto): Livros da comunidade fica no item Comunidade do sidebar, e Mais opções não contém nada da Comunidade; removidas estatísticas e tema (registrados como fora do escopo); Preferências passa a ter só idioma e acessibilidade; Escrever um livro e Adicionar um livro viram o item único Adicionar livro, com as opções Escrever rascunho e Adicionar arquivo, na categoria Criação de Mais opções; a barra do mobile aceita até 6 itens. Pendente: qual item sai da barra mobile (são 7 com Mais opções) e a validação final do menu.

## 2026-12-15 13:10 — Adicionar livro no menu gaveta da Comunidade
Constituição (seção 13, item 9) e README (seção 6): o item Comunidade do sidebar abre um menu gaveta com Livros da comunidade, Adicionar livro (Escrever rascunho ou Adicionar arquivo) e Meus livros criados [a confirmar]; a categoria Criação saiu de Mais opções, que não contém nada da Comunidade.

## 2026-12-15 13:20 — Comunidade, editora e Autoria em menu gaveta
Constituição (seção 13, item 9) e README (seção 6): tudo o que for de Comunidade, editora ou Autoria fica em menu gaveta; o item Autoria (etapa futura) segue o mesmo padrão da Comunidade. Meus livros criados deixou de ser [a confirmar].

## 2026-12-15 13:30 — Metas de leitura em Mais opções no mobile
Constituição (seção 13, item 9) e README (seção 6): na barra do mobile (6 itens: Continuar lendo, Livros lidos, Favoritos, Comunidade, Buscar livros e Mais opções), Metas de leitura passa para Mais opções; no desktop continua no sidebar. Resolvida a questão em aberto da distribuição do menu mobile; resta a validação final do menu.

## 2026-12-15 14:00 — Validação final do menu: gavetas, menu superior e tema
Constituição (seção 13, itens 2, 7 e 9) e README (escopo, RF13, RF14, RF32, RF33, RF36, RF37, RN07, seção 6, questões em aberto): o sidebar passa a ter Estante (gaveta: Todos os livros, Buscar livros), Leituras (gaveta: Continuar lendo, Quero ler, Livros lidos, Metas de leitura), Favoritos, Comunidade (gaveta: Livros da comunidade, Adicionar livro, Meus rascunhos, Minhas publicações) e Mais opções com Sobre (versão, créditos e ajuda); Adicionar livro abre modal com Escrever um novo livro e Adicionar arquivo PDF; novo menu superior com notificações, configurações (idioma e acessibilidade) e alternância de tema escuro/claro (o tema volta ao escopo, revertendo a exclusão anterior); barra do mobile com 5 itens; Meus livros criados substituído por Meus rascunhos e Minhas publicações. Menu validado, sem pendências.

## 2026-12-15 14:20 — Especificação do tema claro/escuro e Mais opções extensível
Constituição (seção 10 e seção 13, item 9) e README (escopo, RF38, questões em aberto, seção 6): o tema claro e escuro entra no escopo, alternado pelo usuário no menu superior, com contraste legível nos dois e rótulo traduzido; Mais opções é mantido com Sobre e aberto a novos itens. Pontos [a confirmar]: tema padrão na primeira visita, persistência da escolha (a constituição proíbe guardar o idioma no cliente) e aplicação ao leitor de PDF.

## 2026-12-15 14:35 — Tema: padrão escuro, preferências em banco e leitor de PDF
Constituição (seção 10), README (RF38, questões em aberto) e STACK (decisões pendentes): o tema padrão é escuro; a escolha do usuário é gravada nas preferências do usuário em banco de dados, em tabela a criar posteriormente (Fase 2; no MVP, simulada pelo mock); o leitor de PDF embutido segue o tema escolhido; o idioma continua definido pela rota e fora das preferências. Removidos os [a confirmar] do tema. Novas questões: outras preferências na tabela e tema de visitante sem conta.

## 2026-12-15 14:45 — Visitante com tema escuro e acessibilidade nas preferências
Constituição (seção 10), README (RF38, questões em aberto) e STACK: o visitante sem conta vê o tema escuro padrão; as preferências do usuário em banco passam a incluir a acessibilidade, além do tema. Nova questão em aberto: quais opções de acessibilidade existem.

## 2026-12-15 14:55 — Opções de acessibilidade definidas
Constituição (seção 10) e README (RF39): as configurações passam a oferecer tamanho da fonte, alto contraste, redução de animações e espaçamento de texto, gravados nas preferências do usuário; detalhamento e esforço adicional ficam para depois. Removida a questão em aberto correspondente.

## 2026-12-15 15:05 — Pendências gerais adiadas
Constituição (seção 6, item 3) e README (questões em aberto): serão criadas interfaces de abstração e contratos esperados da API real, sem definição por ora (ferramenta do mock a definir); a lista de gêneros será tratada na constituição do banco de dados; a importação de dados de API externa (ISBN) segue a definir.

## 2026-12-15 15:40 — /commit mescla também com veredito "aprovada com ressalvas"
A skill /commit (passo 10, "Quando usar" e proibições), o AGENTS.md e a constituição (seção 8, item 2) passaram a permitir a mesclagem local na main quando a revisão der "aprovada" ou "aprovada com ressalvas", desde que não haja problema bloqueante, erro de compilação nem violação da constituição; as ressalvas são listadas no relatório. Veredito "reprovada", conflito, main desatualizada ou alterações não commitadas na main continuam impedindo a mesclagem.

## 2026-12-15 16:00 — Especificação de tarefas por feature
Criada a pasta `tasks` com um índice (README.md) e 15 arquivos de feature, cada um com afazeres em caixas `[   ]` (não implementado) e `[ X ]` (implementado). A situação foi verificada por leitura do código existente: fundação, i18n (infraestrutura), esqueleto do menu lateral, paleta de tema e testes básicos marcados como feitos; o restante pendente. Nenhum código foi gerado ou alterado.

## 2026-12-15 16:30 — Skill /tasks e marca [detalhar]
Criada a skill `/tasks` (pasta `skills/tasks`), que lista as tarefas de `tasks/` em tabelas (Feature, Descrição de implementação, Status), divididas em implementadas, não implementadas e pendentes de detalhamento/especificação, com opção de filtrar por uma feature. Introduzida a marca `**[detalhar]**` nas tarefas sem especificação suficiente (mock, contrato da API, autenticação, lint/formatação, gêneros, termos de uso, roteamento por idioma, regra de duplicidade, acessibilidade) e documentada na legenda de `tasks/README.md`. AGENTS.md e README.md listam a nova skill.

## 2026-12-15 17:00 — /tasks aceita filtro por categoria
A skill `/tasks` passou a aceitar uma categoria (implementadas, não implementadas ou pendentes de detalhamento), sozinha ou combinada com a feature (ex.: `/tasks 02 não implementadas`). Sem categoria, o comportamento anterior é mantido e as três categorias são exibidas.

## 2026-12-31 09:35 — /commit passa a commitar apenas na branch dev
A skill /commit deixa de criar branches por contexto, worktrees e mesclagens na main: faz um único commit na branch `dev`, com fetch, pull e push antes e depois. A mensagem usa tipo em inglês e texto em pt-BR, com detalhamento em lista. O único bloqueio é erro de compilação ou de debug. A /feature-review-constitution fica obsoleta. Atualizados a constituição (seções 4, 7 e 8), AGENTS.md, README.md e as tarefas.

## 2026-12-31 09:55 — /commit isola a documentação em commit próprio
Na skill /commit e na constituição (seção 8), alterações em skills, CHANGELOG, constituição e documentação passam a ir em um commit `docs` separado do código, na mesma branch `dev`.

## 2026-12-31 10:07 — /tasks agrupa o relatório por feature
A skill /tasks troca as tabelas por categoria por um bloco por feature, com ícones de status: ✅ implementada, ⬜ não implementada e ⚠️ pendente de definição.

## 2026-12-31 10:16 — /commit confere tarefas e /tasks aceita várias features
A /commit passa a conferir as tarefas, marcar as atendidas e registrar extras em `tasks/00-out-of-scope.md`. A /tasks exibe o bloco `00 - Fora de Escopo (Extras)` apenas na chamada global e aceita várias features separadas por vírgula, na ordem digitada. Atualizados a constituição (seção 8), AGENTS.md e tasks/README.md.

## 2026-12-31 10:30 — /feature-review-constitution vira /mentor
A skill obsoleta de revisão foi renomeada e reescrita como /mentor: guia opcional sobre o código do desenvolvedor, com foco em organização e desempenho, que informa as tarefas atendidas sem marcá-las. Registrada a exceção EX02 (sugestões em linguagem natural, sem código). Atualizados a constituição (seções 3, 8 e 12), AGENTS.md e README.md.

