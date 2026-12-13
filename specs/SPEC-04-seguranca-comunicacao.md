# SPEC 04 — Segurança da comunicação e controles
Estado: Pendente | Pré-requisito: 01–03 aprovadas; risco bloqueador previamente tratado | Branch: spec/04-seguranca-comunicacao

## Objetivo e requisitos
Revisar e remediar achados da auditoria em mudanças pequenas. Preservar administração em loopback, TLS com pinning e chaves de pareamento distintas, USB via túnel próprio; revisar revogação, armazenamento, expiração/replay conforme protocolo, fail-closed e reconexão. Validar allow-lists USB/Wi-Fi, controles por widget e páginas habilitadas, proteção do provider e ToPublic(), WebView e validação de origem. Defaults do perfil de homologação: monitoramento somente leitura; bloquear ações privilegiadas, plugins, clipboard, microfone/contatos, aprovações IA e atualização automática até autorização. Não expor 8765 nem desativar mecanismos de segurança. Criar testes negativos com fixtures e ambiente isolado para ausência/chave inválida, certificado incorreto, revogação, origens e endpoints não permitidos, segredos em respostas/logs e chamadas de comandos não autorizadas.

## Critérios de aceite
Testes positivos de fluxo autorizado e negativos passam em USB simulado e Wi-Fi de teste; comandos arbitrários, configurações administrativas e segredos inacessíveis ao painel; nenhum risco alto/crítico em aberto. Documentar matriz de controles e riscos residuais, sem publicar detalhes de exploração. Não abrir firewall nem instalar em hardware.

## Entrega e rollback
Atualizar esta SPEC com base, escopo efetivamente implementado, arquivos, ambiente, comandos, resultados e contagens reais, falhas, riscos residuais, itens não testados e parecer. Executar git diff --check e as suítes upstream afetadas; não mascarar falhas. Abrir PR isolado para revisão; não fazer merge. Documentar reversão do commit e restauração de configurações/artefatos afetados antes de qualquer alteração persistente. Respeitar AGENTS.md.

## Resultados
A preencher pelo Codex.
