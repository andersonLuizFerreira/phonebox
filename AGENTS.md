# PhoneBox — instruções para agentes de desenvolvimento

## Missão e escopo
Adaptar o PhoneBox para servir como painel auxiliar de um Motorola One Fusion, Android 10 (API 29), canal RETBR, build QPLS30.62-41-8, conectado a um PC Windows. Preservar a compatibilidade upstream (minSdk 21) e o licenciamento MIT. DoAide Debloat e o gerenciador de carga Kotlin/ESP32 são projetos independentes; integração é opcional e posterior.

Leia CONTRIBUTING.md, SECURITY.md, PRIVACY.md, docs/DEVELOPMENT.md e specs/README.md antes de trabalhar. Respeite instruções mais específicas existentes nos diretórios e registre conflitos em vez de ignorá-los.

## Processo obrigatório
- Verifique checkout, remotes, branch, git status, HEAD e versão real. Não sobrescreva alterações do usuário. Origin é o fork; upstream é ersinkoc/phonebox. Não faça sync, rebase, reset destrutivo ou push ao upstream sem autorização.
- Execute somente a SPEC explicitamente autorizada. Leia seus pré-requisitos, confirme os PRs anteriores aprovados/mesclados e crie branch spec/NN-descricao a partir da main atual do fork. Não implemente outras SPECs por conveniência.
- Antes de alterar código, inventarie arquitetura, testes e comportamento existente; use evidência (arquivo/linha, SHA, logs). Não presuma que algo descrito no README foi testado.
- Faça diffs pequenos, testes de regressão, documentação em português nas specs e código/comentários/commits em inglês conforme CONTRIBUTING.md. Preserve versões e changelog upstream salvo autorização na SPEC 10.
- Registre resultados na própria SPEC: SHA de base, arquivos, comandos, resultados reais/contagens, falhas, riscos residuais, itens não executados e rollback. Não invente resultados nem marque bloqueios como aprovados.
- Commit e PR somente no fork, com escopo, evidências e critérios de aceite. Não mescle, não publique releases e não comece outra SPEC sem aprovação humana.

## Segurança (não negociável)
- Não execute setup remoto por pipe, binários não auditados, plugins desconhecidos ou scripts de terceiros antes de revisão. Inspecione workflows, scripts, fontes de dependências e ferramentas de build antes de executá-los. Use ambiente isolado, sem privilégios administrativos, dados sintéticos e sem credenciais reais; downloads de dependências somente de origens verificadas e necessários à tarefa.
- Nunca exponha a porta de administração 127.0.0.1:8765; não coloque proxy público nela, não desative TLS/pinning/autenticação, não enfraqueça allow-lists, validação de origem ou proteção de segredos. O celular envia IDs autorizados, não comandos arbitrários. Respeite exceções upstream somente quando explicitamente autorizadas e testadas.
- Inicialmente mantenha integrações externas, execução de comandos, respostas/aprovações de IA, plugins, áudio/microfone, contatos, clipboard, atualização automática e controle ativo desabilitados no ambiente de homologação. Não conceda permissões extras por conveniência.
- Repositório público: nunca versionar tokens, chaves de pareamento, keystores, transcrições, logs pessoais, dados locais ou arquivos de configuração privados. Use fixtures e redação de logs. Vulnerabilidade nova potencialmente explorável: comunique privadamente; no PR público apenas resumo não explorável.
- Não tocar em aparelho físico, instalar APK/serviço, usar ADB contra aparelho real, alterar launcher, firewall, registro, políticas, debloat ou publicar artefatos sem autorização específica. Emulador isolado é permitido após revisão de segurança.

## Validação
Use comandos upstream conforme a plataforma: python tools/check-release.py; dotnet test agent/PhoneBox.Agent.Tests; em tools/ui-tests, npm ci, instalação de Chromium do Playwright e npx playwright test; em android, gradlew lintDebug assembleDebug testDebugUnitTest (gradlew.bat no Windows). Verifique também testes auxiliares na CI vigente e git diff --check. Não reduza cobertura nem suprima falhas NewApi para passar. Se faltar ambiente, registre bloqueio e não declare aprovação.
