# Constituição do estante-virtual

> Documento de maior autoridade do projeto. Em caso de conflito com qualquer outra especificação, a constituição prevalece. Toda alteração aqui deve ser registrada no [CHANGELOG.md](CHANGELOG.md).

## 1. Propósito

O **estante-virtual** é uma aplicação para organizar a biblioteca pessoal de livros. É também um projeto de **prática de programação**: o código é escrito manualmente pelo desenvolvedor, sem auxílio de IA.

## 2. Princípio central: qualidade profissional

O projeto é tratado como peça de portfólio. Toda decisão deve responder: *"isso seria aceitável em um produto profissional?"*. Quando houver conflito entre rapidez e qualidade, vence a qualidade.

## 3. Papel da IA

1. Agentes de IA **não geram, completam, sugerem nem corrigem código**.
2. Agentes atuam somente sobre especificações: escrever, revisar, questionar e apontar lacunas.
3. Agentes só criam ou editam arquivos dentro de `.claude/`.
4. Todo agente deve ler o [AGENTS.md](../AGENTS.md) e esta constituição antes de agir.
5. Toda alteração de constituição, stack ou especificação feita por agente deve ser registrada no [CHANGELOG.md](CHANGELOG.md) (ver seção 9).

## 4. Princípios de qualidade de código (inegociáveis)

1. **Tipagem estrita:** proibido o tipo `any` ou equivalente que desligue a checagem de tipos; modo estrito sempre ativo, no frontend e no backend.
2. **Clean Code:** nomes claros e reveladores, funções e classes pequenas, sem duplicação, sem código morto, comentários só para explicar o *porquê*.
3. **SOLID:** responsabilidade única, dependência de abstrações e baixo acoplamento.
4. **Padronização automática:** lint e formatação obrigatórios; código que não passa nas verificações não é commitado. Enquanto a [STACK](STACK.md) não definir a ferramenta, a verificação não bloqueia e as alterações passam; definida a ferramenta, o código deve seguir a formatação dela, e o desvio é apontado como violação na revisão.

## 5. Testes

- Política atual: **opcionais por ora**. Não há meta de cobertura.
- Recomenda-se testar regras de negócio críticas quando houver oportunidade de aprendizado.
- Esta política deve ser revisitada antes do início do backend.

## 6. Evolução arquitetural

1. **MVP:** frontend Angular consumindo um **mock de API** (ex.: json-server ou similar), simulando o backend futuro.
2. **Fase 2:** backend C# .NET 10 com Arquitetura Limpa e PostgreSQL.
3. Decisão assumida: a migração do mock para o backend real poderá exigir **reescrita**; não se deve complicar o MVP para evitar isso. Mesmo assim, o contrato esperado da API deve ser descrito nas especificações para reduzir retrabalho **[a confirmar]**.
4. Complexidade só entra quando houver necessidade comprovada (sem generalização prematura).

## 7. Idioma e internacionalização

1. A interface é **multilíngue (i18n)** desde o início, com **inglês americano (en)** como idioma padrão e idioma-fonte dos textos. **Português (pt)** e **espanhol (es)** são idiomas selecionáveis pelo usuário por meio da barra de configurações e das rotas por idioma (item 7).
2. Toda a interface da aplicação deve estar acoplada ao i18n: nenhum texto exibido ao usuário (rótulos, botões, mensagens de erro, estados vazios, títulos, textos de acessibilidade) pode ficar fixo; tudo vem de recursos de tradução e muda conforme o idioma escolhido pelo usuário. O idioma é definido pelo usuário; a aplicação não impõe troca instantânea, e a troca pode recarregar a aplicação.
3. Qualquer texto novo na interface só é considerado pronto quando existir em en, pt e es.
4. Datas, números e formatos respeitam o idioma ativo.
5. **Todo código deve ser escrito em inglês, sem misturar português e inglês:** identificadores (variáveis, funções, classes, arquivos, pastas, rotas), comentários, mensagens de commit e nomes de branches. Termos de domínio também são em inglês (ex.: livro = book, estante = shelf). O português fica restrito à documentação/especificações e aos recursos de tradução da interface.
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

1. **Conventional Commits** em todas as mensagens (feat, fix, docs, refactor, chore etc.).
2. Uma **branch por funcionalidade**, nomeada `feature/` + nome em inglês com palavras separadas por hífen (ex.: `feature/book-form`), trabalhada em uma **worktree** própria e integrada à `main` pela skill /commit, por mesclagem local, somente quando a revisão da /feature-review-constitution a aprovar sem ressalvas (sem erros nem divergências). Integração manual por pull request continua permitida.
3. Commits separados por contexto, criados e sincronizados pela skill [/commit](../skills/commit/SKILL.md), e revisados pela skill [/feature-review-constitution](../skills/feature-review-constitution/SKILL.md) após o envio.
4. A `main` deve estar sempre em estado funcional.
5. Commits pequenos e com um único propósito.

## 9. Governança da documentação

1. A pasta `.claude/` concentra toda a documentação; o ponto de partida é o [README.md](../README.md).
2. Alterações na constituição, na [stack](STACK.md) ou nas especificações (README e demais) **exigem** entrada no [CHANGELOG.md](CHANGELOG.md), no mesmo trabalho em que a alteração é feita.
3. Itens incertos são marcados como **[a confirmar]** até validação do desenvolvedor.
4. Requisitos têm IDs estáveis (RFxx, RNxx), nunca reaproveitados.
5. Especificações não contêm código nem pseudocódigo.

## 10. Experiência do usuário

- Interface responsiva (celular e desktop).
- Acessibilidade básica: navegação por teclado e rótulos em campos.
- Estados vazios e mensagens de erro claros e amigáveis.

## 11. Questões em aberto da constituição

- Cobertura e tipos de teste a partir da Fase 2.
- Política de segurança e privacidade de dados quando houver backend e autenticação.
- Padrão de acessibilidade alvo (ex.: nível WCAG).

## 12. Exceções registradas

Exceções às regras desta constituição só valem se registradas aqui, com escopo definido, e também no [CHANGELOG.md](CHANGELOG.md).

- **EX01 — Template padrão do Angular (2026-12-14):** o projeto gerado pelo Angular CLI, versionado em `feature/angular-app-setup` como primeiro commit real da aplicação, fica isento das regras de i18n (texto fixo na página de boas-vindas, idioma e título do `index.html`) e das sugestões de limpeza do scaffold (README genérico, arquivos de editor). A exceção vale **somente** para esse commit; os módulos serão definidos em sequência e substituirão o template, e a partir deles todas as regras voltam a valer integralmente. Revisões não devem apontar o template como violação.
