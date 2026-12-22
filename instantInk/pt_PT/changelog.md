---
layout: default
title: Plugin HP instantInk - Registo de alterações
lang: pt_PT
pluginId: instantInk
---

# Importante ler!

**Encontrará abaixo as notas, as novidades e as correções de cada versão do plugin**

**Nota**: caso uma atualização não conste desta lista, isso significa que se trata apenas de alterações menores, como atualizações na documentação ou correções de pequenos erros.


# 2026-12-19 [+]

Correções:
 - Widget: erro na instrução getHistory


# 2026-12-19 [+]

Novidades:
 - Pequenos ajustes no widget


# 2026-12-13 [+]

Novidades:
 - Novo design do widget


# 2026-09-21 [+]

Passagem para a versão estável da versão beta 28/08/2026 - Primeira versão estável do plugin!

Atenção: a versão mínima necessária do Jeedom é a v4.4 e o Debian 11!


# 2026-08-28 [~]

Correções a seguir:
 - Registo da mensagem «expired shellSessionId» no modo ERROR para notificação no centro de mensagens Jeedom
 - Eliminação prévia dos tokens aquando da atualização do shellSessionId


# 2026-06-07 [~]

Primeira versão do plugin HP instantInk (instantInk)
 - Início de sessão na conta HP Smart através da API (nuvem)
 - Ligação local à impressora (se esta o permitir)
 - Recuperação de informações do pacote: período, número de páginas do pacote, número de páginas transferidas, número de páginas adicionais, preço do pacote, preço fora do pacote, histórico dos últimos 12 meses
 - Verificação do nível dos cartuchos de tinta preta, ciano, magenta e amarela
 - Widget personalizado
