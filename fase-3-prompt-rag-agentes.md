# Fase 3 — Prompt Engineering, RAG, Agentes e Workflows (semanas 17 a 24)

**Objetivo:** tratar prompt e contexto como código versionado e testado, construir
RAG que se sustenta com dados reais, e construir agentes entendendo o laço por baixo
do framework.

Esta fase e a próxima são o centro do trabalho de um engenheiro de IA.

## Disciplinas da FIAP e tópicos

1. **Prompt e Context Engineering como Artefato de Software:** padrões de prompt;
   montagem da janela de contexto; templates e versionamento com Git e Langfuse;
   contratos com esquemas Pydantic; avaliação automatizada; defesa contra injeção de
   prompt e jailbreak.
2. **RAG Avançado e Fine-tuning:** RAG completo (ingestão, indexação, resposta);
   divisão em trechos, embeddings, pgvector e Qdrant; busca híbrida, reordenação e
   reescrita de consulta; permissões e multi-tenancy; avaliação da recuperação com
   Ragas; fine-tuning com LoRA.
3. **AI Agents e Sistemas Autônomos:** primeiro agente (ciclo de raciocínio e ação);
   ferramentas e function calling; memória de curto e longo prazo; planejamento e
   decomposição de tarefas; comparação de LangGraph, CrewAI e Agents SDK.
4. **LangGraph, Workflows e Sistemas Multiagentes:** grafos de estado; roteamento
   condicional e ciclos; persistência de estado e memória; humano no circuito;
   padrões supervisor, hierárquico e de colaboração.

## Vídeos essenciais

| Vídeo | Canal | Para quê |
|---|---|---|
| [Prompting 101](https://www.youtube.com/watch?v=ysPbXH0LpIE) | Anthropic | Montar um bom prompt do zero |
| [Prompting for Agents](https://www.youtube.com/watch?v=XSZP9GhhuAc) | Anthropic | Prompt para agentes, que é diferente de prompt para chat |
| [Context Engineering for Agents](https://www.youtube.com/watch?v=4GiqzUHD5AA) | LangChain | Escrever, selecionar, comprimir e isolar contexto |
| [Context Engineering for Agents (entrevista)](https://www.youtube.com/watch?v=_IlTcWciEC4) | Latent Space (Lance Martin) | Aprofundamento do tema |
| [Prompt Injection, explained](https://www.youtube.com/watch?v=FgxwCaL6UTA) | Simon Willison | O ataque e por que é difícil de resolver |
| [Learn RAG From Scratch](https://www.youtube.com/watch?v=sVcwVQRHIc8) | freeCodeCamp.org (LangChain) | RAG, da base à reescrita de consulta e roteamento |
| [Why Your RAG System Is Broken, and How to Fix It](https://www.youtube.com/watch?v=wexpoR1R03A) | TWIML (Jason Liu) | Como melhorar RAG com método |
| [LoRA explained visually + PyTorch code from scratch](https://www.youtube.com/watch?v=PXWYUTMt-AU) | Umar Jamil | LoRA por dentro |
| [How We Build Effective Agents](https://www.youtube.com/watch?v=D7_ipDqhtwk) | AI Engineer (Barry Zhang, Anthropic) | Quando usar agente e como mantê-lo simples |
| [LangChain Academy](https://academy.langchain.com/) | LangChain | Curso oficial de LangGraph, em vídeo |

## Vídeos complementares

| Vídeo | Canal | Para quê |
|---|---|---|
| [Context Engineering for AI Agents with LangChain and Manus](https://www.youtube.com/watch?v=6_BcCthVvb8) | LangChain | Contexto em agentes de execução longa |
| [OpenAI Agents SDK Tutorial (Full Series)](https://www.youtube.com/watch?v=gFcAfU3V1Zo) | Kody Simpson | Agents SDK, para a comparação de frameworks |
| [Complete LangGraph Course for Beginners](https://www.youtube.com/watch?v=pdeJgUolRk0) | Yash Jain | LangGraph num vídeo só |
| [Cursos curtos da DeepLearning.AI](https://www.deeplearning.ai/short-courses/) | DeepLearning.AI | "AI Agents in LangGraph" e "Multi AI Agent Systems with crewAI" |

Não achei vídeo oficial sobre sistemas multiagentes da Anthropic. A leitura de
referência é o artigo
[How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system).

## Roteiro semana a semana

| Semana | Foco | Prática |
|---|---|---|
| 17 | Padrões de prompt e montagem do contexto | Reescrever os prompts do seu produto; medir cada versão no benchmark da Fase 2 |
| 18 | Prompt como código; injeção | Prompts versionados no Git e no Langfuse; avaliação rodando a cada mudança; atacar o próprio serviço com injeção |
| 19 | RAG completo | Ingestão de documentos reais; divisão em trechos; pgvector ou Qdrant; antes, implementar a busca por similaridade à mão com NumPy |
| 20 | Busca híbrida, reordenação, reescrita, permissões | Medir recuperação antes e depois de cada técnica; filtrar por permissão do usuário na busca |
| 21 | Avaliação com Ragas; fine-tuning com LoRA | Ragas no seu RAG; um ajuste com LoRA no Colab; decidir entre prompt, RAG e fine-tuning |
| 22 | Agente do zero | Laço do agente escrito à mão, sem framework: ferramentas, memória, limite de passos |
| 23 | LangGraph | O mesmo agente como grafo: estado, ciclos, persistência, pausa para aprovação humana; refazer um trecho no CrewAI ou no Agents SDK para comparar |
| 24 | Multiagente; entregável | Versão com supervisor; comparar com o agente único |

## Nível sênior

- **Recuperação se avalia separada da geração.** Medir se o trecho certo veio
  (recall em k, posição do primeiro acerto) antes de olhar a resposta final.
- **Permissão se aplica na busca**, não no prompt: o trecho que o usuário não pode
  ver nunca chega ao modelo.
- **Prompt x RAG x fine-tuning:** saber defender a escolha. Fine-tuning quase nunca
  é o primeiro passo.
- **Orçamento de contexto:** saber quantos tokens cada parte ocupa (instruções,
  ferramentas, histórico, documentos) e o que sai primeiro quando aperta.
- **Agente único até prova em contrário.** Multiagente custa mais e erra de formas
  novas; só entra se a medição mostrar ganho.
- **Limites de autonomia:** teto de passos, de custo e de tempo; aprovação humana
  para ação que não se desfaz; estado persistido para retomar depois de falha.
- **Injeção de prompt não tem correção completa:** o desenho precisa supor que
  conteúdo externo pode conter instrução maliciosa.

## Entregável da fase (equivale ao "Deploy")

Seu produto ganha conhecimento e ação:

1. Prompts versionados, com avaliação automática a cada mudança.
2. RAG sobre documentos reais, com busca híbrida e reordenação, respeitando permissão.
3. Um agente com pelo menos 3 ferramentas, estado persistido e aprovação humana.
4. Relatório com: métricas de recuperação por técnica; agente único x multiagente em
   qualidade, custo e latência; decisão sobre fine-tuning.

## Checklist de saída

- [ ] Nenhum prompt meu muda sem rodar a avaliação.
- [ ] Sei dizer quanto cada técnica de RAG melhorou a recuperação no meu caso.
- [ ] Escrevi um laço de agente sem framework.
- [ ] Sei quando LangGraph ajuda e quando atrapalha.
- [ ] Tenho números de agente único x multiagente.
- [ ] Ataquei meu sistema com injeção de prompt e sei o que ele expõe.
