# SPEC 05 — Desempenho e estabilidade
Estado: Pendente | Pré-requisito: 03–04 aprovadas | Branch: spec/05-otimizacao-desempenho

## Objetivo e requisitos
Medir baseline antes de otimizar no emulador API 29 e agente isolado: tempo de abertura até painel interativo, heap/memória, CPU, tráfego, tamanho de assets, polling/SSE e estabilidade. Usar layout fixo representativo, mesmo ambiente e ao menos cinco inicializações frias/quentes; registrar mediana e pior caso, parâmetros e logs. Investigar relatos de timeout/carregamento e ADB shutdown por fonte primária, sem assumir que persistem no HEAD. Avaliar carregamento sob demanda de widgets/idiomas, recursos e frequências de atualização; não remover funcionalidades nem enfraquecer segurança. Testar desconexão e reconexão, suspensão, renderer e encerramento de Windows em ambiente seguro. Metas propostas, sujeitas à aprovação após baseline: reduzir latência e memória sem regressão de funcionalidade; não inventar limites absolutos do Motorola.

## Critérios de aceite
Comparação antes/depois reproduzível com métricas e amostra; nenhuma regressão de testes, segurança ou estabilidade. Se não houver ganho demonstrável, manter código original e registrar. Evidência física fica na SPEC 09; não ampliar timeout como única correção sem causa demonstrada.

## Entrega e rollback
Atualizar esta SPEC com base, escopo efetivamente implementado, arquivos, ambiente, comandos, resultados e contagens reais, falhas, riscos residuais, itens não testados e parecer. Executar git diff --check e as suítes upstream afetadas; não mascarar falhas. Abrir PR isolado para revisão; não fazer merge. Documentar reversão do commit e restauração de configurações/artefatos afetados antes de qualquer alteração persistente. Respeitar AGENTS.md.

## Resultados
A preencher pelo Codex.
