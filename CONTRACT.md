# Contrato operacional dos fluxos

## Identidade e finalidade

Mapear a loja pela instalação autenticada, nunca pelo telefone ou ID enviado
sem verificação. Isolar contatos, preferências, histórico e filas por conta.
Usar referências internas fictícias nos exemplos; dados pessoais ficam no CRM
autorizado, com acesso e retenção definidos. Não solicitar senhas, cartões,
tokens, códigos OAuth ou dados de terceiros para qualificar ou prestar suporte.

O consentimento/permissão deve corresponder à finalidade e à preferência atual.
Os roteiros adotam uma abordagem conservadora: sem evidência adequada, não
iniciar marketing. Isto não é certificação jurídica nem afirmação de que existe
uma única forma universal de opt-in. Conferir as políticas vigentes da plataforma,
as regras aplicáveis à operação e templates/janelas antes de implementar.

[Política oficial WhatsApp Business](https://whatsappbusiness.com/policy/)
e [orientação oficial Meta](https://eventsmanager.facebook.com/business/learn/lessons/whatsapp-business-policy-compliance),
consultadas em 30/11/2026. Respeitar pedidos de interrupção dentro ou fora do
WhatsApp e oferecer uma forma clara de registrar a preferência.

## Precedência no envio

```mermaid
flowchart TD
 A[Evento autenticado] --> B{Duplicado ou antigo?}
 B -->|Sim| X[Descartar sem envio]
 B -->|Não| C{Preferência atual permite a finalidade?}
 C -->|Não| X
 C -->|Sim| D{Conversa sob controle humano?}
 D -->|Sim| H[Responsável humano]
 D -->|Não| E{Template e janela adequados?}
 E -->|Não| H
 E -->|Sim| F[Revalidar preferência e registrar intenção]
 F --> G[Enviar pelo provedor autorizado]
 G --> I{Resultado desconhecido?}
 I -->|Sim| J[Reconciliar antes de repetir]
 I -->|Não| K[Registrar resultado mínimo]
```

Deduplicar por conta, evento e finalidade com registro persistente atômico.
Cancelar filas e invalidar caches após compra, opt-out, encerramento ou controle
humano. Não restaurar uma preferência antiga após evento mais recente. Não
prometer exatamente uma entrega; timeout pode ocorrer após aceitação pelo provedor.

## Conteúdo e atendimento

Responder no idioma mais recente do solicitante. Usar a identidade empresarial
correta, inclusive no e-mail de suporte; para aplicativos ELUNA Lab, a conta
autorizada é a conexão Gmail ElunaLab, remetente elunalab@gmail.com. Se indisponível,
não substituir pela conta pessoal. Estes arquivos não enviam nenhuma mensagem.

Não inventar escassez, prazo, desconto, disponibilidade, resultado comercial ou
correção de bug. Cupom e oferta só após confirmação da política comercial vigente.
Templates ilustrativos não são aprovação da Meta. Revisar conteúdo antes do envio.

## Registro mínimo

Conta, referência interna de contato/conversa, finalidade, estado, responsável,
próxima ação e evento de mudança. Não guardar mensagem completa, endereço,
pagamento ou anexos em logs de automação por padrão. Definir acesso, retenção,
exclusão e prova mínima da preferência antes de usar dados reais.
