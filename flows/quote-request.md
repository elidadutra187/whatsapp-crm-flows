# Orçamento

**Status:** especificação reutilizável com exemplo fictício; não é conector ativo.

## Entrada e objetivo
Solicitação explícita de orçamento.

Coletar requisitos e apresentar proposta revisada por responsável.

Aplicar primeiro [as regras comuns](../CONTRACT.md), inclusive preferências atuais, idioma, autenticação e templates vigentes.

## Etapas
1. **Escopo:** Pedir SKU/categoria, quantidade e requisitos indispensáveis; confirmar informações já fornecidas em vez de perguntar de novo.
2. **Disponibilidade:** Consultar catálogo e política comercial autorizados; não prometer prazo, estoque, desconto ou frete sem confirmação.
3. **Proposta:** Responsável revisa preço, validade, condições e referência do orçamento. Não cobrar ou criar assinatura neste fluxo.
4. **Resposta:** Aceite encaminha para checkout oficial; dúvida retorna ao responsável; silêncio não autoriza uma sequência promocional.

## Exemplo fictício em português
> Para preparar o orçamento, qual item e quantidade você precisa? Vou confirmar as condições com a equipe antes de apresentar a proposta.

Adapte ao idioma mais recente do solicitante; não altere o remetente empresarial durante a transferência.

## Saída
Proposta entregue e encaminhada, recusa ou prazo de revisão definido pelo responsável.

## Medição
Orçamentos com resposta e tempo de resolução medido; definir amostra, dias úteis e pendências.

## Verificação
Testar ausência de permissão, opt-out durante a fila, evento duplicado e transferência humana. Registrar evidência com dados fictícios; não marcar este roteiro como homologado em produção.
