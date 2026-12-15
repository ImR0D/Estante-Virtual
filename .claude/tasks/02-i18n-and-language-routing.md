# 02 — i18n e rotas por idioma

Constituição, seção 7. Idiomas: en (padrão), pt e es. Situação: **parcial** — a infraestrutura de build existe, mas nenhum texto foi marcado para tradução e as rotas por idioma não existem.

## Infraestrutura de build
- [ X ] Pacote oficial de localização instalado.
- [ X ] Idioma-fonte en e traduções pt e es configuradas no projeto.
- [ X ] Arquivos de tradução (XLIFF) criados para en, pt e es.
- [ X ] Scripts de execução e build por idioma (dev e prod).
- [ X ] Script de extração de textos para tradução.

## Textos da interface
- [   ] Marcar para tradução todo texto exibido ao usuário (rótulos, botões, erros, estados vazios, títulos, textos de acessibilidade).
- [   ] Extrair os textos e preencher as traduções em pt e es.
- [   ] Garantir que nenhum texto fique fixo na tela (revisão geral).
- [   ] Datas e números seguem o idioma ativo.
- [   ] Texto sem tradução cai para en (fallback).
- [   ] Atributo de idioma do documento acompanha o build.

## Rotas e seletor de idioma
- [   ] Seletor de idioma na barra de configurações do menu superior, com as opções English (US), Português (Brasil) e Español.
- [   ] Seletor operável por teclado.
- [   ] Prefixo `/pt` serve o português, `/es` o espanhol; `/en` e a rota sem prefixo servem o inglês.
- [   ] Trocar de idioma altera a rota e leva ao build correspondente.
- [   ] Ao trocar, permanecer na tela equivalente.
- [   ] Prefixo de idioma sem tradução redireciona ao padrão preservando o restante da rota.
- [   ] Não gravar o idioma no cliente (sem armazenamento local nem cookies).
- [   ] Definir o roteamento de cada prefixo ao servidor do seu build (decisão pendente da STACK). **[detalhar]**
- [   ] Um contêiner (ou equivalente) por idioma.
