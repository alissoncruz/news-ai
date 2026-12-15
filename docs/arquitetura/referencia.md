# Arquitetura de referência: projeto com LLM, RAG e agente

Este capítulo é o mapa de um serviço que usa modelo de linguagem. Serve para começar um projeto e para nomear as caixas antes de escolher fornecedor. Não é uma stack obrigatória: uma requisição pode usar só uma parte.

O público é quem já desenha backend. A correspondência com controller, application service, adapter, fila e banco está numa tabela mais abaixo. O mecanismo de uma chamada (token, janela, statelessness) está em [Tokens, janela de contexto e statelessness](../fundamentos/tokens-janela-contexto.md). Um exemplo inteiro, pequeno, está no [estudo de caso de entregas](../estudos-de-caso/loja-entregas.md).

## O mínimo que o mapa assume

Uma chamada ao modelo é stateless. O que o modelo vê é o corpo daquela requisição: instruções, histórico que você reenviou, trechos recuperados, a pergunta e o espaço da resposta. A unidade desse corpo é o token, e existe um teto. A aplicação guarda o histórico e monta o corpo de novo a cada turno, como um `POST` sem sessão do outro lado.

RAG escolhe quais trechos de documento entram nesse corpo. Uma ferramenta é uma função sua que o modelo pode pedir e que o seu código executa. Um agente, aqui, é o ciclo em que o orquestrador repete "chamar o modelo, e se vier um pedido de ferramenta, executar e devolver o resultado" até haver uma resposta final ou um teto de voltas.

## As camadas

### Interface e orquestrador

A interface é a API que o cliente chama: o aplicativo, o painel interno, um BFF. Ela autentica, valida o contrato HTTP e devolve a resposta. O prompt não mora no controller.

O orquestrador é o application service do turno. Ele lê a memória, decide se busca documento, chama o modelo, executa ferramenta quando o modelo pede, grava o turno e emite o rastro. O ciclo é código seu. O modelo não segura o loop.

### Modelo

O LLM é um cliente HTTP stateless. Cada volta do ciclo é uma chamada nova, com a lista de mensagens daquela volta. Definição de ferramenta, resultado de ferramenta e trechos de RAG entram nessa lista e disputam a janela. A resposta final sai um token por vez. Dá para transmitir esses tokens ao cliente. As voltas de ferramenta acontecem antes dessa resposta final.

Alguns provedores também executam ferramentas do lado deles, por exemplo uma busca na web. Ferramenta que lê pedido, estoque, chamado ou qualquer API interna roda no seu processo. O modelo só devolve o pedido estruturado. A [documentação de function calling da OpenAI](https://developers.openai.com/api/docs/guides/function-calling) e a [de tool use da Anthropic](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) descrevem esse pedido e a volta com o resultado.

### Ferramentas

Uma ferramenta é um adapter. O schema (nome, argumentos, descrição curta) vai no contexto para o modelo saber que ela existe. A implementação chama uma API interna com o principal de quem está na sessão, não com uma credencial que vê tudo.

O modelo escolhe o nome e preenche o argumento. Quem autoriza, valida e executa o efeito é o orquestrador. Cobrança, reenvio, cupom e abertura de chamado são efeitos colaterais: entram numa lista fechada, com idempotência, e em geral só depois de uma confirmação explícita.

### Ingestão e retriever

A ingestão fica fora do caminho da requisição. É um pipeline, no mesmo espírito de um ETL com fila:

1. Uma fonte muda: política, FAQ, manual, página de ajuda.
2. Um worker corta o texto em pedaços e grava metadados (origem, tipo, vigência).
3. Um modelo de embedding, em geral outro modelo, transforma cada pedaço em vetor.
4. O vetor e o texto vão para o banco vetorial.

A requisição do usuário não espera esse worker e não fatia PDF. Quando a fonte muda, o índice fica atrás da fonte até o job terminar. Essa defasagem é visível no desenho: o banco vetorial é outro banco, com a própria consistência.

O retriever é a leitura, no turno. Ele pega a pergunta, busca pedaços próximos e devolve poucos. O orquestrador coloca só esses pedaços no contexto. Se a soma estourar a janela, resume ou corta, como no capítulo de tokens. Pedido, saldo e evento ao vivo não passam por esse pipeline. Isso é registro transacional e sai por ferramenta.

### Memória

A memória da conversa é um store seu, chaveado por usuário ou por conversa. O orquestrador lê no começo do turno e grava no fim. Várias instâncias leem o mesmo store. Memória local de pod perde o fio no request seguinte.

Histórico longo estoura a janela. A política de cortar turnos antigos ou de resumir o prefixo é do orquestrador, antes da chamada. O que não pode se perder num resumo (restrição de segurança, identificador da conta) tem lugar fixo e entra em toda chamada enquanto for verdade.

### Guardrails, observabilidade e avaliação

Guardrail é validação e autorização no seu código, nos pontos em que um backend já faz isso:

- a API autentica antes do orquestrador;
- a ferramenta autoriza com o principal da sessão;
- o argumento tem de ser válido, e uma ação irreversível tem de estar na lista permitida;
- texto recuperado é dado, não instrução nova;
- fato operacional na resposta (status, prazo prometido, número de chamado) precisa ter saído de uma ferramenta nesta conversa;
- o ciclo tem teto de voltas e teto de tokens de saída.

Observabilidade usa o mesmo correlation id do restante do serviço. Por turno, vale registrar modelo, latência até o primeiro token, latência total, tokens de entrada e de saída, ferramentas chamadas e se falharam, se houve corte de contexto, e os identificadores dos trechos recuperados. O corpo do prompt fica fora do log por padrão.

Avaliação é uma suíte, no mesmo espírito de um teste de contrato. Um caso tem entrada, o contexto disponível, a ferramenta que deveria ter sido chamada e o que a resposta precisa respeitar. A suíte roda quando muda modelo, prompt de sistema, corte de documento ou a política que decide uma ação.

## As peças juntas

```mermaid
flowchart LR
    subgraph turno [Turno]
        cliente["Cliente ou equipe interna"] --> api["Interface / API"]
        api --> orch["Orquestrador"]
        orch --> guard["Guardrails"]
        orch --> mem["Memória"]
        orch --> ret["Retriever"]
        orch --> llm["LLM"]
        orch --> tools["Ferramentas"]
    end
    subgraph ingestao [Ingestão assíncrona]
        fontes["Fontes"] --> chunk["Chunking"]
        chunk --> emb["Embeddings"]
        emb --> vec["Banco vetorial"]
    end
    ret --> vec
    tools --> internas["APIs internas"]
    orch --> obs["Observabilidade"]
    aval["Avaliação"] --> orch
```

O turno entra pela API, passa pelo orquestrador e pelas caixas ligadas a ele: guardrails, memória, retriever, LLM, ferramentas e observabilidade. A cadeia fontes, chunking, embeddings e banco vetorial fica fora desse caminho. É o pipeline assíncrono, uma fila e um worker, não o request. Avaliação aponta para o orquestrador por fora, como uma suíte. Observabilidade escuta o turno.

## O fluxo de uma requisição

O diagrama abaixo é uma requisição que precisa de documento e de dado vivo. Pergunta só de política pode pular a ferramenta. Pergunta só de registro ("cadê o pedido") pode pular o retriever. As duas chamadas ao modelo são duas requisições HTTP. O histórico da segunda inclui o pedido da ferramenta e o resultado.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant API as API
    participant O as Orquestrador
    participant M as Memória
    participant R as Retriever
    participant L as LLM
    participant T as Ferramenta
    participant S as API interna

    C->>API: Pergunta
    API->>O: Turno autenticado
    O->>M: Lê o histórico
    O->>R: Busca trechos
    R-->>O: Documentos que couberem
    Note over O: Guardrail de entrada
    O->>L: Sistema, histórico, trechos e pergunta
    L-->>O: Pedido de ferramenta
    Note over O: Valida argumento e permissão
    O->>T: Executa com o usuário da sessão
    T->>S: Chamada à API interna
    S-->>T: Dado
    T-->>O: Resultado
    O->>L: Resultado da ferramenta no contexto
    loop Um token por vez
        L-->>O: Próximo token da resposta
    end
    O->>M: Grava o turno
    O-->>API: Resposta
    API-->>C: Resposta
```

O formato do orquestrador cabe num esboço. `MAX_STEPS` é decisão de produto. O valor fica baixo o bastante para um bug não repetir a volta sem limite. Cada volta é uma geração nova e um reenvio do que já aconteceu.

```kotlin
sealed interface Step {
    data class Final(val text: String) : Step
    data class ToolCall(val name: String, val args: Map<String, String>) : Step
}

fun turn(userId: String, userText: String): String {
    val history = memory.load(userId)
    val chunks = retriever.search(userText)
    var messages = promptOf(history, chunks, userText)
    repeat(MAX_STEPS) {
        when (val step = llm.complete(messages)) {
            is Step.Final -> {
                memory.save(userId, messages, step.text)
                return step.text
            }
            is Step.ToolCall -> {
                val result = tools.execute(step, currentUser())
                messages = messages + record(step) + record(result)
            }
        }
    }
    return fallbackSemRespostaFinal()
}
```

`tools.execute` é o único lugar que atravessa para a API interna. Se a ferramenta falha, o resultado devolvido ao modelo diz a falha. A resposta ao cliente não inventa o dado que a API não trouxe.

## Quando usar só LLM, RAG ou agente

| A resposta depende de | Caminho |
| --- | --- |
| Conhecimento geral, e você aceita variação | Só o LLM. Exemplo: explicar um conceito, rascunhar um texto interno. |
| Um texto seu, que muda e não cabe inteiro na janela | RAG. Exemplo: a política de prazo vigente. |
| Um registro vivo ou uma escrita no seu sistema | Ferramenta, em geral dentro do ciclo do agente. Exemplo: status do pedido, abrir chamado. |
| Texto seu e registro vivo na mesma pergunta | RAG e agente juntos. Exemplo: "atrasou, o que a política permite, e registra a escolha". |

FAQ estável e curta às vezes cabe no prompt de sistema e dispensa índice. No momento em que o texto cresce, muda com frequência ou precisa citar a fonte, ele sai do prompt e vai para a ingestão.

Relatório que uma consulta já responde (lista de pedidos atrasados, por região) continua sendo consulta. O modelo entra se alguém pede uma narrativa em cima dessa lista e da política. Colocar um agente na frente de um `SELECT` acrescenta latência e um lugar para o texto divergir da tabela.

## Decisões que este desenho já toma

- A ingestão é assíncrona, com fila. O turno só lê o índice.
- Documento vai para o banco vetorial. Registro transacional vai para a API dona do dado.
- A ferramenta carrega o principal de quem chamou. O modelo não ganha credencial de serviço.
- Efeito colateral passa por lista fechada, idempotência e, quando mexe em dinheiro ou entrega, por confirmação.
- O store da conversa é seu. Um id de conversa no provedor é uma opção de persistência, com o ciclo de vida daquele provedor. A janela continua valendo.
- Texto recuperado não altera a instrução do sistema.
- Fato operacional na resposta tem origem numa ferramenta desta conversa.
- O ciclo tem teto. Streaming encurta a espera percebida da resposta final e não reduz o trabalho das voltas anteriores.

## O que você já conhece do backend

| Caixa | No backend tradicional |
| --- | --- |
| Interface / API | Controller ou BFF. Autentica e valida o HTTP. |
| Orquestrador | Application service. Coordena, não é o domínio. |
| LLM | Cliente de uma API sem sessão. |
| Ferramenta | Adapter para outra API, com o principal da requisição. |
| Ingestão | Worker consumindo fila. O request não faz o ETL. |
| Banco vetorial | Outro banco. A leitura pode estar atrás da escrita. |
| Retriever | Serviço de busca na frente desse banco. |
| Memória | Store de sessão compartilhado entre instâncias. |
| Guardrail | Validação e autorização onde o efeito acontece. |
| Observabilidade | Trace, métrica e log com o mesmo correlation id. |
| Avaliação | Suíte de contrato no pipeline de mudança. |

!!! question "Para fixar"

    Escreva com um serviço que você manteria.

    1. Quais caixas deste mapa a sua próxima funcionalidade realmente usa? Quais ficam de fora no primeiro incremento?
    2. Qual dado é documento (índice) e qual dado é registro (API)? O que quebra se você inverter os dois?
    3. Onde está o código que impede a ferramenta de agir com a credencial errada ou de repetir um efeito colateral?
    4. O que você registra por turno, e o que fica de fora do log?

## Nesta trilha

- [Tokens, janela de contexto e statelessness](../fundamentos/tokens-janela-contexto.md) explica por que o corpo da chamada é um orçamento e por que o histórico é reenviado.
- [Estudo de caso: entregas de uma loja online](../estudos-de-caso/loja-entregas.md) aplica o mapa a "cadê meu pedido?" e a atraso de entrega.
- Embeddings, o detalhe de tool calling, avaliação e observabilidade têm capítulos próprios, ainda em escrita, nas seções seguintes.

## Referências

- [Function calling, OpenAI](https://developers.openai.com/api/docs/guides/function-calling). O modelo pede a ferramenta. A aplicação é quem a executa e devolve o resultado.
- [Tool use, Anthropic](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview). Ferramenta de cliente roda na aplicação. Há também ferramenta executada pelo provedor. API interna fica no primeiro caso.
- [Conversation state, OpenAI](https://developers.openai.com/api/docs/guides/conversation-state). A geração é stateless. Reenviar a lista ou usar um id de conversa são dois jeitos de persistir o fio.
- [Context windows, Anthropic](https://platform.claude.com/docs/en/build-with-claude/context-windows). Sistema, mensagens, ferramentas e a resposta compartilham a janela.
