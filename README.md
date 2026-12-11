# Reserva Prime · Edson

Painel de atendimento e vendas por WhatsApp para um comércio de carnes, com um assistente de IA, o **Edson**, que conversa com os clientes, monta o pedido e encaminha para a equipe quando precisa de uma pessoa.

> Repositório de apresentação. O código-fonte é privado e pertence ao cliente.

## Problema

O atendimento por WhatsApp de um comércio de carnes envolve cortes, pesagem, preparo, entrega por região, frete e formas de pagamento. Feito à mão, gera erros de pedido e demora. O sistema estrutura o pedido desde a primeira mensagem e deixa a equipe no controle das decisões sensíveis.

## Funcionalidades

- Assistente de IA no WhatsApp que monta pedidos estruturados e corrige itens sem duplicar.
- Cadastro de clientes com endereços, preferências confirmadas e histórico; CPF armazenado cifrado.
- Catálogo com apelidos de produtos, versões de preço e disponibilidade manual.
- Pedido com preparo, pacotes, pesagem e totais.
- Retirada ou entrega por região, com confirmação humana de prazo e frete.
- Formas de pagamento, troco e confirmação manual de recebimento.
- Fechamento do pedido só com endereço e forma de pagamento confirmados.
- Intervenção humana: controle global e por conversa da IA, com escalonamento.
- Base de conhecimento e orientações temporárias com aprovação explícita.
- Nome, tom e exemplos de atendimento do assistente editáveis pelo administrador.
- Painel atualizado em tempo real.
- Backup do banco com verificação de restauração.

## Arquitetura

```
WhatsApp ─► WAHA (Docker) ─► webhook assinado ─► API FastAPI ─► PostgreSQL
                                                    │
                                                    ├─► Worker persistente ─► OpenAI (saída estruturada)
                                                    └─► Painel React (SSE)
```

Decisões de engenharia:

- **O backend decide preços, totais e regras.** A IA propõe e o servidor valida, então o assistente não consegue inventar preço nem conceder desconto.
- **Textos comerciais validados** em vez de geração livre nas respostas sensíveis. O sistema foi testado contra pedidos maliciosos, como tentativas de conseguir produto grátis.
- **Sessões, papéis, proteção CSRF e auditoria** em todas as ações do painel.
- **Migrations versionadas** com Alembic, testadas com downgrade e upgrade.

## Tecnologias

| Área | Tecnologias |
|---|---|
| Linguagens | Python, TypeScript |
| Backend | FastAPI, SQLAlchemy, Alembic, Pydantic |
| Banco de dados | PostgreSQL |
| Frontend | React, Vite |
| IA | OpenAI Responses API |
| Integrações | WAHA (WhatsApp HTTP API) |
| Infra | Docker, Caddy, VPS Windows Server |
| Qualidade | pytest, Ruff |

## Telas

Capturas de uma instalação local de demonstração, com clientes, conversas e pedidos fictícios. Nenhum dado real de clientes aparece aqui.

<img src="assets/dashboard.png" alt="Visão geral da operação" width="100%">

<img src="assets/atendimento.png" alt="Central de atendimento com conversa e pedido" width="100%">

| Pedidos | Produtos e preços |
|---|---|
| <img src="assets/pedidos.png" alt="Pedidos"> | <img src="assets/produtos.png" alt="Produtos e preços"> |

<img src="assets/configuracoes.png" alt="Configurações do agente de IA" width="100%">

| Acesso no celular | Painel no celular |
|---|---|
| <img src="assets/login-mobile.png" alt="Acesso no celular" width="280"> | <img src="assets/dashboard-mobile.png" alt="Painel no celular" width="280"> |

## Minha participação

Desenvolvimento completo do projeto: programação do backend, frontend, integrações e implantação.

## Créditos

- **Matheus**: desenvolvimento e programação
- **Thalles**: sócio
