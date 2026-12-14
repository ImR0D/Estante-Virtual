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
| Internacionalização | Obrigatória e aplicada a toda a interface; pt-BR (padrão) e en |
| Biblioteca de i18n | Localização nativa do Angular (pacote oficial de localização), com um build por idioma e traduções em XLIFF 2 **[a confirmar]** |
| Idiomas implementados | Idioma-fonte en-US; traduções pt-BR e es. Divergem da constituição (pt-BR padrão, en segundo idioma; es não previsto) **[a confirmar]** |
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

- Lint e formatação automáticos, obrigatórios (ferramentas específicas **[a confirmar]**).
- Conventional Commits (ver constituição, seção 8).

## Decisões pendentes

- Confirmar idioma-fonte (en-US ou pt-BR), inclusão do es e como conciliar a troca de idioma com builds separados (constituição, seção 7).
- Biblioteca de componentes/estilos (Angular Material, outra ou CSS próprio).
- Ferramenta de lint, formatação e hook de pré-commit.
- Versão do PostgreSQL e estratégia de migrações.
