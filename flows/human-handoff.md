# Escalonamento humano

**Status:** especificação reutilizável com exemplo fictício; não é conector ativo.

## Entrada e objetivo
Pedido explícito de atendimento humano, risco, disputa ou automação sem resposta confiável.

Transferir responsabilidade e interromper respostas concorrentes.

Aplicar primeiro [as regras comuns](../CONTRACT.md), inclusive preferências atuais, idioma, autenticação e templates vigentes.

## Etapas
1. **Pausa:** Marcar human_owned e invalidar os envios automáticos pendentes desta conversa.
2. **Resumo:** Compartilhar apenas assunto, referência interna, passos tentados e pergunta pendente; não copiar histórico integral por padrão.
3. **Atribuição:** Definir pessoa/fila e próximo passo. Comunicar disponibilidade real sem inventar prazo.
4. **Retorno:** Somente o responsável devolve a conversa ao bot; nova mensagem ou cancelamento do cliente prevalece sobre a fila antiga.

## Exemplo fictício em português
> Vou encaminhar sua solicitação para a equipe. Já registrei o contexto necessário para evitar repetir todas as perguntas.

Adapte ao idioma mais recente do solicitante; não altere o remetente empresarial durante a transferência.

## Saída
Pessoa aceita a responsabilidade, atendimento resolvido ou cliente encerra.

## Medição
Tempo até aceite humano e casos sem responsável; separar fila de resolução.

## Verificação
Testar ausência de permissão, opt-out durante a fila, evento duplicado e transferência humana. Registrar evidência com dados fictícios; não marcar este roteiro como homologado em produção.
