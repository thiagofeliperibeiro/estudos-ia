# Fase 2 — IA Generativa, LLMs e Aplicações (semanas 9 a 16)

**Objetivo:** entender o transformer por dentro, escolher modelo com base em medição
própria, e transformar uma chamada de LLM num serviço confiável. Aqui começa o
**produto fio condutor**.

## Disciplinas da FIAP e tópicos

1. **Processamento de Linguagem Natural:** tokenização, reconhecimento de entidades
   (NER), embeddings, arquitetura Transformer e atenção, classificação de texto e de
   sentimento com Hugging Face.
2. **Fundamentos de LLMs Modernos e IA Generativa Multimodal:** como LLMs funcionam;
   modelos proprietários x abertos; janela de contexto, tokens, custo e latência;
   multimodal (texto, imagem, áudio, vídeo); medição de alucinações com benchmark próprio.
3. **AI Engineering — Construindo Aplicações com IA:** do script ao serviço; saídas
   estruturadas com Pydantic; integração com sistemas e APIs; guardrails, tratamento
   de erros e testes com DeepEval; streaming, cache, custo e experiência do usuário
   diante da incerteza.
4. **Infraestrutura para IA, GPUs e Model Serving:** Ollama; vLLM; GPUs e
   dimensionamento; endpoints gerenciados em SageMaker, Vertex AI e Azure AI Foundry;
   quantização, modelos pequenos, autoscaling, latência e custo por requisição.

## Vídeos essenciais

| Vídeo | Canal | Para quê |
|---|---|---|
| [Stanford CS224N, 2024 (playlist)](https://www.youtube.com/playlist?list=PLoROMvodv4rOaMFbaqxPDoLWjDaRAdP9D) | Stanford Online | NLP: aulas de vetores de palavras, atenção e transformers |
| [Transformers, the tech behind LLMs](https://www.youtube.com/watch?v=wjZofJX0v4M) | 3Blue1Brown | Intuição visual do transformer |
| [Attention in transformers, step-by-step](https://www.youtube.com/watch?v=eMlx5fFNoYc) | 3Blue1Brown | O mecanismo de atenção |
| [Let's build the GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE) | Andrej Karpathy | Tokenização implementada do zero |
| [Let's build GPT: from scratch, in code](https://www.youtube.com/watch?v=kCc8FmEb1nY) | Andrej Karpathy | Um GPT pequeno implementado do zero |
| [Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g) | Andrej Karpathy | Visão geral em 1 hora |
| [Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI) | Andrej Karpathy | Treino, ajuste e comportamento dos LLMs, 3h30 |
| [Pydantic is all you need](https://www.youtube.com/watch?v=yj-wSRJwrrc) | AI Engineer (Jason Liu) | Saída estruturada como contrato |
| [Lessons From A Year Building With LLMs](https://www.youtube.com/watch?v=qBHfQT3YtyY) | AI Engineer | O que dá certo e errado em aplicações reais |
| [Fast LLM Serving with vLLM and PagedAttention](https://www.youtube.com/watch?v=5ZlavKF_98U) | Anyscale | Como o vLLM serve muitos pedidos numa GPU |
| [Quantization explained with PyTorch](https://www.youtube.com/watch?v=0VdNflU08yA) | Umar Jamil | Quantização por dentro |

## Vídeos complementares

| Vídeo | Canal | Para quê |
|---|---|---|
| [State of GPT](https://www.youtube.com/watch?v=bZQun8Y4L2A) | Microsoft Developer (Andrej Karpathy) | Palestra de 2023, ainda boa para a base |
| [Let's reproduce GPT-2 (124M)](https://www.youtube.com/watch?v=l8pRSuU81PU) | Andrej Karpathy | Aprofundamento: treino de verdade |
| [From Prompt to Schema Engineering with Pydantic](https://www.youtube.com/watch?v=TdVbH7uJR_Y) | LlamaIndex (Jason Liu) | Mais sobre desenho de esquemas |
| [Testing AI Agents with DeepEval](https://www.youtube.com/watch?v=UATvkbd9q4k) | Nikhil Tech | Primeiros testes com DeepEval |
| [vLLM Serving Tutorial](https://www.youtube.com/watch?v=WBqjB4UMXXE) | Ready Tensor | vLLM na prática |
| [Quantize any LLM with GGUF and Llama.cpp](https://www.youtube.com/watch?v=wxQgGK5K0rE) | AI Anytime | Quantizar um modelo você mesmo |

## Roteiro semana a semana

| Semana | Foco | Prática |
|---|---|---|
| 9 | Tokenização, embeddings, classificação de texto | Classificador de texto e NER com Hugging Face; comparar com LLM sem treino |
| 10 | Transformer por dentro | Seguir "Let's build GPT" digitando o código; treinar o modelo pequeno no Colab |
| 11 | LLMs: proprietário x aberto, contexto, custo, latência; multimodal | Planilha de custo por requisição para 3 modelos; um caso com imagem |
| 12 | Benchmark próprio de alucinação | 50 perguntas do seu domínio com gabarito; medir 3 modelos |
| 13 | Do script ao serviço; saída estruturada | Endpoint que devolve um objeto Pydantic validado, com nova tentativa quando a validação falha |
| 14 | Erros, guardrails, testes, streaming, cache | Testes automáticos com DeepEval; streaming; cache de prompt; modelo reserva quando o principal cai |
| 15 | Servir modelos: Ollama, vLLM, quantização | Mesmo modelo aberto no Ollama (local, pequeno) e no vLLM (Colab); medir tokens por segundo |
| 16 | Dimensionamento e custo; entregável | Memorando de escolha de modelo; fechar o serviço |

## Nível sênior

- **Escolha de modelo é uma medição**, não uma opinião: benchmark próprio com casos
  do seu domínio, e a decisão escrita com qualidade, custo e latência lado a lado.
- **Orçamento de latência:** saber o tempo até o primeiro token e o tempo total, e o
  que cada um significa para quem usa.
- **Modelo de custo:** custo por requisição = tokens de entrada, de saída e de cache;
  saber quanto o cache de prompt economiza no seu caso.
- **Falha é o caso normal:** limite de tempo, nova tentativa com espera crescente,
  modelo reserva, resposta degradada. Testar cada caminho.
- **Próprio x API:** saber calcular a partir de que volume servir um modelo aberto
  sai mais barato que a API, contando a GPU ociosa.
- **Saída estruturada:** conhecer os modos de falha (campo inventado, enumeração
  fora da lista, JSON cortado pelo limite de tokens) e ter teste para cada um.

## Entregável da fase (equivale ao "Build")

Primeira versão do seu produto: um serviço com LLM.

1. Endpoint com saída estruturada validada, streaming, cache e modelo reserva.
2. Suíte de testes automáticos rodando no CI.
3. Benchmark próprio com pelo menos 50 casos.
4. Memorando de escolha de modelo: 2 modelos por API e 1 modelo aberto servido por
   você, com qualidade, custo por requisição e latência p50 e p95.

## Checklist de saída

- [ ] Sei explicar atenção e desenhar um bloco de transformer de memória.
- [ ] Implementei um GPT pequeno acompanhando o código.
- [ ] Tenho um benchmark meu, que roda com um comando.
- [ ] Sei o custo por requisição do meu serviço e de onde ele vem.
- [ ] Meu serviço continua respondendo quando o provedor principal falha.
- [ ] Servi um modelo aberto e medi a vazão.
