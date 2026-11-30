# WhatsApp CRM Flows

Especificações operacionais para CRM e atendimento com consentimento atual,
escalonamento humano e dados fictícios. Não há envio de mensagens, integração
de API ativa ou promessa de homologação neste repositório.

| Fluxo | Documento |
|---|---|
| Qualificação | [Roteiro](flows/qualification.md) |
| Recuperação de carrinho | [Roteiro](flows/abandoned-cart.md) |
| Orçamento | [Roteiro](flows/quote-request.md) |
| Atendimento | [Roteiro](flows/customer-service.md) |
| Pós-venda | [Roteiro](flows/post-purchase.md) |
| Suporte técnico | [Roteiro](flows/support-triage.md) |
| Escalonamento humano | [Roteiro](flows/human-handoff.md) |
| Consentimento e opt-out | [Roteiro](flows/consent-opt-out.md) |

Comece pelo [contrato comum](CONTRACT.md). Cada roteiro contém entrada, etapas,
exemplo, critérios de saída e medição. Adapte o idioma ao solicitante e confirme
regras atuais do provedor antes de construir um conector.

## Uso com automação

Os [contratos n8n](https://github.com/elidadutra187/n8n-ecommerce-automations)
oferecem projeções de revisão com fixtures, não um serviço de disparo. Integre
apenas após validar origem, tenant, preferência, deduplicação persistente e
resultado do provedor. Não importar listas para ativar campanhas por padrão.

## Cenários de aceite

1. Opt-out chega após enfileirar lembrete: nenhum novo marketing é enviado.
2. Compra chega antes de executar recuperação: lembrete é cancelado.
3. Pessoa assume caso: bot pausa, transfere resumo mínimo e não concorre.
4. Provedor retorna timeout: reconciliar, sem retry cego.
5. Contato pede suporte após opt-out de marketing: atender o pedido específico
   sem reativar campanhas.
6. Evento repete ou chega fora de ordem: estado novo prevalece, sem duplicar ação.
7. Duas lojas compartilham o mesmo identificador local: preferências permanecem isoladas.

São critérios para homologação com seu conector, não resultados de testes de
conversação executados. O antigo roteiro de carrinho com cadência universal,
metas de conversão e urgência artificial foi substituído; cópias históricas
não devem ser usadas como política de operação.

[Licença](LICENSE) · [Segurança](SECURITY.md)
