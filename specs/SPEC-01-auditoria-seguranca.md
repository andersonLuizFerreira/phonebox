# SPEC 01 — Auditoria de segurança
Estado: Pendente | Pré-requisito: nenhum | Branch: spec/01-auditoria-seguranca

## Objetivo
Decidir se o fork pode avançar para compilação isolada. Não equivale a autorização de instalação.

## Escopo
- Identificar commit, versão, origem upstream, MIT, histórico relevante e advisories oficiais; verificar por fonte primária a alegação GHSA-j6qc-pm3p-fhg7 e a correção correspondente no SHA real. Se não confirmável, registrar como tal. Não presumir ausência de vulnerabilidades.
- Inventariar Kotlin/WebView, agente .NET, JS, scripts, workflows, submódulos, binários, dependências diretas/transitivas disponíveis estaticamente, locks, origens e mecanismos de atualização. Inspecionar setup.ps1/setup.sh, scripts/build, ações GitHub, downloads, checksums, assinaturas e fallback de release APK para chave debug observado no Gradle.
- Modelar fronteiras: PC local/usuário, celular, outro app Android, USB/ADB, Wi-Fi/LAN/browser, internet, plugins, integrações IA e armazenamento. Revisar UsbLink.cs, Lan.cs, AgentLink, UsbKeyProvider, AndroidManifest, ToPublic(), controles por widget, bridges WebView, XSS, CSRF/rebinding, endpoints, pareamento/revogação, logs, permissões, autostart e atualizações.
- Mapear dados/egress: sessões, tokens, clipboard, áudio, contatos, GitHub e APIs externas. Conferir PRIVACY.md e defaults reais; diferenciar funcionalidades opt-in de comportamento comprovado.
- Matriz de achados com severidade justificada, evidência arquivo/linha/SHA, impacto, mitigação, status e SPEC responsável. Checar CVEs de dependências com fontes oficiais quando acessíveis; declarar cobertura e data. Análise estática primeiro; nenhuma execução de setup, agente, APK ou ADB.
- Não alterar código funcional. Em fork público, detalhes exploráveis/segredos vão por canal privado (SECURITY.md), nunca em issues, PR ou logs públicos.

## Aceite
Inventário e mapa de fluxos completos para superfícies de alto risco; verificação documentada das correções upstream; cada achado classificado e rastreável; conclusão aprovado para build isolado / condicionado / bloqueado. Riscos altos/críticos sem correção verificada impedem avanço de execução. Falta de acesso/scan é lacuna, não aprovação.

## Entrega e rollback
Relatório publicável na SPEC ou docs/auditoria com limitações e plano de remediação. git diff --check e revisão do diff; outros testes não executados devem constar. Sem mudança de runtime, rollback por revert do commit documental.

## Resultados
A preencher pelo Codex: base, evidências, achados, testes, bloqueios e decisão.
