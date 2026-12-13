# SPEC 03 — Compatibilidade Android 10
Estado: Pendente | Pré-requisito: 02 aprovada | Branch: spec/03-compatibilidade-android-10

## Objetivo e requisitos
Auditar chamadas de API >29 e >21, guards, permissões e comportamento de lifecycle no API 29. Preservar minSdk 21 e lint NewApi fatal; revisar fullscreen, orientation, WebView, serviços, intents, receiver, provider, notificações e recuperação do renderer. Confirmar versão Chromium do emulador; upstream declara Chromium 83 como mínimo funcional e 105 para escala completa. Validar sintaxe JS e fallback de APIs; não forçar atualização insegura de WebView. Testar em emulador API 29 sem dados reais: abertura fria/quente, landscape, toque, navegação, reconexão simulada, recriação de Activity, suspensão/retorno e falha do renderer. Usar mock de agente, sem credenciais. Se uma incompatibilidade for confirmada, criar teste regressivo e patch mínimo.

## Critérios de aceite
Sem chamadas incompatíveis não protegidas, lint e testes upstream verdes, casos em emulador com resultados/versões documentados. Painel legível sem crash no cenário API 29 testado. Se emulador ou WebView representativo indisponível, registrar bloqueio; aparelho físico permanece pendente na SPEC 09.

## Entrega e rollback
Atualizar esta SPEC com base, escopo efetivamente implementado, arquivos, ambiente, comandos, resultados e contagens reais, falhas, riscos residuais, itens não testados e parecer. Executar git diff --check e as suítes upstream afetadas; não mascarar falhas. Abrir PR isolado para revisão; não fazer merge. Documentar reversão do commit e restauração de configurações/artefatos afetados antes de qualquer alteração persistente. Respeitar AGENTS.md.

## Resultados
A preencher pelo Codex.
