# SPEC 10 — Assinatura, empacotamento e distribuição
Estado: Pendente | Pré-requisito: 09 aprovada; autorização explícita de publicação | Branch: spec/10-distribuicao

## Objetivo e requisitos
Preparar artefatos Android/Windows rastreáveis e versão do fork, mantendo MIT e avisos upstream. Revisar identidade do pacote, compatibilidade/migração com upstream e chaves de pareamento; não mudar applicationId sem tratar provider, ADB, deep links e descoberta. Para release, impedir fallback para debug key observado no Gradle; keystore privado fora do Git, sem segredos em CI/logs, documentar armazenamento e recuperação. Avaliar assinatura Authenticode e declarar se ausente; não burlar SmartScreen. Empacotar APK/agent correspondentes, SHA-256, manifest de dependências/SBOM quando viável, instruções manuais e rollback. Atualizações somente por canal explicitamente confiável, sem auto-update upstream sobrescrever fork; não reutilizar credenciais ou publicar binários não revisados.

## Critérios de aceite
Build de release verificado, APK assinado com chave própria, hash e identidade validados, documentação de instalação/desinstalação/rollback, revisão da cadeia de atualização, segurança e licença. Publicação apenas após autorização; se assinatura Windows indisponível, registrar restrição e não apresentar como assinada.

## Entrega e rollback
Atualizar esta SPEC com base, escopo efetivamente implementado, arquivos, ambiente, comandos, resultados e contagens reais, falhas, riscos residuais, itens não testados e parecer. Executar git diff --check e as suítes upstream afetadas; não mascarar falhas. Abrir PR isolado para revisão; não fazer merge. Documentar reversão do commit e restauração de configurações/artefatos afetados antes de qualquer alteração persistente. Respeitar AGENTS.md.

## Resultados
A preencher pelo Codex.
