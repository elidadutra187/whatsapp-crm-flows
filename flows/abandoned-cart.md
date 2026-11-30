# Recuperação de carrinho

**Status:** especificação reutilizável com exemplo fictício; não é conector ativo.

## Entrada e objetivo
Evento autenticado de abandono, com carrinho ainda válido e permissão atual para esta finalidade.

Oferecer ajuda sem inventar escassez ou conceder desconto automaticamente.

Aplicar primeiro [as regras comuns](../CONTRACT.md), inclusive preferências atuais, idioma, autenticação e templates vigentes.

## Etapas
1. **Pré-envio:** Rever compra, expiração do carrinho, ticket aberto, opt-out e supressões imediatamente antes do envio.
2. **Contato:** Gerar uma proposta de lembrete para revisão. Cadência e limite de contatos devem ser definidos pela operação; não há sequência universal de três disparos.
3. **Resposta:** Interromper automação ao receber resposta. Dúvida vai para atendimento; pedido de pessoa vai para human-handoff.
4. **Conclusão:** Compra confirmada interrompe todos os lembretes pendentes; clique não prova compra. Não adicionar automaticamente a públicos de mídia.

## Exemplo fictício em português
> Você pediu para receber ajuda sobre sua compra na Loja Aurora. Seu carrinho ainda pode ser consultado no canal oficial. Precisa de ajuda? Para não receber estes lembretes, responda SAIR.

Adapte ao idioma mais recente do solicitante; não altere o remetente empresarial durante a transferência.

## Saída
Compra, resposta, expiração, opt-out, ausência de permissão ou limite de contato atingido.

## Medição
Pedidos recuperados / carrinhos elegíveis no período definido, com janela e atribuição explícitas. Receita atribuída não é lucro nem prova causal.

## Verificação
Testar ausência de permissão, opt-out durante a fila, evento duplicado e transferência humana. Registrar evidência com dados fictícios; não marcar este roteiro como homologado em produção.
