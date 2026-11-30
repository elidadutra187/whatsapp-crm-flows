# Atendimento

**Status:** especificação reutilizável com exemplo fictício; não é conector ativo.

## Entrada e objetivo
Pergunta recebida sobre produto, instalação ou pedido.

Resolver com fonte aprovada e preservar continuidade.

Aplicar primeiro [as regras comuns](../CONTRACT.md), inclusive preferências atuais, idioma, autenticação e templates vigentes.

## Etapas
1. **Identificação mínima:** Solicitar referência do pedido somente se necessária. Validar identidade no canal seguro antes de mostrar dados privados.
2. **Conhecimento:** Consultar base aprovada e indicar a fonte; informação não confirmada vira pendência, não resposta inventada.
3. **Acompanhamento:** Registrar responsável e próximo passo. Não inventar SLA ou prometer devolução já efetuada.
4. **Escalonamento:** Disputa financeira, suspeita de fraude, risco de segurança e pedido explícito de pessoa seguem para human-handoff.

## Exemplo fictício em português
> Entendi sua dúvida. Pode informar a referência do pedido, se ela for necessária para esta consulta? Não envie senha, cartão ou código de acesso.

Adapte ao idioma mais recente do solicitante; não altere o remetente empresarial durante a transferência.

## Saída
Solução confirmada pelo solicitante, encaminhamento humano ou encerramento solicitado.

## Medição
Resolução confirmada, reabertura e tempo até próximo passo; evitar medir apenas fechamento automático.

## Verificação
Testar ausência de permissão, opt-out durante a fila, evento duplicado e transferência humana. Registrar evidência com dados fictícios; não marcar este roteiro como homologado em produção.
