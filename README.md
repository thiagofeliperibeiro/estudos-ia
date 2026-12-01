# Plano de estudos: IA para Devs (grade da Pós Tech FIAP), nível sênior

Plano para estudar por conta própria, com vídeos, o que a FIAP ensina na Pós Tech
**"IA para Devs — Engenharia de Software com IA"** (5 fases, 20 disciplinas,
10 meses, 360 horas), puxado para o nível de engenheiro de IA sênior.

Fonte da grade: <https://postech.fiap.com.br/curso/ia-para-devs/>, consultada em 01/12/2026.

## O que vem da FIAP e o que é meu

- **Da FIAP:** nomes das fases, das disciplinas e os tópicos de cada disciplina, como
  aparecem na página pública do curso.
- **Meu:** o roteiro semana a semana, a escolha dos vídeos, a seção "nível sênior" de
  cada fase e os entregáveis. As aulas da FIAP são fechadas para alunos.
- Este plano não dá certificado nem diploma de pós-graduação.

## As fases

| Fase | Arquivo | Semanas | Entregável |
|---|---|---|---|
| 1. Fundamentos de IA, Machine Learning e MLOps | [fase-1-fundamentos-ml-mlops.md](fase-1-fundamentos-ml-mlops.md) | 1 a 8 | Serviço de predição com esteira de MLOps |
| 2. IA Generativa, LLMs e Aplicações | [fase-2-ia-generativa-llms.md](fase-2-ia-generativa-llms.md) | 9 a 16 | Serviço com LLM e memorando de escolha de modelo |
| 3. Prompt Engineering, RAG, Agentes e Workflows | [fase-3-prompt-rag-agentes.md](fase-3-prompt-rag-agentes.md) | 17 a 24 | Agente com RAG, avaliado |
| 4. Integração e Qualidade de Sistemas de IA | [fase-4-integracao-e-qualidade.md](fase-4-integracao-e-qualidade.md) | 25 a 32 | Servidor MCP e suíte de avaliação no CI |
| 5. IA em Produção: LLMOps, Governança e Segurança | [fase-5-ia-em-producao.md](fase-5-ia-em-producao.md) | 33 a 40 | Produto em produção com dossiê técnico |

Na FIAP cada fase dura 2 meses e fecha com um projeto (Tech Challenge). Os
entregáveis acima fazem esse papel.

## Sobre os vídeos

- Cada fase tem uma tabela de vídeos **essenciais** (canais de referência: Andrej
  Karpathy, 3Blue1Brown, StatQuest, Stanford, Anthropic, AI Engineer, Hamel Husain)
  e uma de **complementares** (tutoriais de canais menores, para a ferramenta específica).
- Conferi em 01/12/2026 que cada link abre e que título e canal batem. **Não assisti
  aos vídeos.** Os essenciais são de autores que conheço; os complementares escolhi
  pelo título, então confira se a versão da biblioteca usada no vídeo ainda é a atual.
- Quase todos estão em inglês. O YouTube traduz a legenda para português.
- Para Garak, Presidio e Fairlearn (Fase 5) não achei vídeo bom; ali indico a
  documentação.

## O que muda para nível sênior

A grade da FIAP forma alguém que constrói e opera aplicações com IA. O que separa o
sênior é decidir bem e provar com números. Em todas as fases:

1. **Avaliação antes de funcionalidade.** Nada entra sem um conjunto de casos que
   mostre se melhorou ou piorou. A disciplina de avaliação só aparece na Fase 4 da
   grade; aqui você começa na Fase 2.
2. **Toda decisão vira um registro curto** (ADR): contexto, opções, escolha, custo.
   Regra x ML x LLM, modelo A x B, RAG x fine-tuning, um agente x vários.
3. **Todo entregável tem números:** qualidade, custo por requisição, latência p50 e p95.
4. **Entender por baixo do framework.** Antes de usar LangGraph, escreva o laço do
   agente à mão. Antes de usar um banco vetorial, implemente a busca por similaridade.
5. **Análise de erros toda semana:** abrir 20 a 50 execuções reais e classificar o
   que falhou. É o hábito de maior retorno da área.
6. **Segurança no desenho**, não no fim: o que o modelo lê de fora, o que ele pode
   fazer, e o que acontece se as duas coisas se encontrarem.

## Ritmo

- **40 semanas, 8 por fase, cerca de 9 horas por semana**, que é o ritmo da FIAP
  (360 horas em 10 meses). Divisão sugerida: 3 horas de vídeo, 5 de prática, 1 de escrita.
- Se o seu foco é LLM e agentes, **Computer Vision (Fase 1) e Detecção de Anomalias
  (Fase 5) são periféricas**: o roteiro já dá só uma semana a cada uma.
- Fases 3 e 4 são o centro do trabalho de um engenheiro de IA. Não encurte.

## Projeto fio condutor

A Fase 1 tem um projeto próprio de ML. Da Fase 2 em diante você constrói **um único
produto**, escolhido por você, de preferência um problema real do seu trabalho:
serviço com LLM (Fase 2), RAG e agente (Fase 3), integrações e avaliação (Fase 4),
produção (Fase 5). Guarde tudo numa pasta `projetos/` aqui dentro, com Git.

## Ambiente

- **Python** é a base da grade. Use `uv` e fixe por projeto uma versão do Python que
  as bibliotecas suportem (`uv python install`); PyTorch e afins costumam demorar a
  suportar a versão mais nova.
- **Node.js** também está na lista de tecnologias do curso. Das Fases 3 a 5 quase
  tudo tem SDK em TypeScript (LangGraph, MCP, SDKs dos provedores, Langfuse,
  promptfoo). As Fases 1 e 2 pedem Python.
- **Máquina de 8 GB:** treine redes neurais e faça fine-tuning no Google Colab ou no
  Kaggle, que dão GPU gratuita. vLLM precisa de GPU, então rode lá também. No Ollama
  local, só modelos pequenos e quantizados. Para o resto, use os modelos por API.
- Chaves de API: OpenAI, Anthropic e Google. Confira preços e camadas gratuitas.

## Cursos em vídeo que cobrem várias fases

- [Cursos curtos da DeepLearning.AI](https://www.deeplearning.ai/short-courses/):
  aulas de cerca de 1 hora sobre RAG, LangGraph, CrewAI, MCP, avaliação. Confira
  quais estão gratuitos.
- [LangChain Academy](https://academy.langchain.com/): curso oficial de LangGraph.
- [Practical Deep Learning, da fast.ai](https://course.fast.ai/): deep learning na
  prática, para a Fase 1.
