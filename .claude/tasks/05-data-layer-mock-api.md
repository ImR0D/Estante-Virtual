# 05 — Camada de dados e mock de API

Constituição, seção 6; README, seção 10. Situação: **pendente** — nada existe no código (sem serviços, modelos nem mock).

## Decisões
- [   ] Escolher a ferramenta do mock (json-server ou similar) e registrar na STACK. **[detalhar]**
- [   ] Descrever o contrato esperado da API real na especificação (sem código). **[detalhar]**
- [   ] Definir como o mock simula autenticação, e-mail e dados públicos compartilhados entre contas. **[detalhar]**

## Modelos tipados
- [   ] Modelo de livro conforme o modelo de dados do README, sem `any`.
- [   ] Modelo de usuário e de preferências (tema e acessibilidade).
- [   ] Modelos de versão, volume, reporte, notificação e meta.

## Mock e serviços
- [   ] Instalar e configurar o mock com dados iniciais.
- [   ] Script para subir o mock junto da aplicação.
- [   ] Registrar o cliente HTTP na configuração da aplicação.
- [   ] Interfaces de abstração dos serviços de dados (mock e backend real intercambiáveis).
- [   ] Implementação dos serviços sobre o mock.
- [   ] Tratamento de erros de rede com mensagens claras e traduzidas.
- [   ] Dados sobrevivem ao recarregar a página.
