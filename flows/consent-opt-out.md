# Consentimento e opt-out

**Status:** especificação reutilizável com exemplo fictício; não é conector ativo.

## Entrada e objetivo
Preferência recebida dentro ou fora do WhatsApp, inclusive durante fila de envio.

Aplicar a preferência atual antes de qualquer novo contato.

Aplicar primeiro [as regras comuns](../CONTRACT.md), inclusive preferências atuais, idioma, autenticação e templates vigentes.

## Etapas
1. **Registro:** Guardar conta/contato, finalidade, origem, instante, versão do aviso e status vigente. Ter telefone ou pedido não equivale a permissão promocional.
2. **Revogação:** Aplicar opt-out imediatamente, invalidar cache e cancelar contatos pendentes da finalidade revogada. Rechecar no instante do envio.
3. **Escopo:** Não converter pedido de suporte em autorização de marketing. Distinguir resposta solicitada pelo cliente de contato iniciado pela empresa.
4. **Retomada:** Não reativar por importação antiga, clique ou retry. Exigir nova manifestação verificável para a finalidade; conservar apenas prova mínima necessária sob política definida.

## Exemplo fictício em português
> Sua preferência foi registrada. Os lembretes desta categoria foram interrompidos. Se precisar de suporte, você pode nos procurar pelo canal oficial.

Adapte ao idioma mais recente do solicitante; não altere o remetente empresarial durante a transferência.

## Saída
Preferência confirmada e filas/cache atualizados; qualquer retomada exige novo registro válido.

## Medição
Tempo de aplicação da revogação e mensagens indevidas após opt-out; nenhum benchmark universal.

## Verificação
Testar ausência de permissão, opt-out durante a fila, evento duplicado e transferência humana. Registrar evidência com dados fictícios; não marcar este roteiro como homologado em produção.
