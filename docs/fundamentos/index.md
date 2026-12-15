# Fundamentos de LLM

Esta seção descreve uma chamada de modelo como um componente de sistema. Sem isso, RAG vira "colar documento no prompt", agente vira loop solto, e produção vira conta surpresa.

Três capítulos:

| Capítulo | Estado |
| --- | --- |
| [Tokens, janela de contexto e statelessness](tokens-janela-contexto.md) | Publicado. É o mecanismo por trás da [arquitetura de referência](../arquitetura/referencia.md). |
| [Embeddings](embeddings.md) | Em breve. |
| [Parâmetros de geração](parametros-geracao.md) | Em breve. |

O capítulo publicado responde três perguntas que o resto da trilha reutiliza:

- A unidade de leitura, de geração, de custo e de limite é o token.
- A janela de contexto é o orçamento de uma chamada, somando instrução, histórico, documentos e resposta.
- O modelo é stateless. O chat é a sua aplicação reenviando o histórico, como um serviço REST sem sessão.

Embeddings entram em seguida porque a busca do RAG compara vetores, não o texto cru. Os parâmetros de geração entram porque `max_tokens`, temperatura e critérios de parada são controles de latência, custo e variância da mesma chamada.
