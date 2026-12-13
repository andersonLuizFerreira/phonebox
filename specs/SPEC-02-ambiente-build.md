# SPEC 02 — Ambiente e compilação
Estado: Pendente | Pré-requisito: 01 aprovada; riscos de execução resolvidos | Branch: spec/02-ambiente-build

## Objetivo e requisitos
Estabelecer build rastreável, sem instalar componentes no aparelho real. Inventariar Windows, arquitetura, Git, .NET 10 SDK, JDK 17, Android SDK Platform 35, build-tools, Gradle wrapper, Python 3, Node 22 e npm; não presumir o SDK instalado. Conferir hashes do wrapper, fontes de pacotes, dependências fixadas e scripts auditados. Documentar instalação manual de ferramentas faltantes; não executar instaladores remotos por pipe nem conceder admin. Usar diretório isolado, cache controlado e sem credenciais. Compilar APK debug e agente Windows para arquitetura detectada, sem iniciar agente em produção. Repetir build limpo, registrar SHA-256 dos artefatos e diferenças explicáveis (não alegar igualdade bit a bit sem verificar). Executar testes upstream e CI aplicáveis.

## Critérios de aceite
APK debug e agente Windows gerados a partir do SHA registrado; lintDebug, testDebugUnitTest, assembleDebug, dotnet test, Playwright, check-release e testes auxiliares aplicáveis passam ou bloqueiam aceite com justificativa. Documentar comandos PowerShell, versões, hashes, dependências, caminhos relativos e como repetir. Nenhuma instalação física ou publicação.

## Entrega e rollback
Atualizar esta SPEC com base, escopo efetivamente implementado, arquivos, ambiente, comandos, resultados e contagens reais, falhas, riscos residuais, itens não testados e parecer. Executar git diff --check e as suítes upstream afetadas; não mascarar falhas. Abrir PR isolado para revisão; não fazer merge. Documentar reversão do commit e restauração de configurações/artefatos afetados antes de qualquer alteração persistente. Respeitar AGENTS.md.

## Resultados
A preencher pelo Codex.
