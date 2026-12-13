# SPEC 08 — Integração opcional do gerenciador de carga
Estado: Pendente | Pré-requisito: 04 e 06 aprovadas; autorização específica | Branch: spec/08-gerenciador-carga

## Objetivo e requisitos
Estudar contrato do app Kotlin/ESP32 independente antes de integrar; verificar no repositório real os UUIDs, formato dos dados e capacidades, não presumir telemetria do relé/temperatura. Priorizar leitura local e desacoplada: percentual da bateria do Android; conexão BLE, estado do relé e limites de carga somente se a fonte fornecer dados confirmáveis. Considerar IPC autenticado de menor privilégio, com consentimento e compatibilidade Android 10; não compartilhar chaves BLE nem exigir que PhoneBox assuma conexão exclusiva do ESP32. Falta de dados deve exibir desconhecido, não inferir relé a partir da porcentagem. Usar mocks; não modificar firmware, limites, circuito de potência, lógica de proteção ou outro repositório sem autorização.

## Critérios de aceite
Widget opcional, não afeta painel quando gerenciador está ausente; apresenta dados confiáveis e status indisponível/stale; testes de desconexão e permissões. Nenhum comando de acionamento de relé ou alteração de ciclo; integração real depende de autorização e homologação.

## Entrega e rollback
Atualizar esta SPEC com base, escopo efetivamente implementado, arquivos, ambiente, comandos, resultados e contagens reais, falhas, riscos residuais, itens não testados e parecer. Executar git diff --check e as suítes upstream afetadas; não mascarar falhas. Abrir PR isolado para revisão; não fazer merge. Documentar reversão do commit e restauração de configurações/artefatos afetados antes de qualquer alteração persistente. Respeitar AGENTS.md.

## Resultados
A preencher pelo Codex.
