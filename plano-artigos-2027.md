# Plano de artigos 2027 — Yure Plácido

Base: 15+ anos Java/Spring, arquitetura distribuída, Kafka em produção, Camunda 7/8, LLM em produção em banco, .NET/PHP/Angular no histórico, mestrado em andamento, espanhol fluente, escritor da série Fundamentos da Comunicação Distribuída.
Cadência sugerida: 2 por mês = 20 artigos em ~10 meses, sem atropelar a busca de emprego e o trabalho.
Regra: nenhum artigo expõe cliente, empregador ou sistema real nomeado; experiência entra como repertório.

## Série Comunicação Distribuída (continuação)
1. **Parte III — Do evento ao código**: consumidor idempotente com Quarkus, Avro e Kafka (roteiro pronto; postar semana que vem).
2. **Parte IV — Kafka sem ilusão**: partições, consumer groups, rebalanceamento e lag como métrica de saúde.
3. **Parte V — Consistência eventual com prazo**: ler o próprio dado depois de escrever, janelas de inconsistência e como comunicar isso ao negócio.
4. **Parte VI — Saga na prática**: compensação não é rollback; o que fazer quando a compensação também falha.

## IA aplicada (diferencial atual)
5. **LLM em produção em sistema bancário**: o que muda quando o modelo sai do notebook e entra no onboarding — validação, fallback, auditoria, custo por chamada. Sem nomear cliente nem métrica interna.
6. **RAG sem ilusão**: chunking, recuperação e avaliação; por que o problema raramente é o modelo.
7. **Agentes de IA no fluxo de desenvolvimento**: onde o agente acelera e onde ele inventa; revisão humana como parte da arquitetura.
8. **Guardrails para LLM em processo regulado**: saída estruturada, trilhas de auditoria e decisão humana no loop.

## Arquitetura e plataforma
9. **Camunda 8 na prática**: Zeebe, workers e o que muda em relação ao Camunda 7 para quem vem do BPM clássico.
10. **Orquestração de processos longos**: timers, compensações e processos que duram dias sem virar cron disfarçado.
11. **Arquitetura de integração em core bancário**: legado, canais e o papel do arquiteto de integração (repertório, sem nomear instituições).
12. **Monólito modular bem feito**: quando não distribuir é a decisão arquitetural correta — ponte com a abertura da Parte I.
13. **ADRs que sobrevivem**: registrar decisão, contexto e consequência; retoma o artigo de Agilidade e Arquitetura de 2020 com 6 anos a mais de estrada.

## Engenharia e carreira técnica
14. **Observabilidade além do dashboard**: tracing distribuído, correlação por eventId e o log que responde pergunta de negócio.
15. **Testes de arquitetura**: fitness functions, ArchUnit e o teste que impede a fronteira de apodrecer.
16. **Migração de legado sem big bang**: estrangulamento, BFF e convivência entre .NET e Java — repertório de migrações reais, sem nomear empresas.
17. **Quarkus em produção**: tempo de startup, memória e o que o modo nativo cobra em troca.
18. **O arquiteto que ainda programa**: por que desenho sem código vira opinião, e como manter a mão sem virar gargalo do time.

## Escrita em espanhol (audiência LATAM/Espanha)
19. **Fundamentos de la comunicación distribuida — Parte I en español**: tradução adaptada da série, mirando o mercado onde ele já trabalha e busca vagas.
20. **Idempotencia y outbox en la práctica**: versão em espanhol do núcleo da Parte II, com o exemplo do e-commerce.

## Sequência sugerida
- Dez/2026: Parte II (esta semana) e Parte III (semana que vem).
- Jan–fev/2027: 5 (LLM em produção) e 2 (Kafka operacional) — temas quentes para recrutador.
- Mar–abr/2027: 9 (Camunda 8) e 3 (consistência eventual).
- Mai–jun/2027: 19 (série em espanhol) e 12 (monólito modular).
- Restante do ano: alternar série, IA e arquitetura conforme o que o trabalho trouxer de repertório novo.

## Atualização 22/12/2026 — série Camunda com o learning lab
Decisão do Yure: série Camunda nos primeiros meses, mirando também clientes antigos, e não só migração — explorar o Camunda 8 em si. Repositório companheiro: https://github.com/yureplacido/camunda8-learning-lab (domínio de originação de crédito, spec do modelo mental 7→8).
- C1. Camunda 7 vs. 8: o que muda no modelo mental (engine embarcada vs. Zeebe, delegados vs. job workers, variáveis, listeners, transações).
- C2. Como migrar do 7 para o 8 sem parar a operação (inventário, redesenho, convivência, critérios de corte).
- C3. Explorando o Camunda 8: Zeebe, Operate, Tasklist, Optimize e Connectors — o que cada peça resolve.
- C4. Processos longos no Camunda 8: timers, mensagens, correlação e compensação no lab de crédito.
- C5. Do zero à certificação Camunda 8: trilha de estudo pública usando o lab, capítulo a capítulo.
Sequência: Parte II (semana de 22/12), Parte III (semana seguinte), C1 e C3 em janeiro, C2 e C4 em fevereiro, C5 ao longo do semestre conforme o lab avança.

## Livros (decisão do Yure, 22/12/2026)
Tudo ou quase tudo será transformado em livros. A série Fundamentos da Comunicação Distribuída será um livro: artigos como capítulos, diagramas numerados contínuos, exemplos de código e repositórios companheiros. Implicações práticas: manter numeração e terminologia consistentes entre artigos, evitar referências datadas, guardar fontes editáveis (MD + Mermaid) de tudo.
