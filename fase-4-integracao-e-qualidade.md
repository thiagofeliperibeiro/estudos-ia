# Fase 4 — Integração e Qualidade de Sistemas de IA (semanas 25 a 32)

**Objetivo:** ligar o agente ao mundo de forma segura e padronizada (MCP, chamada de
ferramentas, documentos, voz) e montar a avaliação que permite mudar o sistema sem medo.

Avaliação é a habilidade que mais distingue um engenheiro de IA sênior. Você já vem
medindo desde a Fase 2; aqui isso vira método.

## Disciplinas da FIAP e tópicos

1. **MCP: Consumir e Construir Servidores:** arquitetura (hosts, clientes,
   servidores); primitivas (tools, resources e prompts); MCP Inspector; Python SDK e
   FastMCP; OAuth 2.1, testes, depuração e deploy remoto.
2. **Tool Calling e AI Workflows:** chamada de ferramentas na OpenAI, Anthropic e
   Gemini; saídas estruturadas com Pydantic e JSON Schema; workflows com LangGraph e
   n8n; erros, novas tentativas e idempotência; agentes com MCP e observabilidade
   com Langfuse.
3. **IA para Documentos e Multimodal:** OCR e visão; extração de PDFs e planilhas
   com Docling e Pydantic; LLMs de visão; Whisper e agentes de voz em tempo real;
   serviços gerenciados de nuvem.
4. **Avaliação de Sistemas de IA:** conjunto de dados de avaliação; LLM como juiz;
   métricas com Ragas; regressão de qualidade com DeepEval; avaliação humana e feedback.

## Vídeos essenciais

| Vídeo | Canal | Para quê |
|---|---|---|
| [Building Agents with Model Context Protocol (workshop)](https://www.youtube.com/watch?v=kQmXtrmQ5Zg) | AI Engineer (Mahesh Murag, Anthropic) | MCP completo, por quem construiu |
| [Tutorial: Auth for Remote MCP Servers](https://www.youtube.com/watch?v=gl6U8s3zStI) | Alejandro AO | OAuth 2.1 em servidor MCP remoto |
| [AI + your code: Function Calling](https://www.youtube.com/watch?v=NbAGbXr4DME) | Google Cloud Tech | Chamada de funções, conceito e prática |
| [10 min Walkthrough of Langfuse](https://www.youtube.com/watch?v=2E8iTvGo9Hs) | Langfuse | Rastreamento, avaliação e gestão de prompts |
| [Ingesting Unstructured Data with Docling](https://www.youtube.com/watch?v=hw5P6xCoChw) | OpenRAG | Extração de documentos com Docling |
| [LLM Evals: Common Mistakes](https://www.youtube.com/watch?v=GL0XhAj5LPE) | Hamel Husain | Os erros mais comuns ao avaliar |
| [Intro To Error Analysis](https://www.youtube.com/watch?v=qH1dZ8JLLdU) | Hamel Husain | Análise de erros e ferramenta própria de anotação |
| [How to Automate AI Evals (Correctly)](https://www.youtube.com/watch?v=tqUDjc1HzO4) | Hamel Husain | O que dá e o que não dá para automatizar |
| [Evals, error analysis, and better prompts](https://www.youtube.com/watch?v=PgzOBNse2EA) | How I AI | O método inteiro numa conversa |

## Vídeos complementares

| Vídeo | Canal | Para quê |
|---|---|---|
| [FastMCP: Build your First MCP Server](https://www.youtube.com/watch?v=UVf-hLVbdrQ) | MLWorks | Primeiro servidor com FastMCP |
| [Deploy a Remote MCP Server with FastMCP 2.0](https://www.youtube.com/watch?v=MHdZBgO-VBQ) | BlogYourCode | Deploy remoto com Docker |
| [Function calling with Gemini, and how it relates to MCP](https://www.youtube.com/watch?v=ha6binAoiV0) | Dino Chiesa | Chamada de funções x MCP |
| [Docling Tutorial: PDF to Markdown, JSON & Structured Data](https://www.youtube.com/watch?v=jLbdi5PexEM) | Vivek Pol | Docling passo a passo |
| [Building your first Voice AI Agent with Pipecat](https://www.youtube.com/watch?v=Uxz3Uo9py_4) | Speechmatics | Agente de voz em tempo real |
| [Debugging AI Products: From Data Leakage to Evals](https://www.youtube.com/watch?v=_f-KEp2p7uY) | Product Talk (Hamel Husain) | Mais sobre depuração e avaliação |
| [Curso de MCP da Hugging Face](https://huggingface.co/learn/mcp-course) | Hugging Face | Curso em texto, com exercícios |

## Roteiro semana a semana

| Semana | Foco | Prática |
|---|---|---|
| 25 | MCP: arquitetura e consumo | Ligar seu agente a 2 servidores MCP prontos; inspecionar com o MCP Inspector |
| 26 | MCP: construir | Servidor seu com tools, resources e prompts; testes; OAuth 2.1; deploy remoto |
| 27 | Chamada de ferramentas nos 3 provedores | A mesma ferramenta na OpenAI, Anthropic e Gemini; esquema rígido; erro que o modelo consegue entender |
| 28 | Workflows, erros, idempotência, observabilidade | Novas tentativas sem efeito duplicado; um fluxo em n8n chamando seu agente; tudo rastreado no Langfuse |
| 29 | Documentos | Extração de PDFs e planilhas reais com Docling para objetos Pydantic; comparar com LLM de visão direto |
| 30 | Voz | Transcrição com Whisper; um agente de voz simples; medir latência de ponta a ponta |
| 31 | Avaliação: dados, análise de erros, juiz | Rotular 100 execuções à mão; classificar as falhas; LLM como juiz calibrado contra seus rótulos |
| 32 | Regressão no CI; entregável | Avaliação como portão no CI; fechar a suíte |

## Nível sênior

- **Análise de erros vem antes de métrica.** Ler execuções reais, anotar o que
  falhou em texto livre, agrupar, contar. As métricas saem das categorias que
  aparecerem, e não de uma lista pronta.
- **Juiz automático precisa de prova.** Antes de confiar num LLM como juiz, medir a
  concordância dele com rótulos humanos, separando acerto em casos bons e em casos ruins.
- **Critério binário** (passa ou não passa) é melhor que nota de 1 a 5.
- **Avaliação como portão:** mudança de prompt, de modelo ou de ferramenta só entra
  se a suíte não regredir.
- **Desenho de ferramenta é desenho de interface:** nome, descrição e parâmetros
  pensados para o modelo; poucas ferramentas bem definidas vencem muitas parecidas.
- **Idempotência:** toda ferramenta que escreve precisa suportar ser chamada duas vezes.
- **MCP e segurança:** servidor remoto com autenticação, escopo mínimo e nenhuma
  confiança em descrição de ferramenta de terceiros.

## Entregável da fase (equivale ao "Scale")

1. Um servidor MCP seu, com autenticação, testes e deploy remoto, usado pelo seu agente.
2. Extração de documentos reais para dados estruturados, com taxa de acerto medida.
3. Conjunto de avaliação com pelo menos 100 casos rotulados por você.
4. Um juiz automático com a concordância contra seus rótulos documentada.
5. A suíte rodando no CI e barrando regressão.
6. Relatório de análise de erros: as 5 principais categorias de falha e o que você
   fez com cada uma.

## Checklist de saída

- [ ] Construí e publiquei um servidor MCP com autenticação.
- [ ] Sei as diferenças de chamada de ferramentas entre os três provedores.
- [ ] Minhas ferramentas que escrevem são idempotentes.
- [ ] Rotulei pelo menos 100 execuções à mão.
- [ ] Sei o quanto meu juiz automático concorda comigo.
- [ ] Uma mudança que piora a qualidade não passa no meu CI.
