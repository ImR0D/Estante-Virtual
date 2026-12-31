# Constituição do estante-virtual

> Documento de maior autoridade do projeto. Em caso de conflito com qualquer outra especificação, a constituição prevalece. Toda alteração aqui deve ser registrada no [CHANGELOG.md](CHANGELOG.md).

## 1. Propósito

O **estante-virtual** é uma aplicação para organizar a biblioteca pessoal de livros e para escrever, publicar e ler livros criados pela comunidade (ver seção 13). Visualmente, a estante será uma estante física, com livros animados. É também um projeto de **prática de programação**: o código é escrito manualmente pelo desenvolvedor, sem auxílio de IA.

## 2. Princípio central: qualidade profissional

O projeto é tratado como peça de portfólio. Toda decisão deve responder: *"isso seria aceitável em um produto profissional?"*. Quando houver conflito entre rapidez e qualidade, vence a qualidade.

## 3. Papel da IA

1. Agentes de IA **não geram, completam, sugerem nem corrigem código**, salvo a exceção EX02 (seção 12).
2. Agentes atuam somente sobre especificações: escrever, revisar, questionar e apontar lacunas.
3. Agentes só criam ou editam arquivos dentro de `.claude/`.
4. Todo agente deve ler o [AGENTS.md](../AGENTS.md) e esta constituição antes de agir.
5. Toda alteração de constituição, stack ou especificação feita por agente deve ser registrada no [CHANGELOG.md](CHANGELOG.md) (ver seção 9).

## 4. Princípios de qualidade de código (inegociáveis)

1. **Tipagem estrita:** proibido o tipo `any` ou equivalente que desligue a checagem de tipos; modo estrito sempre ativo, no frontend e no backend.
2. **Clean Code:** nomes claros e reveladores, funções e classes pequenas, sem duplicação, sem código morto, comentários só para explicar o *porquê*.
3. **SOLID:** responsabilidade única, dependência de abstrações e baixo acoplamento.
4. **Padronização automática:** lint e formatação recomendados. Enquanto a [STACK](STACK.md) não definir a ferramenta, nada é verificado; definida a ferramenta, o código deve seguir a formatação dela. O desvio não bloqueia o commit (seção 8).

## 5. Testes

- Política atual: **opcionais por ora**. Não há meta de cobertura.
- Recomenda-se testar regras de negócio críticas quando houver oportunidade de aprendizado.
- Esta política deve ser revisitada antes do início do backend.

## 6. Evolução arquitetural

1. **MVP:** frontend Angular consumindo um **mock de API** (ex.: json-server ou similar), simulando o backend futuro.
2. **Fase 2:** backend C# .NET 10 com Arquitetura Limpa e PostgreSQL.
3. Decisão assumida: a migração do mock para o backend real poderá exigir **reescrita**; não se deve complicar o MVP para evitar isso. Mesmo assim, o contrato esperado da API deve ser descrito nas especificações para reduzir retrabalho **[a confirmar]**. Decisão: serão criadas **interfaces de abstração e contratos** esperados da API real, que o mock e o backend implementarão; o detalhamento está **a definir**, sem nada decidido por ora.
4. Complexidade só entra quando houver necessidade comprovada (sem generalização prematura).
5. O escopo do MVP é amplo e inclui contas de usuário, escrita e publicação de livros, comunidade e confirmação de remoção por e-mail (seção 13). No MVP, o que depender de backend (autenticação, envio de e-mail, dados públicos compartilhados entre contas) é simulado pelo mock de API **[a confirmar]**, e a versão real é entregue na Fase 2.

## 7. Idioma e internacionalização

1. A interface é **multilíngue (i18n)** desde o início, com **inglês americano (en)** como idioma padrão e idioma-fonte dos textos. **Português (pt)** e **espanhol (es)** são idiomas selecionáveis pelo usuário por meio da barra de configurações e das rotas por idioma (item 7).
2. Toda a interface da aplicação deve estar acoplada ao i18n: nenhum texto exibido ao usuário (rótulos, botões, mensagens de erro, estados vazios, títulos, textos de acessibilidade) pode ficar fixo; tudo vem de recursos de tradução e muda conforme o idioma escolhido pelo usuário. O idioma é definido pelo usuário; a aplicação não impõe troca instantânea, e a troca pode recarregar a aplicação.
   O i18n vale **somente para a aplicação**: o conteúdo escrito pelos usuários (título, texto, descrição e demais dados dos livros publicados ou em rascunho) não é traduzido e é exibido no idioma em que foi escrito.
3. Qualquer texto novo na interface só é considerado pronto quando existir em en, pt e es.
4. Datas, números e formatos respeitam o idioma ativo.
5. **Todo código deve ser escrito em inglês, sem misturar português e inglês:** identificadores (variáveis, funções, classes, arquivos, pastas, rotas), comentários e nomes de branches. Termos de domínio também são em inglês (ex.: livro = book, estante = shelf). O português fica restrito à documentação/especificações, aos recursos de tradução da interface e ao texto das mensagens de commit (seção 8).
6. Documentação e especificações: em português.
7. **Seletor de idioma e rotas por idioma:**
   1. O idioma é escolhido pelo usuário por uma ação na barra de configurações do menu da aplicação, que oferece as opções en, pt e es, cada uma identificada pelo próprio nome no seu idioma (ex.: English (US), Português (Brasil), Español). A barra é operável por teclado.
   2. O idioma é definido pela rota de acesso: o prefixo `/pt` seleciona o português (pt) e `/es` seleciona o espanhol (es); o prefixo `/en` e a rota sem prefixo são equivalentes e exibem o idioma padrão, en. Os códigos de idioma usam somente o prefixo do idioma, em letras minúsculas, sem hífen nem região (en para inglês americano, pt para português e es para espanhol), na documentação, nas rotas e nos recursos de tradução. O idioma do navegador ou do sistema não altera o padrão.
   3. A escolha **não é salva no cliente** (sem armazenamento local, cookies ou equivalentes): o idioma vale para a rota acessada, e voltar a um idioma depende de acessar a rota correspondente.
   4. Cada idioma é servido pelo seu próprio build, publicado em servidor próprio (contêineres Docker ou equivalentes, um por idioma). Escolher um idioma no seletor faz a aplicação alterar a rota, o que leva o usuário ao build do servidor correspondente e recarrega a aplicação. Toda a interface, datas e números aparecem no idioma da rota.
   5. Ao trocar de idioma, o usuário permanece na mesma tela (equivalente da rota atual no novo idioma) **[a confirmar]**, e os dados já gravados não são perdidos; rascunhos de formulário não enviados podem ser perdidos na recarga **[a confirmar]**.
   6. Se faltar tradução de um texto no idioma da rota, a interface exibe o texto em en em vez de ficar vazia.
   7. Quando a rota indicar um idioma sem tradução, a aplicação (e não o servidor) redireciona o usuário para o idioma padrão **preservando o restante da rota**: apenas o prefixo de idioma é trocado. Exemplo: `fr/book` passa a `en/book`. A rota padrão pode ser usada com o prefixo `/en` ou sem prefixo, com o mesmo resultado (exemplo: `en/book` e `book` exibem a mesma tela).

## 8. Fluxo de versionamento

1. **Conventional Commits** em todas as mensagens: tipo em inglês (feat, fix, docs, refactor, style, chore, build, ci, test etc.) e texto em português (pt-BR), com resumo breve na primeira linha e detalhamento em lista no corpo.
2. Todo o trabalho é commitado na branch `dev`, sem branches por funcionalidade nem worktrees.
3. Os commits são criados e sincronizados pela skill [/commit](../skills/commit/SKILL.md), que só é bloqueada por erro de compilação ou de debug. A antiga revisão de código deu lugar à skill [/mentor](../skills/mentor/SKILL.md), opcional e sem relação com o commit. A cada commit com código, a skill confere as [tarefas](../tasks/README.md), marca as atendidas e registra os itens fora de escopo, sem bloquear o commit.
4. A `main` deve estar sempre em estado funcional; a skill /commit não mescla nela.
5. Cada chamada da /commit gera um commit com o código pendente e, se houver alterações em skills, CHANGELOG, constituição ou documentação, um commit isolado para elas, na mesma branch.

## 9. Governança da documentação

1. A pasta `.claude/` concentra toda a documentação; o ponto de partida é o [README.md](../README.md).
2. Alterações na constituição, na [stack](STACK.md) ou nas especificações (README e demais) **exigem** entrada no [CHANGELOG.md](CHANGELOG.md), no mesmo trabalho em que a alteração é feita.
3. Itens incertos são marcados como **[a confirmar]** até validação do desenvolvedor.
4. Requisitos têm IDs estáveis (RFxx, RNxx), nunca reaproveitados.
5. Especificações não contêm código nem pseudocódigo.

## 10. Experiência do usuário

- Interface responsiva (celular e desktop).
- Acessibilidade básica: navegação por teclado e rótulos em campos.
- **Opções de acessibilidade** nas configurações: tamanho da fonte, alto contraste, redução de animações e espaçamento de texto, gravadas nas preferências do usuário; sem esforço adicional por ora.
- **Tema:** a aplicação tem tema claro e escuro, alternados pelo usuário no menu superior, com contraste legível nos dois. O tema padrão é o **escuro**, e o leitor de PDF embutido segue o tema escolhido. O visitante sem conta vê o tema escuro padrão. A escolha é gravada nas **preferências do usuário**, que incluem também a acessibilidade, em banco de dados (tabela a ser criada posteriormente); o idioma não entra nessa regra e continua definido pela rota (seção 7, item 7).
- Estados vazios e mensagens de erro claros e amigáveis.

## 11. Questões em aberto da constituição

- Cobertura e tipos de teste a partir da Fase 2.
- Política de segurança e privacidade de dados quando houver backend e autenticação.
- Padrão de acessibilidade alvo (ex.: nível WCAG).
- Política de moderação e termos de uso do conteúdo da comunidade (seção 13, item 7).
- Etapa Autoral e contas de editoras: critérios de validação e provedores de identificadores (seção 13, item 8).

## 12. Exceções registradas

Exceções às regras desta constituição só valem se registradas aqui, com escopo definido, e também no [CHANGELOG.md](CHANGELOG.md).

- **EX01 — Template padrão do Angular (2026-12-14):** o projeto gerado pelo Angular CLI, versionado em `feature/angular-app-setup` como primeiro commit real da aplicação, fica isento das regras de i18n (texto fixo na página de boas-vindas, idioma e título do `index.html`) e das sugestões de limpeza do scaffold (README genérico, arquivos de editor). A exceção vale **somente** para esse commit; os módulos serão definidos em sequência e substituirão o template, e a partir deles todas as regras voltam a valer integralmente. Revisões não devem apontar o template como violação.
- **EX02 — Sugestões de melhoria pela /mentor (2026-12-31):** somente dentro da skill [/mentor](../skills/mentor/SKILL.md), o agente pode sugerir melhorias no código do desenvolvedor, com foco em organização e desempenho, em linguagem natural. Continua proibido escrever, completar, corrigir ou exemplificar código.

## 13. Domínio: tipos de livro, escrita e comunidade

Estas regras definem o escopo do produto durante a fase de definição e valem para todo o MVP, salvo o item 8 (ideia futura).

1. **Tipo do livro pelo ISBN:** o livro **sem ISBN** é sempre **comunitário**, sem exceção. **Não há livros físicos na plataforma**: todo livro publicado é digital, enviado em **PDF** ou **escrito diretamente** na seção de rascunho e publicação. O livro **com ISBN** é **autoral** (ver item 8). O tipo é definido exclusivamente pela presença do ISBN. **No MVP o campo ISBN não existe para o usuário comum**: todo livro é comunitário, e o ISBN entra somente com a etapa Autoral (item 8).
2. **Onde o ISBN é informado:** somente na opção **Adicionar arquivo PDF** (envio de um livro digital em PDF, que também passa pelo rascunho e pela publicação), e apenas a partir da etapa Autoral. A opção **Escrever um novo livro** (criação de conteúdo próprio) nunca aceita ISBN. No menu há uma função principal, **Adicionar livro**, que abre um modal com as opções **Escrever um novo livro** e **Adicionar arquivo PDF**.
3. **Comunitário:** acessível a qualquer pessoa. Funciona como o livro convencional (status de leitura e favorito; notas e resenhas ficam como sugestão de melhoria), mas é uma "anotação criativa da comunidade" em formato de livro, com liberdade total de conteúdo.
4. **Livro personalizado (escrito pelo usuário):** o usuário é o autor e **totalmente responsável** pelo conteúdo. Informa **gênero** (gênero literário, de lista padronizada) **descrição** (texto livre criado pelo usuário, usado como termo de busca e filtro; substitui o termo "categoria") e **idioma do conteúdo** (obrigatório; usado para filtrar na busca e na Comunidade; não afeta o i18n da aplicação).
5. **Rascunho e publicação:**
   1. O livro nasce como **rascunho**, editável; a visibilidade do rascunho (público ou privado) é escolha do autor.
   2. A criação oferece o botão destacado **Publicar**, o botão **Salvar rascunho** e uma opção de visibilidade (público ou privado). Se nenhuma visibilidade estiver marcada, **Salvar rascunho** pergunta ao usuário se o rascunho será público ou privado.
   3. Todo livro **publicado é obrigatoriamente público**. Ao clicar em **Publicar**, um **modal de confirmação** informa que o livro publicado não poderá mais ser alterado nem ter a visibilidade mudada.
   4. **Colaboração e versões do rascunho:** o autor pode adicionar outros usuários ao rascunho, com permissão de **ler** ou de **ler e alterar**; **somente o autor pode publicar**, e os colaboradores não têm a opção de publicar. O rascunho tem **n versões editadas**, todas registradas, até a publicação. Cada publicação é uma **versão final única e imutável**. Para alterar um livro já publicado, deve ser publicada uma **nova versão**, que **substitui** a anterior como versão principal (atual): a última versão é sempre a principal, no rascunho e na publicação. Existe uma **lista de versões**, onde o trecho alterado pode ser visualizado em destaque no estilo de comparação do GitHub, com **vermelho** para o que foi removido e **verde escuro** para o que foi adicionado, com adaptações visuais próprias.
   5. Livros da comunidade só entram na estante de outros usuários **depois de publicados**, quando ficam imutáveis e acessíveis a outras pessoas.
   6. **Volumes:** novos volumes e versões diferentes de um livro são tratados como **volumes** e são publicações normais, com título, descrição e gênero(s) próprios, sem afetar os demais livros; apenas se associam a outro livro para indicar que existem versões diferentes dele. Somente o próprio autor cria a associação, escolhendo, em uma lista de itens **publicados** (nunca rascunhos), o livro que recebe o novo volume. A associação é **imutável**: depois de adicionado como volume de um livro, não pode ser desfeita. Os volumes têm ordem ordinal (Volume 1, 2, 3... n), sempre iniciada em 1, **na ordem em que são criados/adicionados**, sem reordenação. Toda nova versão de um livro é controlada por meio de volumes. Com apenas um volume, nenhum indicativo é exibido; quando existir um segundo, os volumes aparecem identificados (Volume 1, Volume 2...) em destaque discreto no rodapé da capa do livro. Quem tem o livro do volume anterior na lista de **livros lidos** recebe uma **notificação** de nova versão disponível no novo volume; quem não o leu não recebe notificação.
   7. **Publicação sempre pública, sem exceção:** todo livro publicado é público; não há publicação privada.
6. **Remoção pelo autor:** o autor pode remover o livro (comunitário ou autoral) por completo, com confirmação na aplicação e confirmação por **e-mail** que informa que a operação não pode ser desfeita após confirmada. A remoção é definitiva e apaga o conteúdo. Nas estantes de outros usuários que tinham o livro, permanece um **marcador** "Livro removido pelo autor", sem conteúdo, que preserva o status e o histórico de quem o tinha.
7. **Responsabilidade e moderação:** o autor é **totalmente responsável** pelo conteúdo que escreve e publica, e é sempre identificado pela sua conta. Valem as regras: (1) sempre que um rascunho for publicado, o autor **assina o termo de uso**; (2) no topo da página do livro, acima da capa, há o botão **Reportar um problema**, que oferece duas opções: **alertar o autor/editora** sobre um problema, que entra em uma **lista de problemas visível para o autor/editora**, ou **denunciar à plataforma**. O reporte tem **título** e **descrição** livres, sem motivos predefinidos; o autor/editora pode **responder**, mas não há status de resolvido, e o problema serve como **sugestão de melhoria** para o autor; (3) a administração pode remover conteúdo denunciado à plataforma, com registro de quem removeu e do motivo. Não há exigência de revisão jurídica prévia. O texto dos termos de uso fica como questão em aberto (seção 11).
   Os livros publicados são imutáveis, então os problemas apontados ao autor são resolvidos por meio de um novo volume ou versão (item 5.6).
   **Coautoria:** quem altera o rascunho recebe coautoria no livro, exibida como **Contribuições**, logo abaixo do nome do autor, em todas as páginas em que o nome do autor aparece. Somente o autor do rascunho adiciona e remove coautores/contribuintes.
   **PDF:** é lido em um **leitor embutido** na aplicação. No envio, o arquivo passa por **validação total**: tipo real (não só a extensão), tamanho dentro do limite, arquivo íntegro (não corrompido, que abre) e sem proteção por senha; se reprovado, o envio é recusado com mensagem clara ao usuário.
   **Escrever um novo livro e Adicionar arquivo PDF:** **Escrever um novo livro** cria um rascunho em que o usuário escreve seus próprios pensamentos e ideias até a publicação; **Adicionar arquivo PDF** cria o livro a partir de um **PDF**. **Limite de tamanho do PDF:** 20 MB para todos no MVP; com a etapa Autoral, 20 MB para o geral (comunitário) e 40 MB para editoras.
8. **Ideia futura, etapa Autoral:** livros com ISBN, DOI ou ISNI de editoras. Contas de editoras ligadas a esses identificadores terão a seção **Autoria** no lugar de **Comunidade**, e dependerão de validação de que o livro pertence à editora ou ao autor registrado. Não entra no MVP; o nome das seções pode mudar conforme a necessidade. Também como **sugestão posterior** (fora do MVP): em versões posteriores de livros comunitários, o autor poderá oferecer **compra, licença ou assinatura mensal** do livro ou de outros livros da editora.
9. **Menu de navegação (sidebar) e menu superior:** o sidebar tem logo no topo; **Estante** (gaveta com Todos os livros e Buscar livros, que pesquisa em livros convencionais e comunitários); **Leituras** (gaveta com Continuar lendo, Quero ler, Livros lidos e Metas de leitura); **Favoritos**; após um divisor, **Comunidade** (gaveta com Livros da comunidade, **Adicionar livro**, Meus rascunhos e Minhas publicações; Autoria no lugar de Comunidade para editoras, etapa futura); e **Mais opções** no rodapé, com **Sobre** (versão, créditos e ajuda) e aberto a novos itens futuros, sem nada da Comunidade. **Adicionar livro** abre um modal com **Escrever um novo livro** e **Adicionar arquivo PDF**. Tudo o que for de Comunidade, de editora ou de Autoria fica em menu gaveta. O **menu superior** reúne notificações, configurações (idioma e acessibilidade) e alternância de tema escuro/claro. A barra do mobile tem 5 itens (Estante, Leituras, Favoritos, Comunidade e Mais opções). A aplicação não terá estatísticas. Detalhes na especificação do README.
