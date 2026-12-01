# Fase 1 — Fundamentos de IA, Machine Learning e MLOps (semanas 1 a 8)

**Objetivo:** ter base de ML clássico e de deep learning suficiente para decidir
quando um problema pede regra, modelo treinado ou LLM, e saber levar um modelo do
notebook até uma API monitorada.

É a fase em que o engenheiro de software mais costuma ter lacuna. Não pule.

## Disciplinas da FIAP e tópicos

1. **Fundamentos de IA e AI Engineering:** ambiente com Python, uv, Jupyter e Git;
   primeiro modelo preditivo com scikit-learn; primeira integração com APIs de LLM
   (OpenAI e Anthropic); critérios para escolher entre regra, ML e LLM;
   desenvolvimento com agentes de código, do prompt ao pull request, e revisão de
   código gerado por IA.
2. **Machine Learning Moderno:** aprendizado supervisionado e não supervisionado com
   scikit-learn; árvores, ensembles e XGBoost; avaliação, validação cruzada e
   overfitting; redes neurais e deep learning com PyTorch; comparação de modelos
   para produção.
3. **ML Aplicado e MLOps:** pipelines de dados e engenharia de features; rastreamento
   de experimentos e versionamento com MLflow e DVC; deploy por API com FastAPI e
   Docker; monitoramento de drift com Evidently; CI/CD com GitHub Actions.
4. **Computer Vision:** OpenCV; CNNs e transfer learning; detecção e segmentação com
   YOLO e Segment Anything; classificadores servidos como API.

## Vídeos essenciais

| Vídeo | Canal | Para quê |
|---|---|---|
| [Software Is Changing (Again)](https://www.youtube.com/watch?v=LCEmiRjPEtQ) | Y Combinator (Andrej Karpathy) | Onde o engenheiro entra na era dos LLMs |
| [How I use LLMs](https://www.youtube.com/watch?v=EWvNQjAaOHw) | Andrej Karpathy | Uso prático de LLMs no dia a dia |
| [Claude Code best practices](https://www.youtube.com/watch?v=gv0WHhKelSE) | Anthropic | Trabalhar com agente de código |
| [Scikit-Learn Course](https://www.youtube.com/watch?v=pqNCD_5r0IU) | freeCodeCamp.org | ML clássico com scikit-learn |
| [Machine Learning Fundamentals: Cross Validation](https://www.youtube.com/watch?v=fSytzGwwBVw) | StatQuest | Validação cruzada |
| [XGBoost Part 1: Regression](https://www.youtube.com/watch?v=OtD8wVaFm6E) | StatQuest | Como o XGBoost funciona (série de 4) |
| [But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk) | 3Blue1Brown | Intuição de redes neurais (siga a série) |
| [Building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) | Andrej Karpathy | Backpropagation implementado do zero |
| [Learn PyTorch for deep learning in a day](https://www.youtube.com/watch?v=Z_ikDlimN6A) | Daniel Bourke | PyTorch completo, cerca de 25 horas: use por capítulos |
| [MLOps Zoomcamp (playlist)](https://www.youtube.com/playlist?list=PL3MmuxUbc_hIUISrluw_A7wDSmfOhErJK) | DataTalksClub | Rastreamento de experimentos, deploy, monitoramento, CI/CD |
| [Stanford CS231N, 2025 (playlist)](https://www.youtube.com/playlist?list=PLoROMvodv4rOmsNzYBMe0gJY2XS8AQg16) | Stanford Online | Visão computacional: aulas de CNN e de detecção |

## Vídeos complementares

| Vídeo | Canal | Para quê |
|---|---|---|
| [Ultimate MLOps Full Course in One Video](https://www.youtube.com/watch?v=w71RHxAWxaM) | DSwithBappy | DVC, MLflow, Docker, FastAPI e GitHub Actions num projeto só |
| [OpenCV Course - Full Tutorial with Python](https://www.youtube.com/watch?v=oXlwWbU8l2o) | freeCodeCamp.org | OpenCV |
| [YOLO11: How to Train for Object Detection](https://www.youtube.com/watch?v=jE_s4tVgPHA) | Roboflow | Treinar YOLO com dados próprios |

## Roteiro semana a semana

| Semana | Foco | Prática |
|---|---|---|
| 1 | Ambiente; primeira predição; primeira chamada de LLM | Projeto com `uv`; um modelo no scikit-learn; uma chamada à API da OpenAI e uma à da Anthropic |
| 2 | Regra x ML x LLM; agentes de código | Resolver a mesma tarefa de classificação de 3 jeitos e comparar; abrir um PR feito com agente e revisar linha a linha |
| 3 | Supervisionado, validação, overfitting | Conjunto de dados tabular real; baseline; validação cruzada; achar e corrigir um vazamento de dados |
| 4 | Ensembles, XGBoost, redes neurais | XGBoost x rede em PyTorch no mesmo problema; micrograd do Karpathy digitando junto |
| 5 | Pipelines, MLflow, DVC | Pipeline reprodutível; todos os experimentos no MLflow; dados versionados |
| 6 | FastAPI, Docker, CI/CD, drift | Modelo servido em contêiner; GitHub Actions rodando testes; relatório de drift no Evidently |
| 7 | Computer vision | Transfer learning num classificador de imagens e YOLO ajustado, no Colab; servir um deles como API |
| 8 | Entregável | Fechar o serviço e os registros de decisão |

## Nível sênior

- **Baseline primeiro.** Todo modelo é comparado com uma regra simples e com um LLM
  sem treino. Se o ganho não paga a manutenção, a regra vence.
- **Vazamento de dados e separação temporal:** saber apontar no próprio pipeline onde
  informação do futuro poderia entrar no treino.
- **Métrica ligada ao custo do erro:** escolher o limiar de decisão pelo custo de
  falso positivo x falso negativo, e não pela acurácia.
- **Diferença entre treino e produção:** garantir que a transformação dos dados é a
  mesma nos dois lados.
- **Revisão de código gerado por IA:** ter uma lista própria do que conferir (testes
  que testam de verdade, tratamento de erro, dependências inventadas, escopo além do pedido).

## Entregável da fase (equivale ao "Discover")

Serviço de predição de ponta a ponta sobre dados tabulares reais:

1. Três soluções comparadas: regra, modelo de ML e LLM sem treino.
2. Experimentos registrados no MLflow; dados versionados com DVC.
3. API em FastAPI, em Docker, com testes rodando no GitHub Actions.
4. Relatório de drift.
5. Registro de decisão: qual das três soluções vai para produção e por quê, com
   qualidade, custo e latência de cada uma.

## Checklist de saída

- [ ] Sei explicar overfitting, validação cruzada e vazamento de dados com exemplo meu.
- [ ] Implementei backpropagation à mão uma vez.
- [ ] Treinei uma rede em PyTorch e sei ler a curva de perda.
- [ ] Consigo reproduzir qualquer experimento meu a partir do Git.
- [ ] Tenho um modelo servido em contêiner com CI.
- [ ] Sei dizer, para um problema novo, se começo por regra, ML ou LLM.
