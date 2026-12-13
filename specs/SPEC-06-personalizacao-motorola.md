# SPEC 06 — Perfil Motorola One Fusion
Estado: Pendente | Pré-requisito: 05 aprovada | Branch: spec/06-personalizacao-motorola

## Objetivo e requisitos
Criar perfil/layout opcional de uso contínuo em português brasileiro para Android 10, preservando configuração original e migração. Priorizar tela landscape, CPU/GPU/RAM, armazenamento, rede, relógio e status de conexão, texto legível, contraste, touch targets, modo escuro e brilho controlado pelo usuário. Usar dimensões reais somente após confirmar; emulador com tamanhos representativos. USB preferencial com fallback Wi-Fi pareado se autorizado. Configurar recursos somente leitura por padrão. Avaliar coexistência com DoAide: documentar dependências (WebView, Bluetooth, serviços Android necessários, ADB), não executar debloat. Launcher/autostart e modo imersivo opcionais e reversíveis; garantir saída do painel. Não mudar identidade do app ou assinatura nesta SPEC.

## Critérios de aceite
Layout importável/reversível, pt-BR, sem clipping em tamanhos testados, navegação/saída e estados desconectados claros; testes UI e Android passam. Checklist de coexistência DoAide sem alterações em outro repo; nenhum launcher obrigatório ou mudança em aparelho real.

## Entrega e rollback
Atualizar esta SPEC com base, escopo efetivamente implementado, arquivos, ambiente, comandos, resultados e contagens reais, falhas, riscos residuais, itens não testados e parecer. Executar git diff --check e as suítes upstream afetadas; não mascarar falhas. Abrir PR isolado para revisão; não fazer merge. Documentar reversão do commit e restauração de configurações/artefatos afetados antes de qualquer alteração persistente. Respeitar AGENTS.md.

## Resultados
A preencher pelo Codex.
