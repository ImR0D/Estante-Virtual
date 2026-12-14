# estante-virtual — Especificação

> Leitura obrigatória para agentes: antes de qualquer ação, leia o [AGENTS.md](AGENTS.md). **Nenhum código deve ser gerado.**

> Documentos de governança: [Constituição](constitution/CONSTITUTION.md), [Stack](constitution/STACK.md) e [Changelog](constitution/CHANGELOG.md). Toda alteração de especificação deve ser registrada no changelog. Skills: [/commit](skills/commit/SKILL.md) e [/feature-review-constitution](skills/feature-review-constitution/SKILL.md).

## 1. Visão geral

**estante-virtual** é uma aplicação web (Angular) para o usuário organizar sua biblioteca pessoal de livros: cadastrar, classificar, acompanhar leituras e consultar o acervo.

Objetivo do projeto: **prática de programação**. O código é escrito à mão pelo desenvolvedor; esta documentação define *o que* construir e *como deve se comportar*.

> Itens marcados com **[a confirmar]** são propostas iniciais e precisam de validação do desenvolvedor.

## 2. Escopo

### Dentro do escopo (MVP)

1. Cadastrar, editar, visualizar e remover livros.
2. Organizar livros por status de leitura.
3. Buscar e filtrar o acervo.
4. Avaliar e anotar livros lidos.
5. Consumo de um mock de API (json-server ou similar) simulando o backend futuro **[a confirmar]**.
6. Interface multilíngue: inglês americano (en-US, padrão), com português (pt-BR) e espanhol (es-ES) selecionáveis pelo usuário na barra de configurações do menu, por rotas por idioma (ver constituição, seção 7).

### Fora do escopo (por ora)

- Autenticação e múltiplos usuários.
- Backend real (C# .NET 10 + PostgreSQL): planejado para a Fase 2, conforme a [stack](constitution/STACK.md).
- Compra, empréstimo ou compartilhamento social de livros.
- Leitura do conteúdo dos livros.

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
| RF08 | Ao marcar como **Lido**, o usuário pode dar nota (1 a 5) e escrever uma resenha. | Média |
| RF09 | Ao marcar como **Lendo**, o usuário pode registrar a página atual; o progresso é exibido em porcentagem. | Baixa |
| RF10 | A estante exibe contadores por status. | Baixa |

## 4. Regras de negócio

- RN01: Título e autor são obrigatórios.
- RN02: Não podem existir dois livros com o mesmo título **e** mesmo autor **[a confirmar]**.
- RN03: Nota só existe para livros com status **Lido**; ao mudar para outro status, a nota é mantida mas não exibida **[a confirmar]**.
- RN04: A página atual não pode ser maior que o total de páginas do livro.
- RN05: Ano de publicação deve ser um número válido, não futuro.
- RN06: Remoção é definitiva (sem lixeira).

## 5. Modelo de dados (conceitual)

**Livro**

| Campo | Tipo | Obrigatório | Observação |
|-------|------|-------------|------------|
| id | texto único | sim | gerado pela aplicação |
| título | texto | sim | |
| autor | texto | sim | |
| gênero | texto | não | lista fixa **[a confirmar]** |
| ano | número | não | |
| páginas | número | não | |
| capa | URL | não | |
| sinopse | texto | não | |
| status | Quero ler / Lendo / Lido | sim | padrão: Quero ler |
| página atual | número | não | só em **Lendo** |
| nota | número 1–5 | não | só em **Lido** |
| resenha | texto | não | só em **Lido** |
| data de cadastro | data | sim | automática |

## 6. Telas e fluxos

1. **Estante (início):** lista de livros em cards, barra de busca, filtros e contadores por status.
2. **Detalhe do livro:** todos os dados, ações de editar, remover e mudar status.
3. **Formulário de livro:** usado para cadastro e edição, com validações inline.
4. **Confirmação de remoção:** diálogo antes de excluir.

Fluxo principal: *Estante → Novo livro → Formulário → Salvar → volta à Estante com o livro listado.*

## 7. Requisitos não funcionais

- Interface responsiva (celular e desktop).
- Mensagens de erro claras nos formulários.
- Estados vazios amigáveis (estante vazia, busca sem resultado).
- Acessibilidade básica: navegação por teclado e rótulos nos campos.
- Dados sobrevivem ao recarregar a página (garantido pelo mock de API).
- Nenhum texto fixo nas telas: toda a aplicação é acoplada ao i18n e todo texto exibido vem de recursos de tradução (en-US, pt-BR e es-ES); datas e números seguem o idioma ativo.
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

- Qual ferramenta de mock de API usar e qual será o contrato esperado da API real?
- Gêneros: lista fixa ou livre?
- Haverá importação de dados de API externa (ex.: busca por ISBN)?
- Tema claro/escuro entra no MVP?
