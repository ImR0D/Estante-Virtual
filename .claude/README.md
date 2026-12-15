# estante-virtual — Especificação

> Leitura obrigatória para agentes: antes de qualquer ação, leia o [AGENTS.md](AGENTS.md). **Nenhum código deve ser gerado.**

> Documentos de governança: [Constituição](constitution/CONSTITUTION.md), [Stack](constitution/STACK.md) e [Changelog](constitution/CHANGELOG.md). Toda alteração de especificação deve ser registrada no changelog. Skills: [/commit](skills/commit/SKILL.md), [/feature-review-constitution](skills/feature-review-constitution/SKILL.md) e [/tasks](skills/tasks/SKILL.md) (andamento das [tarefas](tasks/README.md)).

## 1. Visão geral

**estante-virtual** é uma aplicação web (Angular) para o usuário organizar sua biblioteca pessoal de livros (cadastrar, classificar, acompanhar leituras e consultar o acervo) e também escrever, publicar e ler livros da comunidade. Os tipos de livro e as regras de publicação estão na [constituição](constitution/CONSTITUTION.md), seção 13.

Objetivo do projeto: **prática de programação**. O código é escrito à mão pelo desenvolvedor; esta documentação define *o que* construir e *como deve se comportar*.

> Itens marcados com **[a confirmar]** são propostas iniciais e precisam de validação do desenvolvedor.

## 2. Escopo

### Dentro do escopo (MVP)

1. Cadastrar, editar, visualizar e remover livros.
2. Organizar livros por status de leitura.
3. Buscar e filtrar o acervo.
4. Anotar livros lidos (notas e resenhas ficam como sugestão de melhoria, seção 11).
5. Consumo de um mock de API (json-server ou similar) simulando o backend futuro **[a confirmar]**.
6. Interface multilíngue: inglês americano (en, padrão), com português (pt) e espanhol (es) selecionáveis pelo usuário na barra de configurações do menu, por rotas por idioma (ver constituição, seção 7). O i18n vale só para a aplicação, não para o conteúdo dos livros.
7. Contas de usuário, favoritos e metas de leitura.
8. Escrever um novo livro (livro personalizado), com rascunho, publicação e remoção, resultando em livros **comunitários** (sem ISBN).
9. Comunidade: ler, buscar e adicionar à estante os livros comunitários publicados.
10. Menu de navegação lateral (desktop) e inferior (mobile), descrito na seção 6.
11. Tema escuro e claro, alternado pelo usuário no menu superior (RF38).

No MVP, autenticação, e-mail e dados compartilhados entre contas são simulados pelo mock de API **[a confirmar]** (constituição, seção 6, item 5).

### Ideia futura (fora do MVP)

- **Etapa Autoral:** livros com ISBN, contas de editoras (DOI/ISBN/ISNI), seção **Autoria** e validação de autoria (constituição, seção 13, item 8).
- **Monetização (sugestão posterior):** compra, licença ou assinatura mensal de livros comunitários em versões posteriores. Contraria o item "compra ou empréstimo" do fora do escopo, que vale só para o MVP.

### Fora do escopo (por ora)

- Backend real (C# .NET 10 + PostgreSQL): planejado para a Fase 2, conforme a [stack](constitution/STACK.md).
- Compra ou empréstimo de livros.
- Estatísticas de leitura: não haverá na aplicação.

## 3. Requisitos funcionais

| ID | Requisito | Prioridade |
|----|-----------|------------|
| RF01 | O usuário cadastra um livro informando título, autor, gênero, ano e (opcional) capa e sinopse. | Alta |
| RF02 | O usuário edita qualquer dado de um livro. | Alta |
| RF03 | O usuário remove um livro, com confirmação prévia. | Alta |
| RF04 | O usuário lista todos os livros da estante. | Alta |
| RF05 | Cada livro tem um status: **Quero ler**, **Lendo**, **Lido**. | Alta |
| RF06 | O usuário busca por título ou autor. | Média |
| RF07 | O usuário filtra por status e por gênero. | Média |
| RF08 | **Adiado** (sugestão de melhoria, seção 11): nota (1 a 5) e resenha ao marcar como **Lido**. O ID não é reaproveitado. | — |
| RF09 | Ao marcar como **Lendo**, o usuário pode registrar a página atual; o progresso é exibido em porcentagem. | Baixa |
| RF10 | A estante exibe contadores por status. | Baixa |
| RF11 | O usuário marca e desmarca um livro como favorito e consulta a lista de favoritos. | Média |
| RF12 | O usuário define metas de leitura (quantidade de livros em um período) e acompanha o progresso. | Média |
| RF13 | A opção **Adicionar arquivo PDF** envia um livro digital em PDF, que também passa pelo rascunho e pela publicação; é a única que aceitará ISBN, a partir da etapa Autoral (futura). No MVP não há campo ISBN e todo livro é comunitário. Não há livros físicos. | Alta |
| RF30 | No topo da página do livro, acima da capa, o botão **Reportar um problema** oferece alertar o autor/editora (o problema entra em uma lista visível para o autor/editora) ou denunciar à plataforma. O reporte tem título e descrição livres; o autor pode responder, sem status de resolvido. | Alta |
| RF31 | Quem altera o rascunho recebe coautoria, exibida como **Contribuições** logo abaixo do nome do autor, em todas as páginas em que o nome do autor aparece. Somente o autor do rascunho adiciona e remove coautores/contribuintes. | Média |
| RF32 | O envio de PDF em **Adicionar arquivo PDF** tem limite de 20 MB para todos no MVP; com a etapa Autoral, 20 MB para o geral e 40 MB para editoras. | Média |
| RF34 | O PDF é lido em um leitor embutido na aplicação. | Alta |
| RF35 | O envio do PDF valida tipo real, tamanho, integridade (corrompido ou que não abre) e proteção por senha, recusando o arquivo com mensagem clara em caso de reprovação. | Alta |
| RF33 | A função principal **Adicionar livro** abre um modal em que o usuário escolhe entre **Escrever um novo livro** (cria um rascunho para escrever seus pensamentos e ideias até a publicação) e **Adicionar arquivo PDF** (cria o livro a partir de um PDF). | Alta |
| RF36 | O menu superior exibe notificações, configurações (idioma e acessibilidade) e a alternância de tema escuro/claro. | Alta |
| RF38 | O usuário alterna entre tema claro e tema escuro por um controle no menu superior; a troca é imediata e vale para toda a aplicação, inclusive o leitor de PDF embutido, que segue o tema escolhido. O tema padrão é o **escuro**. O visitante sem conta sempre vê o tema escuro padrão. A escolha é gravada nas **preferências do usuário** (que incluem também as opções de acessibilidade), em banco de dados (tabela a ser criada posteriormente, na Fase 2; no MVP, simulada pelo mock). Os dois temas mantêm contraste legível (acessibilidade) e o rótulo do controle é traduzido. | Média |
| RF39 | A acessibilidade, em configurações no menu superior, oferece: **tamanho da fonte**, **alto contraste**, **redução de animações** e **espaçamento de texto**; as escolhas são gravadas nas preferências do usuário. O detalhamento (níveis e valores) fica para depois, com esforço mínimo por ora. | Baixa |
| RF37 | O autor tem listas separadas **Meus rascunhos** e **Minhas publicações**, na gaveta da Comunidade. | Alta |
| RF14 | A opção **Escrever um novo livro** cria um livro personalizado com título, texto, gênero (lista padronizada) e descrição (texto livre para busca e filtro), sem ISBN. | Alta |
| RF15 | Ao escrever, o usuário salva como rascunho (público ou privado) ou publica. Se nenhuma visibilidade estiver marcada, **Salvar rascunho** pergunta se será público ou privado. | Alta |
| RF16 | **Publicar** exibe um modal de confirmação informando que o livro não poderá mais ser alterado nem ter a visibilidade mudada; depois de confirmado, o livro é público e imutável. | Alta |
| RF17 | O autor remove por completo um livro seu, com confirmação na aplicação e confirmação por e-mail, informando que não há como desfazer. | Alta |
| RF18 | O usuário lista e lê os livros da comunidade e os adiciona à sua estante, onde são exibidos com identificação própria de livro comunitário. | Alta |
| RF19 | O usuário lista os livros que escreveu (rascunhos e publicados). | Alta |
| RF20 | **Buscar livros** pesquisa nos livros convencionais e comunitários, por título, autor, gênero e descrição. | Média |
| RF22 | O autor convida usuários para o rascunho, com permissão de ler ou de ler e alterar. | Média |
| RF23 | O rascunho registra suas versões editadas; cada publicação é uma versão final única e imutável, e alterar um livro publicado exige publicar uma nova versão, que substitui a anterior como principal. | Média |
| RF24 | O autor associa um livro publicado a outro livro seu publicado como volume (novo volume ou versão diferente), escolhendo na lista de publicados; cada volume é uma publicação com título, descrição e gênero(s) próprios. | Baixa |
| RF27 | Quem tem o livro do volume anterior em **Livros lidos** recebe notificação de nova versão disponível quando um novo volume é publicado; quem não o leu não recebe. | Média |
| RF28 | Os volumes têm ordem ordinal iniciada em 1; só a partir do segundo volume o rodapé da capa exibe (Volume 1, Volume 2...) com indicação visual discreta. | Baixa |
| RF29 | Somente o autor publica; colaboradores com permissão de ler ou de ler e alterar não veem a opção de publicar. | Alta |
| RF26 | A lista de versões exibe o que mudou entre versões, em vermelho para remoção e verde escuro para adição, no estilo de comparação do GitHub com diferenças sutis. | Média |
| RF25 | O autor informa o idioma do conteúdo, obrigatório, e a busca e a Comunidade filtram por ele. | Média |
| RF21 | O menu lateral (desktop) e inferior (mobile) segue a seção 6 e é totalmente traduzido. | Alta |

## 4. Regras de negócio

- RN01: Título e autor são obrigatórios.
- RN02: Não podem existir dois livros com o mesmo título **e** mesmo autor **[a confirmar]**.
- RN03: **Adiada** (acompanha o RF08): regra da nota, que só existe para livros com status **Lido**. O ID não é reaproveitado.
- RN04: A página atual não pode ser maior que o total de páginas do livro.
- RN05: Ano de publicação deve ser um número válido, não futuro.
- RN06: Remoção é definitiva (sem lixeira).
- RN07: Livro sem ISBN é sempre comunitário, sem exceção; o ISBN só poderá ser informado em **Adicionar arquivo PDF**, a partir da etapa Autoral (livro com ISBN é autoral). No MVP o campo ISBN não existe.
- RN08: O livro publicado é sempre público, imutável e com visibilidade fixa; o rascunho pode ser público ou privado, a critério do autor.
- RN09: O autor é totalmente responsável pelo conteúdo que escreve e publica e é sempre identificado pela conta; o autor assina o termo de uso a cada publicação de rascunho, todo livro tem o botão **Reportar um problema** (alertar o autor/editora ou denunciar à plataforma), e a administração pode remover o conteúdo denunciado à plataforma, registrando quem removeu e o motivo.
- RN10: A remoção pelo autor só se conclui após a confirmação por e-mail e apaga o conteúdo por completo. Nas estantes de outros usuários permanece um marcador "Livro removido pelo autor", sem conteúdo, preservando status e histórico.
- RN11: Gênero é literário, de lista padronizada; a descrição é livre, criada pelo usuário, e entra na busca e nos filtros.
- RN12: O rascunho tem n versões editadas, registradas, e pode ser compartilhado com outros usuários com permissão de ler ou de ler e alterar; a publicação é uma versão final única e imutável, e alterar um livro publicado exige publicar uma nova versão, que substitui a anterior como principal (a última é sempre a principal). O livro só entra na estante de outros usuários depois de publicado.
- RN13: Volumes (inclusive versões diferentes) são publicações normais e independentes, apenas associadas a outro livro; a associação só pode ser feita pelo próprio autor e somente entre livros publicados, nunca rascunhos. Os volumes seguem ordem ordinal iniciada em 1.
- RN14: Todo livro publicado é público, sem exceção; só o autor publica.
- RN15: A associação de um livro como volume de outro é imutável: depois de adicionada, não pode ser desfeita.

## 5. Modelo de dados (conceitual)

**Livro**

| Campo | Tipo | Obrigatório | Observação |
|-------|------|-------------|------------|
| id | texto único | sim | gerado pela aplicação |
| título | texto | sim | |
| autor | texto | sim | |
| tipo | Convencional / Comunitário (Autoral é futuro) | sim | definido pelo ISBN (RN07) |
| ISBN | texto | não | só em **Adicionar arquivo PDF**, na etapa Autoral (futura); não existe no MVP |
| idioma do conteúdo | idioma | sim nos comunitários | filtro de busca; não afeta o i18n da aplicação |
| versão | número | só nos comunitários | histórico de versões com comparação de trechos; a última é a principal |
| colaboradores | lista de contas com permissão (ler / ler e alterar) | não | só no rascunho |
| livro associado (volume de) | referência a outro livro publicado do mesmo autor | não | só o autor associa; o volume tem título, descrição e gênero(s) próprios |
| autor | texto / conta | sim | nos comunitários, a conta do autor |
| gênero | lista padronizada | sim nos comunitários | gênero literário |
| descrição | texto livre | não | criada pelo usuário; entra na busca e nos filtros |
| conteúdo | texto | só nos comunitários | escrito pelo autor, não traduzido |
| situação | Rascunho / Publicado | só nos comunitários | padrão: Rascunho |
| visibilidade | Público / Privado | só nos comunitários | publicado é sempre Público |
| favorito | sim / não | não | padrão: não |
| ano | número | não | |
| páginas | número | não | |
| capa | URL | não | |
| sinopse | texto | não | |
| status | Quero ler / Lendo / Lido | sim | padrão: Quero ler |
| página atual | número | não | só em **Lendo** |
| data de cadastro | data | sim | automática |

## 6. Telas e fluxos

1. **Estante (início):** lista de livros em cards, barra de busca, filtros e contadores por status.
2. **Detalhe do livro:** todos os dados, ações de editar, remover e mudar status.
3. **Formulário de livro:** usado para cadastro e edição, com validações inline.
4. **Confirmação de remoção:** diálogo antes de excluir.

5. **Adicionar livro (modal):** opções **Escrever um novo livro** e **Adicionar arquivo PDF**.
6. **Escrever um novo livro:** editor com gênero, descrição e idioma, botão destacado **Publicar**, botão **Salvar rascunho**, opção de visibilidade e modal de confirmação da publicação.
7. **Comunidade:** lista e leitura dos livros comunitários, separados dos convencionais.
8. **Meus rascunhos** e **Minhas publicações:** listas separadas do autor, com remoção e confirmação por e-mail.

Fluxo principal: *Estante → Novo livro → Formulário → Salvar → volta à Estante com o livro listado.*

### Menu de navegação (sidebar)

Desktop: barra vertical; mobile: barra inferior. O conteúdo é o mesmo.

| Posição | Item | Tipo | Conteúdo |
|---------|------|------|----------|
| Topo | Logo | link | Leva à Estante |
| Principal | **Estante** | gaveta | Todos os livros; Buscar livros (pesquisa em livros convencionais e comunitários) |
| Principal | **Leituras** | gaveta | Continuar lendo; Quero ler; Livros lidos; Metas de leitura |
| Principal | **Favoritos** | link | Lista de favoritos |
| Divisor | | | |
| Acesso rápido | **Comunidade** (editoras: **Autoria**, ideia futura) | gaveta | Livros da comunidade; **Adicionar livro**; Meus rascunhos; Minhas publicações |
| Rodapé | **Mais opções** | painel | Sobre (o painel é extensível: novos itens serão adicionados depois) |

**Adicionar livro** é a função principal de criação: ao ser selecionada, abre um **modal** com as opções **Escrever um novo livro** (cria um rascunho) e **Adicionar arquivo PDF** (cria o livro a partir de um PDF).

**Sobre** reúne todas as informações da aplicação: versão, créditos e ajuda.

**Menu superior** (desktop e mobile): **notificações** (incluindo o aviso de novo volume, RF27), **configurações** (idioma en, pt e es, e acessibilidade) e **alternância de tema escuro/claro**.

Tudo o que for de Comunidade, de editora ou de Autoria fica em um menu gaveta; para editoras, o item **Autoria** (ideia futura) segue o mesmo padrão no lugar de Comunidade. "Mais opções" não contém nada da Comunidade. A aplicação não terá estatísticas.

Rótulos curtos e totalmente traduzidos; o item ativo é destacado e o menu é operável por teclado. A barra do mobile tem 5 itens: Estante, Leituras, Favoritos, Comunidade e Mais opções. O menu é um módulo isolado, previsto para ser substituído por uma navegação no estilo de jogos.

## 7. Requisitos não funcionais

- Interface responsiva (celular e desktop).
- Mensagens de erro claras nos formulários.
- Estados vazios amigáveis (estante vazia, busca sem resultado).
- Acessibilidade básica: navegação por teclado e rótulos nos campos.
- Dados sobrevivem ao recarregar a página (garantido pelo mock de API).
- Nenhum texto fixo nas telas: toda a aplicação é acoplada ao i18n e todo texto exibido vem de recursos de tradução (en, pt e es); datas e números seguem o idioma ativo.
- Todo código (identificadores, comentários, commits, branches) é escrito em inglês, sem mistura com português.
- Qualidade de código conforme a [constituição](constitution/CONSTITUTION.md): tipagem estrita, Clean Code/SOLID, lint e formatação automáticos.

## 8. Critérios de aceite (exemplo)

**RF01 — Cadastrar livro**
- Dado o formulário vazio, quando salvo sem título, então vejo erro de campo obrigatório e nada é salvo.
- Dados título e autor válidos, quando salvo, então o livro aparece na estante com status **Quero ler**.

## 9. Convenções desta documentação

- Escrita em português, em linguagem natural, **sem código**.
- Um requisito = um ID estável (RFxx, RNxx); nunca reaproveitar IDs.
- Mudanças relevantes devem atualizar este arquivo, não criar duplicatas.
- Dúvidas em aberto ficam na seção abaixo.

## 10. Questões em aberto

- **Mock de API e contrato da API real:** deverão ser criadas abstrações (interfaces) e os contratos esperados da API real, para que o mock e o backend sejam intercambiáveis. Nada a definir por ora; a ferramenta do mock continua a definir.
- **Gêneros:** a lista padronizada de gêneros literários será tratada quando a constituição do banco de dados for estabelecida.
- **Importação de dados de API externa (ex.: busca por ISBN):** a definir.

## 11. Sugestões de melhoria do processo

Itens adiados, fora do MVP, para revisitar depois:

- Notas (1 a 5) e resenhas de livros lidos (RF08 e RN03).
- Termos de uso: análise e redação do texto.
- Reporte de problemas: status (resolvido ou não), acompanhamento pelo reportante e motivos específicos de denúncia.
- Compra, licença ou assinatura mensal de livros comunitários (ver ideias futuras).
