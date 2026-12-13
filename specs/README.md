# Roadmap do fork — Motorola One Fusion

Base observada em 13/12/2026: main do fork no commit 1296f89eeb2fc1136b3eaf543f09d3a765387662 (versão declarada no Gradle 0.11.2, versionCode 77). Não é uma declaração de release publicada ou segurança homologada. SPEC 01 deve confirmar a proveniência e o HEAD usado; não retroceder automaticamente para 0.11.1.

Alvo: Motorola One Fusion Android 10/API 29, Windows, painel landscape de uso contínuo, preferencialmente USB primeiro, Wi-Fi pareado depois. Sem root. Manter upstream MIT e minSdk 21. Integrações com DoAide e ESP32 são opcionais. Documentação em português, código conforme upstream.

| SPEC | Tema | Depende de | Estado |
|---|---|---|---|
| [01](SPEC-01-auditoria-seguranca.md) | Auditoria de segurança | — | Pendente |
| [02](SPEC-02-ambiente-build.md) | Ambiente e build | 01 | Pendente |
| [03](SPEC-03-compatibilidade-android-10.md) | Compatibilidade API 29 | 02 | Pendente |
| [04](SPEC-04-seguranca-comunicacao.md) | Segurança da comunicação | 01–03 | Pendente |
| [05](SPEC-05-otimizacao-desempenho.md) | Desempenho | 03–04 | Pendente |
| [06](SPEC-06-personalizacao-motorola.md) | Perfil Motorola | 05 | Pendente |
| [07](SPEC-07-integracao-codex.md) | Codex, VS Code, GitHub | 04, 06 | Pendente |
| [08](SPEC-08-gerenciador-carga.md) | Integração opcional de carga | 04, 06 | Pendente |
| [09](SPEC-09-homologacao.md) | Homologação física | 01–06; 07/08 se aprovadas | Pendente |
| [10](SPEC-10-distribuicao.md) | Distribuição e assinatura | 09 | Pendente |

Uma SPEC por branch e PR. Estado: Pendente → Em andamento → Em revisão → Aprovada (após aceite humano e merge), ou Bloqueada. Não avance com risco crítico/alto sem resolução verificada; riscos menores requerem decisão documentada. Se SPEC 01 identificar bloqueio para qualquer execução de build, corrigir em PR isolado aprovado antes da 02, sem antecipar o restante da 04. SPEC 07 e 08 não são pré-requisitos obrigatórios para o painel básico. SPEC 09 só com autorização para aparelho real. SPEC 10 só com autorização para distribuição.

Cada SPEC deve registrar base, escopo, requisitos, critérios de aceite, evidências (comandos, ambiente, contagens e logs redigidos), bloqueios, rollback e decisão. Metas numéricas propostas serão validadas com baseline; não invente medições. Não assuma versões de ferramentas instaladas. Leia AGENTS.md e documentação upstream. O fork é público: apenas fixtures e achados publicáveis.

Início: após aprovação deste PR documental, usar PROMPT-CODEX.md e executar exclusivamente SPEC 01.
