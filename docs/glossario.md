# Glossário

Termos do ebook organizados na ordem em que fazem sentido para o estudo, na mesma trilha dos capítulos: **fundamentos**, **RAG**, **agentes**, **produção** e **segurança**. Cada verbete tem uma definição curta e aponta para o capítulo onde o assunto é desenvolvido.

!!! tip "Como usar"
    Para consultar um termo específico, use a busca do site (tecla `/`). Para estudar, leia uma seção inteira: os verbetes de cada bloco se apoiam uns nos outros. Os termos em inglês aparecem entre parênteses para facilitar a leitura de documentação e artigos.

**Seções:** [Fundamentos](#secao-fundamentos) · [Recuperação e RAG](#secao-rag) · [Agentes](#secao-agentes) · [Produção](#secao-producao) · [Segurança](#secao-seguranca) · [Siglas](#siglas)

---

## Fundamentos de LLM { #secao-fundamentos }

**Termos:** [LLM](#llm) · [Token](#token) · [Janela de contexto](#janela-de-contexto) · [Statelessness](#statelessness) · [Prompt de sistema](#prompt-de-sistema) · [Embedding](#embedding) · [Inferência](#inferencia) · [Pré-treino](#pre-treino) · [Fine-tuning](#fine-tuning) · [Temperatura](#temperatura) · [Top-p](#top-p) · [Máximo de tokens](#max-tokens) · [Alucinação](#alucinacao) · [Saída estruturada](#saida-estruturada) · [Prompt caching](#prompt-caching)

### LLM { #llm }
Modelo de linguagem de grande porte (*large language model*): rede neural treinada em grandes volumes de texto que gera texto token a token. É o componente central dos sistemas deste ebook.

### Token { #token }
Unidade de texto que o modelo processa. Pode ser uma palavra, um pedaço de palavra ou um sinal de pontuação. Custos, limites de contexto e de saída são medidos em tokens, não em caracteres ou palavras.
→ [Tokens, janela de contexto e statelessness](fundamentos/tokens-janela-contexto.md)

### Janela de contexto { #janela-de-contexto }
Quantidade máxima de tokens que o modelo consegue considerar em uma chamada (*context window*). Em geral, o que você envia e o que o modelo gera disputam esse mesmo espaço.
→ [Tokens, janela de contexto e statelessness](fundamentos/tokens-janela-contexto.md)

### Statelessness { #statelessness }
Característica das APIs de modelo: cada chamada é independente e o modelo não lembra das anteriores. Para manter uma conversa, a aplicação reenvia o histórico necessário a cada chamada.
→ [Tokens, janela de contexto e statelessness](fundamentos/tokens-janela-contexto.md)

### Prompt de sistema { #prompt-de-sistema }
Instruções de alto nível definidas pelo desenvolvedor (papel, tom, regras, formato) que acompanham a conversa (*system prompt*). Orientam o modelo, mas **não são um controle de segurança**: o que precisa ser garantido deve ser garantido no código.
→ [Segurança em sistemas com LLM](producao/seguranca.md)

### Embedding { #embedding }
Representação numérica de um texto, em forma de vetor, em que textos de significado parecido ficam próximos entre si. É a base da busca semântica e do RAG.
→ [Embeddings](fundamentos/embeddings.md)

### Inferência { #inferencia }
Uso de um modelo já treinado para produzir uma saída a partir de uma entrada (*inference*). É o que acontece a cada chamada de API, e onde se concentram custo e latência em produção.

### Pré-treino { #pre-treino }
Fase em que o modelo aprende padrões de linguagem a partir de grandes volumes de texto, antes de qualquer especialização (*pretraining*). Define boa parte do conhecimento e das limitações do modelo.

### Fine-tuning { #fine-tuning }
Ajuste adicional de um modelo com dados específicos para uma tarefa, estilo ou domínio. Altera os pesos do modelo. É diferente do RAG, que não altera o modelo e apenas inclui informação no prompt.

### Temperatura { #temperatura }
Parâmetro que controla o grau de aleatoriedade na escolha do próximo token (*temperature*). Valores baixos tornam a saída mais previsível, valores altos a tornam mais variada. Alguns modelos restringem esse ajuste.
→ [Parâmetros de geração](fundamentos/parametros-geracao.md)

### Top-p { #top-p }
Amostragem por núcleo (*nucleus sampling*): em cada passo, o modelo considera apenas o menor conjunto de tokens cuja probabilidade acumulada alcança *p*. Complementa a temperatura no controle da variação.
→ [Parâmetros de geração](fundamentos/parametros-geracao.md)

### Máximo de tokens { #max-tokens }
Limite de tokens que o modelo pode gerar na resposta (*max tokens*). Protege contra respostas excessivamente longas e ajuda a controlar custo.
→ [Parâmetros de geração](fundamentos/parametros-geracao.md)

### Alucinação { #alucinacao }
Saída que soa plausível, mas é factualmente errada ou não tem apoio nas fontes fornecidas (*hallucination*). Mitigada com fundamentação em fontes, verificação e avaliação.

### Saída estruturada { #saida-estruturada }
Restrição da resposta a um formato definido, geralmente JSON com um esquema (*structured output*), para que código consuma o resultado. Mesmo assim, valide sempre antes de usar.

### Prompt caching { #prompt-caching }
Reaproveitamento do processamento de um trecho repetido do início do prompt entre chamadas, oferecido por vários provedores. Reduz custo e latência quando há um prefixo grande e estável.
→ [Custo e latência](producao/custo-e-latencia.md)

---

## Recuperação e RAG { #secao-rag }

**Termos:** [RAG](#rag) · [Chunking](#chunking) · [Sobreposição](#sobreposicao) · [Indexação](#indexacao) · [Banco vetorial](#banco-vetorial) · [Similaridade de cosseno](#similaridade-de-cosseno) · [Busca semântica](#busca-semantica) · [Busca lexical](#busca-lexical) · [Busca híbrida](#busca-hibrida) · [Top-k](#top-k) · [Reranking](#reranking) · [Grounding](#grounding)

### RAG { #rag }
*Retrieval-Augmented Generation*, geração aumentada por recuperação. A aplicação busca trechos relevantes em uma base externa e os inclui no prompt para que o modelo responda com base neles.
→ [O que é RAG](rag/o-que-e-rag.md)

### Chunking { #chunking }
Divisão de documentos em trechos (*chunks*) que serão indexados e recuperados. O tamanho e o critério de corte afetam diretamente a qualidade da busca.
→ [Chunking e indexação](rag/chunking-e-indexacao.md)

### Sobreposição { #sobreposicao }
Repetição de parte do final de um chunk no início do seguinte (*overlap*), para que uma ideia cortada na fronteira não se perca.
→ [Chunking e indexação](rag/chunking-e-indexacao.md)

### Indexação { #indexacao }
Processo de transformar os chunks em embeddings e armazená-los, com metadados, em uma estrutura de busca (*indexing*).
→ [Chunking e indexação](rag/chunking-e-indexacao.md)

### Banco vetorial { #banco-vetorial }
Armazenamento otimizado para buscar os vetores mais próximos de um vetor de consulta (*vector database*). Exemplos: extensão pgvector do PostgreSQL e o Qdrant.
→ [Chunking e indexação](rag/chunking-e-indexacao.md)

### Similaridade de cosseno { #similaridade-de-cosseno }
Medida do quanto dois vetores apontam na mesma direção (*cosine similarity*). Valores próximos de 1 indicam textos semanticamente parecidos. É uma das métricas mais usadas em busca vetorial.

### Busca semântica { #busca-semantica }
Busca por **significado**, comparando embeddings da consulta e dos trechos (*semantic search*). Encontra resultados mesmo sem palavras em comum.
→ [Busca e o que volta ao prompt](rag/busca-e-prompt.md)

### Busca lexical { #busca-lexical }
Busca por **correspondência de palavras**, como o algoritmo BM25 (*lexical search*). É forte para códigos, nomes próprios e termos exatos.
→ [Busca e o que volta ao prompt](rag/busca-e-prompt.md)

### Busca híbrida { #busca-hibrida }
Combinação de busca lexical e semântica (*hybrid search*), unindo a precisão dos termos exatos à flexibilidade do significado.
→ [Busca e o que volta ao prompt](rag/busca-e-prompt.md)

### Top-k { #top-k }
Número de trechos que a busca devolve (*top-k*). Em RAG, define quanto contexto entra no prompt. Não confundir com *top-k sampling*, que é uma técnica de geração.
→ [Busca e o que volta ao prompt](rag/busca-e-prompt.md)

### Reranking { #reranking }
Reordenação dos candidatos da busca por um modelo mais preciso (*reranker*) antes de montar o prompt. Melhora a relevância ao custo de uma etapa extra.
→ [Busca e o que volta ao prompt](rag/busca-e-prompt.md)

### Grounding { #grounding }
Fundamentação da resposta nas fontes fornecidas, idealmente com citações (*grounding*). Reduz alucinações e permite verificar a resposta.

---

## Agentes e tool calling { #secao-agentes }

**Termos:** [Agente](#agente) · [Tool calling](#tool-calling) · [Loop do agente](#loop-do-agente) · [Workflow](#workflow) · [Human-in-the-loop](#human-in-the-loop) · [Memória do agente](#memoria-do-agente) · [MCP](#mcp) · [Sistema multiagente](#multiagente)

### Agente { #agente }
Sistema em que um LLM decide, em um laço, quais ações executar para cumprir um objetivo, usando ferramentas e observando os resultados.
→ [O loop do agente](agentes/loop-do-agente.md)

### Tool calling { #tool-calling }
Mecanismo em que o modelo emite uma **chamada estruturada** (nome da ferramenta e argumentos) e a sua aplicação executa de fato e devolve o resultado (*function calling*, *tool use*). O modelo não executa nada por conta própria.
→ [Tool calling](agentes/tool-calling.md)

### Loop do agente { #loop-do-agente }
Ciclo repetido do agente (*agent loop*): o modelo decide, a aplicação executa a ferramenta, o resultado volta ao contexto e o modelo decide de novo, até concluir ou atingir um limite.
→ [O loop do agente](agentes/loop-do-agente.md)

### Workflow { #workflow }
Fluxo em que o **caminho é definido em código** e o LLM é chamado em etapas específicas. Em contraste, no agente é o modelo que decide o caminho. Quando o problema permite, workflows são mais previsíveis e baratos.

### Human-in-the-loop { #human-in-the-loop }
Ponto do fluxo em que uma pessoa revisa ou aprova uma ação antes de ela acontecer. Essencial para ações irreversíveis ou de alto impacto.
→ [Segurança em sistemas com LLM](producao/seguranca.md)

### Memória do agente { #memoria-do-agente }
Informação mantida entre passos ou sessões. A de curto prazo vive no contexto da conversa. A de longo prazo é gravada fora do modelo e recuperada quando necessário.

### MCP { #mcp }
*Model Context Protocol*: padrão aberto para conectar aplicações com LLM a ferramentas e fontes de dados por meio de servidores. Facilita a integração e exige atenção às permissões de cada servidor.

### Sistema multiagente { #multiagente }
Arquitetura com vários agentes especializados coordenados entre si (*multi-agent system*). Pode ajudar em tarefas amplas, mas aumenta custo, complexidade e superfície de ataque.

---

## IA em produção { #secao-producao }

**Termos:** [Avaliação](#avaliacao) · [Conjunto de avaliação](#conjunto-de-avaliacao) · [LLM como juiz](#llm-como-juiz) · [Regressão](#regressao) · [Observabilidade](#observabilidade) · [Trace](#trace) · [TTFT](#ttft) · [Latência p95](#latencia-p95) · [Rate limit](#rate-limit) · [Fallback](#fallback)

### Avaliação { #avaliacao }
Medição sistemática da qualidade das saídas contra critérios e exemplos (*evals*). Substitui a impressão de "parece bom" por evidência repetível.
→ [Avaliação](producao/avaliacao.md)

### Conjunto de avaliação { #conjunto-de-avaliacao }
Coleção versionada de casos, cada um com entrada e resposta ou critério esperado (*golden set*). É o que permite comparar versões de prompt, modelo e arquitetura.
→ [Avaliação](producao/avaliacao.md)

### LLM como juiz { #llm-como-juiz }
Uso de um LLM para avaliar saídas segundo critérios definidos (*LLM-as-a-judge*). Escala bem, mas precisa ser calibrado contra avaliação humana.
→ [Avaliação](producao/avaliacao.md)

### Regressão { #regressao }
Piora de comportamento depois de uma mudança, como troca de modelo, de prompt ou de ferramenta. Detectada rodando o conjunto de avaliação a cada alteração.
→ [Avaliação](producao/avaliacao.md)

### Observabilidade { #observabilidade }
Capacidade de entender o que o sistema fez a partir de logs, métricas e traces (*observability*). Em sistemas com LLM inclui prompts, respostas, chamadas de ferramenta, custos e tempos.
→ [Observabilidade](producao/observabilidade.md)

### Trace { #trace }
Registro encadeado de todas as etapas de uma requisição: busca, chamadas ao modelo, ferramentas, com tempos e custos de cada uma.
→ [Observabilidade](producao/observabilidade.md)

### TTFT { #ttft }
*Time to first token*, tempo até o primeiro token da resposta. Mede a sensação de rapidez em interfaces com *streaming*.
→ [Custo e latência](producao/custo-e-latencia.md)

### Latência p95 { #latencia-p95 }
Valor de tempo abaixo do qual ficam 95% das requisições. Mostra a experiência dos casos lentos, que a média esconde.
→ [Custo e latência](producao/custo-e-latencia.md)

### Rate limit { #rate-limit }
Limite de requisições ou de tokens por intervalo de tempo, imposto pelo provedor ou aplicado por você para proteger o sistema e o orçamento.
→ [Custo e latência](producao/custo-e-latencia.md)

### Fallback { #fallback }
Caminho alternativo quando a chamada principal falha ou demora demais, como outro modelo, uma resposta padrão ou o encaminhamento a uma pessoa.

---

## Segurança { #secao-seguranca }

**Termos:** [Prompt injection](#prompt-injection) · [Injeção indireta](#injecao-indireta) · [Jailbreak](#jailbreak) · [Trifeta letal](#trifeta-letal) · [Exfiltração](#exfiltracao) · [Agência excessiva](#agencia-excessiva) · [Privilégio mínimo](#privilegio-minimo) · [Raio de explosão](#raio-de-explosao) · [Guardrail](#guardrail) · [Sandbox](#sandbox) · [Red teaming](#red-teaming) · [Exposição de contexto oculto](#exposicao-de-contexto-oculto) · [Envenenamento de dados](#envenenamento-de-dados) · [Cadeia de suprimentos](#cadeia-de-suprimentos) · [Consumo ilimitado](#consumo-ilimitado) · [PII](#pii) · [LGPD](#lgpd) · [ANPD](#anpd) · [RIPD](#ripd) · [OWASP Top 10 para LLMs](#owasp-llm) · [MITRE ATLAS](#mitre-atlas)

### Prompt injection { #prompt-injection }
Ataque em que texto controlado por um invasor altera o comportamento da aplicação porque o modelo o trata como instrução. A causa é a mistura de instruções confiáveis e dados não confiáveis no mesmo prompt.
→ [Segurança em sistemas com LLM](producao/seguranca.md)

### Injeção indireta { #injecao-indireta }
Prompt injection em que o texto malicioso não vem do usuário, mas de conteúdo que o sistema lê: documento indexado, e-mail, página web, resposta de uma API (*indirect prompt injection*). É a forma mais perigosa em RAG e agentes.
→ [Segurança em sistemas com LLM](producao/seguranca.md)

### Jailbreak { #jailbreak }
Tentativa de fazer o modelo violar as regras de segurança do próprio modelo. Diferente de prompt injection, que explora a aplicação construída em volta dele.

### Trifeta letal { #trifeta-letal }
Combinação de três capacidades em um mesmo agente (*lethal trifecta*): acesso a dados privados, exposição a conteúdo não confiável e capacidade de comunicação externa. Juntas, permitem o vazamento de dados por uma instrução plantada. A defesa mais confiável é cortar uma delas.
→ [Segurança em sistemas com LLM](producao/seguranca.md)

### Exfiltração { #exfiltracao }
Saída não autorizada de dados do sistema (*data exfiltration*). Em LLMs pode ocorrer por e-mail, por URLs com parâmetros, por imagens em Markdown ou por qualquer ferramenta que se comunique com o exterior.

### Agência excessiva { #agencia-excessiva }
Risco de dar ao sistema ferramentas, permissões ou autonomia além do necessário (*excessive agency*). Na edição 2026 do OWASP Top 10 para LLMs ocupa o 3º lugar.
→ [Segurança em sistemas com LLM](producao/seguranca.md)

### Privilégio mínimo { #privilegio-minimo }
Princípio de conceder a cada componente apenas as permissões estritamente necessárias (*least privilege*). Para agentes: escopo restrito, somente leitura por padrão e credenciais do usuário da sessão.

### Raio de explosão { #raio-de-explosao }
Extensão do dano possível se um componente for comprometido (*blast radius*). Em sistemas com LLM, projeta-se supondo que o modelo será enganado e limita-se o que ele consegue fazer.

### Guardrail { #guardrail }
Verificação aplicada à entrada ou à saída (regra, classificador ou outro modelo) para bloquear ou sinalizar conteúdo. Reduz risco, mas é probabilístico: não substitui controles determinísticos no código.

### Sandbox { #sandbox }
Ambiente isolado, sem acesso a rede, credenciais ou arquivos sensíveis, usado para executar código gerado pelo modelo ou ferramentas de risco.

### Red teaming { #red-teaming }
Teste adversarial deliberado, em que alguém tenta quebrar o sistema como um atacante faria. Os casos que funcionam viram testes automatizados no conjunto de avaliação.
→ [Avaliação](producao/avaliacao.md)

### Exposição de contexto oculto { #exposicao-de-contexto-oculto }
Vazamento de instruções internas, segredos ou contexto que o usuário não deveria ver (*hidden context exposure*). Na OWASP 2026 ampliou o antigo vazamento do prompt de sistema. Regra: nunca coloque segredos no prompt.

### Envenenamento de dados { #envenenamento-de-dados }
Manipulação dos dados de treino, de fine-tuning ou da base do RAG para induzir comportamento indesejado (*data poisoning*). Controlar quem escreve na base é a defesa principal.

### Cadeia de suprimentos { #cadeia-de-suprimentos }
Risco vindo de componentes de terceiros: modelos, bibliotecas, plugins e servidores de ferramentas (*supply chain*). Fixe versões, verifique a procedência e trate ferramentas de terceiros como código de terceiros.

### Consumo ilimitado { #consumo-ilimitado }
Entradas ou bugs que disparam custo, tempo ou uso de recursos fora de controle (*unbounded consumption*). Mitigado com limites de tamanho, de passos, de tempo e de orçamento.
→ [Custo e latência](producao/custo-e-latencia.md)

### PII { #pii }
*Personally Identifiable Information*, informações que identificam uma pessoa, como nome, CPF, e-mail e endereço. Na LGPD, correspondem a dados pessoais. Mascare quando possível antes de enviar a um modelo e antes de gravar em logs.

### LGPD { #lgpd }
Lei Geral de Proteção de Dados (Lei nº 13.709/2018), que regula o tratamento de dados pessoais no Brasil. Afeta o que se envia ao provedor do modelo, o que se guarda em logs e como se tratam decisões automatizadas.

### ANPD { #anpd }
Autoridade Nacional de Proteção de Dados, órgão responsável por regulamentar e fiscalizar a LGPD.

### RIPD { #ripd }
Relatório de Impacto à Proteção de Dados Pessoais: documento que descreve os tratamentos de dados e os riscos associados, com medidas de mitigação. Pode ser exigido em tratamentos de maior risco.

### OWASP Top 10 para LLMs { #owasp-llm }
Lista dos dez riscos mais críticos em aplicações com LLM, mantida pelo OWASP GenAI Security Project. A edição vigente é a de 2026, publicada em 4 de agosto de 2026. Quando o modelo age como agente, o complemento é o *OWASP Top 10 for Agentic Applications*.
→ [Segurança em sistemas com LLM](producao/seguranca.md)

### MITRE ATLAS { #mitre-atlas }
Base de conhecimento de táticas e técnicas usadas em ataques a sistemas de IA, no estilo do MITRE ATT&CK. Útil para estruturar modelagem de ameaças e testes.

---

## Siglas { #siglas }

| Sigla | Significado | Verbete |
|---|---|---|
| ANPD | Autoridade Nacional de Proteção de Dados | [ANPD](#anpd) |
| BM25 | Algoritmo clássico de ranqueamento por palavras | [Busca lexical](#busca-lexical) |
| DPO | *Data Protection Officer*, encarregado de dados | [LGPD](#lgpd) |
| LGPD | Lei Geral de Proteção de Dados | [LGPD](#lgpd) |
| LLM | *Large Language Model* | [LLM](#llm) |
| MCP | *Model Context Protocol* | [MCP](#mcp) |
| OWASP | *Open Worldwide Application Security Project* | [OWASP Top 10 para LLMs](#owasp-llm) |
| PII | *Personally Identifiable Information* | [PII](#pii) |
| RAG | *Retrieval-Augmented Generation* | [RAG](#rag) |
| RIPD | Relatório de Impacto à Proteção de Dados Pessoais | [RIPD](#ripd) |
| TTFT | *Time to first token* | [TTFT](#ttft) |
