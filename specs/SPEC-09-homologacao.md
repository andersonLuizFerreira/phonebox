# SPEC 09 — Homologação em aparelho físico
Estado: Pendente | Pré-requisito: 01–06 aprovadas; 07/08 apenas se incluídas; autorização explícita para hardware | Branch: spec/09-homologacao

## Objetivo e requisitos
Preparar checklist, backup/configuração original, plano de recuperação e aprovação do proprietário antes de ADB ou instalação. Confirmar Motorola One Fusion, Android/API, build RETBR, WebView e recursos disponíveis; usar APK e agente do mesmo SHA auditado com hashes. Validar em Windows sem privilégios elevados: USB com cabo de dados, autorização ADB limitada, pareamento e revogação; Wi-Fi isolado opcional; inicialização/reboot, reconexão, perda de rede, suspensão, tela, temperatura e consumo, encerramento do agente, funcionamento com DoAide/gerenciador somente se autorizados. Teste de bancada supervisionado antes de uso contínuo; proposta de teste de estabilidade 24h, somente após aprovação das condições e acompanhamento do usuário. Não testar comandos privilegiados em máquina de produção, não alterar launcher/serviços sem autorização.

## Critérios de aceite
Matriz de casos com ambiente, SHA, passos, resultados, logs redigidos, métricas e evidências reais; painel básico opera de forma estável e segura, rollback demonstrado, sem falhas críticas/altas. Falhas bloqueiam distribuição. Aprovação humana explícita; não declarar sucesso sem aparelho físico.

## Entrega e rollback
Atualizar esta SPEC com base, escopo efetivamente implementado, arquivos, ambiente, comandos, resultados e contagens reais, falhas, riscos residuais, itens não testados e parecer. Executar git diff --check e as suítes upstream afetadas; não mascarar falhas. Abrir PR isolado para revisão; não fazer merge. Documentar reversão do commit e restauração de configurações/artefatos afetados antes de qualquer alteração persistente. Respeitar AGENTS.md.

## Resultados
A preencher pelo Codex.
