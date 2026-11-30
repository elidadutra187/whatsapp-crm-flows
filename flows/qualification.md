# Qualificação

**Status:** especificação reutilizável com exemplo fictício; não é conector ativo.

## Entrada e objetivo
Mensagem recebida de contato que pede informações.

Identificar objetivo sem coletar dados desnecessários.

Aplicar primeiro [as regras comuns](../CONTRACT.md), inclusive preferências atuais, idioma, autenticação e templates vigentes.

## Etapas
1. **Recepção:** Perguntar qual problema ou produto motivou o contato; usar o idioma da mensagem mais recente.
2. **Contexto mínimo:** Pedir apenas categoria, necessidade e restrições relevantes. Não exigir documento ou data de nascimento.
3. **Qualificação:** Registrar necessidade declarada e próximo passo; orçamento é opcional, não classificar pessoas como inferiores por não informá-lo.
4. **Saída:** Encaminhar pedido de orçamento para quote-request; dúvida para atendimento; recusa encerra o fluxo.

## Exemplo fictício em português
> Olá! Qual produto ou solução você procura e o que precisa resolver? Se preferir, posso encaminhar para uma pessoa.

Adapte ao idioma mais recente do solicitante; não altere o remetente empresarial durante a transferência.

## Saída
Necessidade identificada, encaminhamento aceito ou encerramento solicitado.

## Medição
Proporção de conversas com próximo passo acordado; não confundir classificação com venda.

## Verificação
Testar ausência de permissão, opt-out durante a fila, evento duplicado e transferência humana. Registrar evidência com dados fictícios; não marcar este roteiro como homologado em produção.
