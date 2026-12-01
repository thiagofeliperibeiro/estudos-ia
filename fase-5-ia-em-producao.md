# Fase 5 — IA em Produção: LLMOps, Governança e Segurança (semanas 33 a 40)

**Objetivo:** colocar o produto em produção de forma que você consiga defender:
seguro, observável, com custo sob controle, com metas de serviço e com um jeito
seguro de mudar e de voltar atrás.

## Disciplinas da FIAP e tópicos

1. **Governança, Segurança e Responsible AI:** LGPD e anonimização com Presidio;
   OWASP Top 10 para LLMs; testes de segurança com Garak e promptfoo; equidade com
   Fairlearn; NIST AI RMF, EU AI Act, ISO 42001, model cards e auditoria.
2. **LLMOps, MLOps e AI Platform Engineering:** ciclo de vida de produtos de IA;
   CI/CD com GitHub Actions; avaliação contínua com DeepEval e Ragas; rastreamento
   com Langfuse e OpenTelemetry; custos, limites de taxa e roteamento com LiteLLM;
   deploy e rollback.
3. **Detecção de Anomalias:** métodos estatísticos e de ML; Isolation Forest; séries
   temporais com Prophet; autoencoders em PyTorch; LLMs como agentes investigativos.
4. **Produto de IA em Produção:** arquitetura de referência; métricas de sucesso e
   SLOs; esteira de deploy e avaliação; reforço de segurança e privacidade; painel
   de custo, qualidade e latência e dossiê técnico.

## Vídeos essenciais

| Vídeo | Canal | Para quê |
|---|---|---|
| [Prompt Injection, explained](https://www.youtube.com/watch?v=FgxwCaL6UTA) | Simon Willison | Rever antes de modelar ameaças |
| [AI Observability with OpenTelemetry & Langfuse](https://www.youtube.com/watch?v=N9fk6raGR6w) | Aman Panjwani | Rastreamento com OpenTelemetry |
| [LiteLLM Monitoring and Observability with OpenTelemetry](https://www.youtube.com/watch?v=x7WPGD0TLjQ) | SigNoz | Gateway de modelos monitorado |
| [MLOps Zoomcamp (playlist)](https://www.youtube.com/playlist?list=PL3MmuxUbc_hIUISrluw_A7wDSmfOhErJK) | DataTalksClub | Módulos de CI/CD e boas práticas |
| [SLIs, SLOs, SLAs, oh my!](https://www.youtube.com/watch?v=tEylFyxbDLE) | Google Cloud Tech | Metas de serviço |
| [Lessons From A Year Building With LLMs](https://www.youtube.com/watch?v=qBHfQT3YtyY) | AI Engineer | Rever a parte de operação e estratégia |
| [Isolation Forests: Identify Outliers in Data](https://www.youtube.com/watch?v=Y1x51i1936M) | Elder Research | Isolation Forest |

## Vídeos complementares

| Vídeo | Canal | Para quê |
|---|---|---|
| [Secure Your AI in 16 Minutes: OWASP Top 10 for LLM Apps](https://www.youtube.com/watch?v=7AuVarlhOtM) | SecureTechIn | Visão rápida dos 10 riscos |
| [Promptfoo Red Teaming](https://www.youtube.com/watch?v=D3Bp2HLSVM4) | GenAI Learning | Teste adversarial com promptfoo |
| [Time Series Anomaly Detection Using Prophet in Python](https://www.youtube.com/watch?v=viMgmLzYP3g) | Grab N Go Info | Anomalias em série temporal |
| [Anomaly Detection with Isolation Forest in Python](https://www.youtube.com/watch?v=BaFXXGgoEyY) | DataTechNotes | Isolation Forest no scikit-learn |

## Sem vídeo bom: use a documentação

- [OWASP para aplicações de IA generativa](https://genai.owasp.org/): a lista oficial dos riscos.
- [Garak](https://github.com/NVIDIA/garak): varredura de vulnerabilidades em LLM.
- [Presidio](https://microsoft.github.io/presidio/): detecção e anonimização de dados pessoais.
- [Fairlearn](https://fairlearn.org/): métricas de equidade.
- [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework),
  [AI Act comentado](https://artificialintelligenceact.eu/) e
  [LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm).
- [Convenções do OpenTelemetry para IA generativa](https://opentelemetry.io/docs/specs/semconv/gen-ai/).

## Roteiro semana a semana

| Semana | Foco | Prática |
|---|---|---|
| 33 | Privacidade e riscos | Anonimizar dados pessoais com Presidio antes do modelo; modelo de ameaças do seu produto pelo OWASP |
| 34 | Teste adversarial, equidade, normas | Rodar Garak e promptfoo contra o produto e corrigir; model card; classificar o produto pelo AI Act |
| 35 | Ciclo de vida, CI/CD, avaliação contínua | Esteira: teste, avaliação, deploy; avaliação rodando em amostra do tráfego real |
| 36 | Rastreamento, custo, roteamento, rollback | OpenTelemetry de ponta a ponta; LiteLLM com limite de gasto e modelo reserva; ensaiar um rollback de prompt e um de modelo |
| 37 | Detecção de anomalias | Aplicar às métricas do seu próprio produto: custo, latência e taxa de falha por hora |
| 38 | Arquitetura de referência e SLOs | Diagrama final; SLOs de latência, disponibilidade e qualidade, com orçamento de erro |
| 39 | Reforço de segurança; painel | Fechar os achados de segurança; painel único de custo, qualidade e latência |
| 40 | Entregável final | Dossiê técnico e apresentação |

## Nível sênior

- **Qualidade também tem SLO.** Além de latência e disponibilidade, uma meta para a
  taxa de respostas corretas, medida por avaliação contínua em tráfego real.
- **A tríade perigosa:** agente com acesso a dado privado, exposição a conteúdo não
  confiável e capacidade de enviar dados para fora. Tendo as três, há vazamento
  possível. O desenho precisa cortar uma delas.
- **Mudança de prompt e de modelo é deploy:** versão, liberação gradual, comparação
  lado a lado com a versão anterior e rollback ensaiado.
- **Custo é métrica de primeira classe:** por requisição, por usuário e por
  funcionalidade, com alerta e teto.
- **Resposta a incidente:** saber reconstruir, pelo rastreamento, o que o agente leu,
  decidiu e fez. Escrever um post-mortem de uma falha real do seu produto.
- **Independência de fornecedor:** conseguir trocar de modelo em um dia, com a suíte
  de avaliação dizendo o que mudou.

## Entregável final (equivale ao "Go Live")

Na FIAP o curso fecha com a disciplina "Produto de IA em Produção" e um dossiê
técnico. Feche igual:

1. O produto no ar, com esteira de deploy e avaliação.
2. Painel de custo, qualidade e latência.
3. SLOs definidos e medidos.
4. Modelo de ameaças, resultado do teste adversarial e o que foi corrigido.
5. **Dossiê técnico:** arquitetura de referência, registros de decisão das cinco
   fases, resultados de avaliação, custos, riscos em aberto.
6. Um post-mortem de uma falha real.
7. Apresentação gravada de 15 minutos, como numa revisão de arquitetura.

## Checklist de saída

- [ ] Sei o custo, a latência p95 e a taxa de acerto do meu produto hoje.
- [ ] Tenho SLO de qualidade, além de latência e disponibilidade.
- [ ] Ensaiei rollback de prompt e de modelo.
- [ ] Rodei teste adversarial e corrigi o que apareceu.
- [ ] Nenhum dado pessoal vai ao modelo sem necessidade.
- [ ] Consigo reconstruir qualquer execução pelo rastreamento.
- [ ] Dossiê técnico e apresentação prontos.
