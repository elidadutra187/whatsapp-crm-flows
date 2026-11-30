# Suporte técnico

**Status:** especificação reutilizável com exemplo fictício; não é conector ativo.

## Entrada e objetivo
Solicitação sobre falha ou funcionamento de aplicativo.

Reproduzir com segurança sem pedir credenciais.

Aplicar primeiro [as regras comuns](../CONTRACT.md), inclusive preferências atuais, idioma, autenticação e templates vigentes.

## Etapas
1. **Triagem:** Registrar app, plataforma, etapa e mensagem de erro sanitizada. Identificadores de loja ficam restritos ao suporte autorizado.
2. **Diagnóstico:** Pedir passos de reprodução e, se necessário, evidência com tokens, dados de clientes e valores financeiros ocultos.
3. **Investigação:** Separar falha de acesso, instalação, integração e interface; consultar estado salvo e logs sanitizados sem polling desnecessário.
4. **Responsável:** Segurança, cobrança e casos não reproduzidos seguem para pessoa responsável. Nunca prometer correção implantada sem verificar o resultado.

## Exemplo fictício em português
> Em qual aplicativo e etapa ocorreu o problema? Descreva os passos sem enviar senhas, tokens, códigos OAuth ou dados dos seus clientes.

Adapte ao idioma mais recente do solicitante; não altere o remetente empresarial durante a transferência.

## Saída
Caso resolvido com evidência, encaminhado com contexto mínimo ou acompanhamento acordado.

## Medição
Reprodução, reabertura e resolução verificada; não contar diagnóstico presumido como correção.

## Verificação
Testar ausência de permissão, opt-out durante a fila, evento duplicado e transferência humana. Registrar evidência com dados fictícios; não marcar este roteiro como homologado em produção.
