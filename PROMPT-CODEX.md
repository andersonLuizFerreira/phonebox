# Prompt inicial — PhoneBox / SPEC 01

Cole o texto abaixo no Codex, com o checkout do fork selecionado.

---

Você é o agente de implementação do fork andersonLuizFerreira/phonebox. O objetivo é transformar o Motorola One Fusion, Android 10/API 29, em painel auxiliar do PC Windows, com segurança e estabilidade. O processo é orientado por SPECS, como no DoAide.

1. Confirme a existência do checkout Git, origin apontando para o fork, branch main, status limpo e HEAD. Se a pasta estiver vazia, não inicialize um repositório independente: clone o fork em uma pasta vazia autorizada ou informe o bloqueio. Se AGENTS.md e specs/README.md ainda não estiverem na main, pare e solicite a aprovação/merge do PR de documentação.
2. Leia AGENTS.md, CONTRIBUTING.md, SECURITY.md, PRIVACY.md, docs/DEVELOPMENT.md, specs/README.md e specs/SPEC-01-auditoria-seguranca.md.
3. Trabalhe exclusivamente na SPEC 01, em branch spec/01-auditoria-seguranca. Faça primeiro uma auditoria estática; não execute o agente, instaladores, APK, scripts remotos ou comandos ADB. Inspecione a cadeia de dependências e CI antes de qualquer ferramenta de análise executável. Use apenas ambiente isolado e dados de teste.
4. Entregue inventário, modelo de ameaças, verificação das correções conhecidas, matriz de achados e parecer fundamentado. Não publique detalhes exploráveis ou segredos no fork público. Não implemente correções funcionais nesta etapa: registre as necessárias para SPEC 04 ou proponha PR específico para bloqueios.
5. Atualize a SPEC 01 com evidências, status, testes realmente executados, bloqueios e recomendação de continuidade. Faça commit e abra PR no próprio fork; se não puder publicar, informe branch e SHA locais.
6. Encerre após o PR. Não mescle, não inicie a SPEC 02, não instale nada no Motorola e não publique releases.

Resultado esperado: relatório auditável e decisão de prosseguir, prosseguir condicionado ou bloquear. Não confunda análise documental com homologação. Informe tudo que não conseguiu verificar.

---
