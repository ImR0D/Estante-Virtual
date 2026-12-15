# Stack tecnológica

> Subordinada à [CONSTITUTION.md](CONSTITUTION.md). Alterações devem ser registradas no [CHANGELOG.md](CHANGELOG.md).

## Frontend (Fase 1 — atual)

| Item | Definição |
|------|-----------|
| Framework | Angular |
| Angular CLI | 19.2.5 |
| Node.js | 22.23.1 (x64) |
| npm | 10.9.8 |
| Linguagem | TypeScript em modo estrito |
| Internacionalização | Obrigatória e aplicada a toda a interface; en (padrão); pt e es selecionáveis pela interface (barra de configurações e rotas por idioma, conforme constituição, seção 7, item 7; a ser entregue posteriormente) |
| Biblioteca de i18n | Localização nativa do Angular (pacote oficial de localização), com um build por idioma e traduções em XLIFF 2 **[a confirmar]** |
| Idiomas implementados | Idioma-fonte en; traduções pt e es. Alinhados à constituição: o padrão en corresponde ao idioma-fonte implementado |
| Publicação por idioma | Um build por idioma, cada um em servidor próprio (contêineres Docker ou equivalentes); a troca de idioma muda a rota para o build correspondente (constituição, seção 7, item 7) |
| Idioma do código | Inglês, sem mistura com português |
| Dados no MVP | Mock de API (json-server ou similar) **[a confirmar]** |

Observação: as versões de Node e npm foram informadas pelo desenvolvedor e devem ser conferidas contra as versões realmente instaladas **[a confirmar]**.

## Backend (Fase 2 — planejado)

| Item | Definição |
|------|-----------|
| Linguagem/plataforma | C# com .NET 10 |
| Arquitetura | Arquitetura Limpa (Clean Architecture) |

## Banco de dados (Fase 2 — planejado)

| Item | Definição |
|------|-----------|
| SGBD | PostgreSQL |

## Ferramentas de qualidade

- Lint e formatação automáticos, obrigatórios (ferramentas específicas **[a confirmar]**). Até a definição da ferramenta, a verificação não bloqueia; depois dela, o código segue a formatação definida (constituição, seção 4, item 4).
- Conventional Commits (ver constituição, seção 8).

## Decisões pendentes

- Definir como o roteamento direcionará cada prefixo de idioma (/pt, /es e a rota padrão en) ao servidor do build correspondente,, considerando que a rota padrão aceita /en ou nenhum prefixo (constituição, seção 7, item 7).
- Biblioteca de componentes/estilos (Angular Material, outra ou CSS próprio).
- Autenticação, envio de e-mail (confirmação de remoção) e como o mock simula dados públicos compartilhados entre contas no MVP (constituição, seção 6, item 5).
- Ferramenta de lint, formatação e hook de pré-commit.
- Versão do PostgreSQL e estratégia de migrações.
- Tabela de preferências do usuário (tema e acessibilidade), a ser criada na Fase 2; no MVP, simulada pelo mock de API.
