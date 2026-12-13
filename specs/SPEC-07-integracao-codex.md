# SPEC 07 — Integração Codex, VS Code e GitHub
Estado: Pendente | Pré-requisito: 04 e 06 aprovadas; autorização específica | Branch: spec/07-integracao-codex

## Objetivo e requisitos
Inventariar integrações upstream existentes para sessões e quotas do Codex e GitHub/CI. Verificar compatibilidade com Codex local e VS Code sem instalar extensões ou executar hooks desconhecidos. Priorizar indicadores somente leitura (estado da sessão, modelo/uso quando disponível, status de PR/CI). Identificar origem e precisão de cada indicador; não prometer quotas se fonte indisponível. Usar mocks, dados sintéticos e mínimo de privilégios; qualquer autenticação real requer aprovação. Não expor tokens, transcrições, caminhos pessoais, prompts ou logs. Aprovação/negação remota de comandos, respostas a sessões e macros permanecem desabilitadas; eventual habilitação exige SPEC e aceite separados.

## Critérios de aceite
Widgets read-only com estados vazio/erro/offline, dados de fixture corretos, testes de ausência de segredos e ações; nenhuma ampliação de permissões ou integração ativa não autorizada. Documentar configuração opcional e como desligar/remover. Não alterar DoAide.

## Entrega e rollback
Atualizar esta SPEC com base, escopo efetivamente implementado, arquivos, ambiente, comandos, resultados e contagens reais, falhas, riscos residuais, itens não testados e parecer. Executar git diff --check e as suítes upstream afetadas; não mascarar falhas. Abrir PR isolado para revisão; não fazer merge. Documentar reversão do commit e restauração de configurações/artefatos afetados antes de qualquer alteração persistente. Respeitar AGENTS.md.

## Resultados
A preencher pelo Codex.
