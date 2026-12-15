# Tokens, janela de contexto e statelessness

Uma chamada de modelo de linguagem é um `POST` com um orçamento finito. A unidade desse orçamento é o token. A aplicação monta o corpo, o modelo devolve a continuação um token por vez, e a chamada seguinte não herda nada da anterior, a menos que a aplicação coloque de novo no corpo o que quer que o modelo veja.

Quem vem de serviço Java ou Kotlin pode ler o resto do capítulo com um BFF na cabeça. O modelo entra como dependência remota sem sessão. O chat que a pessoa vê na tela é estado da sua aplicação.

## O modelo lê tokens

O texto que você escreve é convertido, antes da rede neural, por um tokenizador. Um token é um pedaço desse texto segundo o vocabulário daquele modelo: uma palavra inteira, um pedaço de palavra, um sinal de pontuação, um espaço que antecede a palavra, ou uma sequência de bytes. Algoritmos comuns de tokenização em subpalavras são BPE, WordPiece e Unigram. A documentação do Hugging Face resume os três.

Duas consequências diretas para o serviço:

- Contar palavras, ou fazer `split(" ")`, não mede a chamada. O mesmo enunciado vira quantidades diferentes de tokens em modelos diferentes, porque cada um tem o próprio vocabulário.
- Código, JSON, pontuação e texto em português gastam tokens à parte da intuição de "uma palavra, um token". A regra prática publicada pela OpenAI, cerca de quatro caracteres por token, vale como ordem de grandeza para inglês comum. Ela não fecha orçamento de produto. O número que vale é o do tokenizador do modelo que você vai chamar, ou o campo de uso devolvido pela API depois da chamada.

Para inspecionar uma string na tokenização da OpenAI, use o [tokenizador deles](https://platform.openai.com/tokenizer). Para contar em código no ecossistema deles, o pacote é o [tiktoken](https://github.com/openai/tiktoken). Outro provedor exige o contador daquele provedor. Um total obtido num tokenizador não se transfere para o modelo do vizinho.

Há ainda um overhead de formato. Numa API de chat, cada mensagem carrega papel (`system`, `user`, `assistant`) e marcadores que o modelo também lê. A documentação da OpenAI registra que a formatação das mensagens adiciona tokens além do texto visível. Por isso a soma dos conteúdos, mesmo com o tokenizador certo, é uma estimativa da entrada. A contagem fechada é a que a resposta da API devolve.

## A resposta sai um token por vez

O treino desses modelos é prever o próximo token dado os anteriores. Na geração, o processo se repete: o modelo escolhe um token, esse token entra na sequência, e a previsão recomeça. A resposta que a pessoa lê é essa sequência, decodificada de volta para texto. A geração para num token de fim ou quando atinge o teto de saída que você pediu.

Isso separa dois trechos do tempo da chamada.

- **Entrada.** O modelo processa o prompt inteiro antes de emitir o primeiro token da resposta. Prompt maior, mais trabalho até o primeiro token.
- **Saída.** Cada token seguinte espera o anterior. Resposta mais longa, mais tempo até o último token. A latência total cresce com o tamanho da saída porque a saída é serial.

Streaming encaixa nesse mecanismo. O cliente pode exibir cada token conforme ele chega. O tempo até aparecer alguma coisa na tela cai. O tempo até a resposta ficar pronta continua amarrado à quantidade de tokens gerados. Streaming muda a percepção de espera. Não encolhe o trabalho da geração.

O custo segue a mesma unidade. Provedores cobram tokens de entrada e tokens de saída, em geral com preços diferentes, e a tabela muda. Este ebook não fixa valor. A documentação da OpenAI descreve o princípio: a chamada custa pelos tokens dos dois lados, e o preço de um lado não precisa ser o do outro. Na prática, leia o campo de uso da resposta (`prompt` / entrada e `completion` / saída, no vocabulário de cada API) e a tabela vigente do contrato que você assinou. Estimar dinheiro com a regra dos quatro caracteres, ou com preço decorado, erra os dois lados.

Alguns modelos ainda gastam tokens numa etapa de raciocínio antes do texto visível. A documentação da OpenAI inclui esses tokens na janela e na contagem de saída, quando o modelo trabalha assim. Se o seu provedor tem essa etapa, ela entra no mesmo orçamento. Não é um canal paralelo gratuito.

## A janela de contexto é o teto da chamada

A janela de contexto é o máximo de tokens que uma chamada pode usar. Dentro dela cabem, somados:

- o prompt de sistema, com as instruções estáveis;
- o histórico que a aplicação decidir reenviar;
- os documentos recuperados, quando houver RAG;
- a pergunta deste turno;
- a resposta que o modelo ainda vai gerar.

Definições de ferramenta, quando o capítulo de agentes entrar, também ocupam esse espaço. Imagem e outros anexos entram pela regra do provedor, em geral convertidos para tokens. O ponto de arquitetura é único: tudo o que a chamada precisa ver, mais o que ela vai escrever, disputa o mesmo teto.

O número do teto é por modelo e por versão. A [documentação de janela de contexto da Anthropic](https://platform.claude.com/docs/en/build-with-claude/context-windows) e o [guia de estado de conversa da OpenAI](https://developers.openai.com/api/docs/guides/conversation-state) descrevem a soma. Eles também mostram limites de exemplo que envelhecem. Use a ficha do modelo que está em produção, não um número copiado de um artigo.

Cabe reservar espaço para a resposta. Se a entrada já ocupa a janela inteira, não sobra onde gerar. APIs também expõem um teto próprio de saída. Os dois limites valem ao mesmo tempo: a resposta não pode passar do máximo de saída, e entrada mais saída não podem passar da janela.

Quando a soma estoura, a chamada falha ou o provedor corta. Nenhum dos dois é uma política de produto. A política é sua, antes do `POST`: resumir ou cortar.

```mermaid
flowchart TD
    sistema["Prompt de sistema"] --> janela["Janela desta chamada"]
    historico["Histórico"] --> janela
    documentos["Documentos do RAG"] --> janela
    pergunta["Pergunta"] --> janela
    resposta["Resposta"] --> janela
    janela --> cabe{"Cabe no limite?"}
    cabe -->|Sim| gera["Gera a resposta, um token por vez"]
    cabe -->|Estourou o limite| corta["Resumir ou cortar"]
    corta --> menor["Histórico ou documentos menores"]
    menor --> deNovo["Nova soma, com espaço para a resposta"]
    deNovo --> gera
```

A resposta aparece na soma porque os tokens que o modelo ainda vai emitir ocupam a janela junto com o que você enviou. A ramificação da direita é decisão da aplicação: encolher histórico, encolher documentos, ou os dois, e só então chamar o modelo.

Encher a janela porque ela existe piora três coisas ao mesmo tempo. A entrada fica mais cara, o tempo até o primeiro token aumenta, e a resposta passa a depender de um contexto que ninguém curou. A documentação da Anthropic trata essa curadoria como parte do desenho, inclusive pela queda de qualidade em contextos longos. RAG, na próxima seção, é o nome da política que escolhe documentos. O corte de histórico é a política que escolhe turnos.

## O modelo é stateless

Os pesos do modelo não guardam a sua conversa. Cada chamada é independente. O que o modelo "lembra" naquele turno é o que está no corpo da requisição.

A interface de chat esconde isso. A pessoa vê um fio contínuo. Por baixo, a aplicação mantém a lista de mensagens e a reenvia inteira a cada turno: prompt de sistema, perguntas anteriores, respostas anteriores e a pergunta nova. É o mesmo desenho de um serviço REST sem sessão. O servidor não consulta um `HttpSession`. Se ninguém reapresentar o estado, a próxima chamada começa do zero.

```mermaid
sequenceDiagram
    participant U as Usuário
    participant A as Aplicação
    participant L as LLM

    U->>A: Turno 1, pergunta
    Note over A: Inclui a pergunta no histórico
    A->>L: Sistema mais histórico
    loop Um token por vez
        L-->>A: Próximo token
    end
    A-->>U: Resposta do turno 1
    Note over A: Anexa a resposta ao histórico

    U->>A: Turno 2, nova pergunta
    Note over A: Reenvia o histórico inteiro
    A->>L: Sistema mais turno 1 mais pergunta nova
    loop Um token por vez
        L-->>A: Próximo token
    end
    A-->>U: Resposta do turno 2
```

No turno 2 o modelo só conhece o turno 1 porque a aplicação colocou aquele trecho no corpo. Trocar de instância no meio da conversa, sem um store compartilhado, apaga o fio. O modelo não é o lugar onde isso se recupera.

Alguns provedores oferecem um objeto de conversa com identificador, para o cliente não montar a lista à mão. A OpenAI documenta isso na Conversations API, ao lado do modo manual. O identificador muda quem persiste a lista. Não muda o contrato da geração: a chamada continua limitada pela janela, e o que não estiver no contexto montado para aquele turno não participa da previsão. Para um serviço com exigência de retenção, criptografia ou várias instâncias, o store da própria aplicação segue sendo o desenho explícito. A API de conversa do provedor é uma opção de persistência, com o ciclo de vida e a região daquele provedor.

!!! note "Onde isso mora no serviço"

    Trate a lista de mensagens como estado de sessão. Grave essa lista num store compartilhado antes de considerar o turno concluído. Memória local de um pod não sobrevive ao próximo request em outra instância, nem a um restart.

## O que muda no desenho

As decisões abaixo são o motivo deste capítulo existir. As seções seguintes aprofundam cada uma.

**O que entra no contexto.** Instruções estáveis ficam no prompt de sistema e viajam em toda chamada. Fatos sobre o usuário, sobre o domínio ou sobre um documento entram só quando o turno precisa deles. Colar o acervo inteiro a cada pergunta gasta a janela com texto que a pergunta não usa. A escolha desse subconjunto é o RAG.

**Resumir ou cortar o histórico.** Dois mecanismos cobrem o estouro, e os dois perdem informação de um jeito diferente.

- Cortar descarta turnos antigos e mantém os recentes literais. O começo da conversa some. Detalhe recente permanece fiel.
- Resumir comprime os turnos antigos num texto novo e mantém literais só os últimos. O modelo passa a ver o resumo, não o que foi dito. Nome, número e restrição que o resumo omitiu deixam de existir para a chamada.

Um desenho comum é a combinação: resumo do prefixo antigo, turnos recentes intactos, e um teto de tokens para o bloco inteiro. O que o produto não pode perder (uma restrição de segurança, um identificador de conta) não deve depender de sobreviver a um resumo. Esse trecho tem lugar fixo, em geral no sistema ou num registro curto à parte, e entra em toda chamada até deixar de ser verdade.

**Custo e latência.** Entrada e saída se controlam por alavancas diferentes. Encurtar sistema, histórico e documentos reduz tokens de entrada e o tempo até o primeiro token. Limitar o teto de saída reduz o pior caso da geração serial, e portanto o pior caso de latência e da parcela de tokens de saída. Streaming melhora o tempo até a interface mostrar algo, com a resposta completa ainda custando todos os tokens gerados. A medição é o uso devolvido pela API, por requisição, associado ao identificador do turno. Sem isso, a conversa sobre custo fica em cima de estimativa.

## Um loop que reenvia o histórico

O código abaixo é o contrato, em Kotlin, sem SDK de provedor. `complete` é o `POST`. A lista `messages` é o corpo inteiro. Nada fica do outro lado entre uma chamada e a próxima.

```kotlin
data class Message(val role: String, val content: String)

class ChatLoop(
    private val systemPrompt: String,
    private val complete: (List<Message>) -> String,
) {
    private val history = mutableListOf<Message>()

    fun ask(userText: String): String {
        history += Message(role = "user", content = userText)
        val messages = listOf(Message(role = "system", content = systemPrompt)) + history
        val answer = complete(messages)
        history += Message(role = "assistant", content = answer)
        return answer
    }
}

fun main() {
    val chat = ChatLoop(systemPrompt = "Seja breve.") { messages ->
        println("POST /completions  mensagens=${messages.size}")
        "resposta simulada"
    }
    chat.ask("O que é um token?")
    chat.ask("Quantas mensagens você recebeu agora?")
}
```

A saída do `main` é:

```text
POST /completions  mensagens=2
POST /completions  mensagens=4
```

No primeiro turno o corpo tem o sistema e a pergunta. No segundo, o sistema, a pergunta, a resposta anterior e a pergunta nova. O crescimento é o reenvio. Num serviço de verdade, `complete` publica essa lista no provedor e devolve o texto. Antes de publicar, o mesmo ponto do código mede tokens e, se a soma com o espaço reservado à resposta estourar a janela, resume ou corta e monta `messages` de novo.

O `history` desse exemplo vive na memória do processo. Vale para um script. No serviço, essa lista é a sessão: identificada pelo usuário ou pela conversa, lida no começo do turno e gravada no fim.

!!! question "Para fixar"

    Escreva as respostas antes de reler. Use um serviço que você manteria em produção.

    1. A mesma pergunta pode gerar uma resposta curta ou uma resposta longa. O que muda no tempo até o último token? O que o streaming muda para quem está olhando a tela?
    2. No seu serviço, qual componente guarda a lista de mensagens entre um `POST` e o próximo? O que acontece se o segundo turno cair em outra instância?
    3. Some sistema, histórico, documentos e pergunta, e reserve espaço para a resposta. Se passar da janela, o que você resume ou corta primeiro, e qual informação você se recusa a perder nesse corte?
    4. Por que `split(" ")` não serve para decidir se a chamada cabe?
    5. O provedor passa a aceitar um id de conversa e o seu código deixa de reenviar a lista. O que continua limitado pela janela de contexto?

O desenho que junta essas peças num serviço está na [arquitetura de referência](../arquitetura/referencia.md). O mesmo desenho, numa loja que acompanha entregas, está no [estudo de caso](../estudos-de-caso/loja-entregas.md).

## Referências

Páginas consultadas na escrita deste capítulo. Limites numéricos e preços ficam nessas fontes, porque mudam.

- [Tokenizer, OpenAI](https://platform.openai.com/tokenizer). O que é um token na API deles, o experimento interativo e a regra prática para inglês comum.
- [tiktoken](https://github.com/openai/tiktoken). Contagem de tokens no ecossistema OpenAI.
- [Tokenization algorithms, Hugging Face](https://huggingface.co/docs/transformers/tokenizer_summary). BPE, WordPiece e Unigram.
- [Advanced usage, OpenAI](https://developers.openai.com/api/docs/guides/advanced-usage). Seção *Managing tokens*: custo por token de entrada e de saída, tempo ligado à quantidade de tokens escritos, janela compartilhada e tokens extras de formatação das mensagens.
- [Conversation state, OpenAI](https://developers.openai.com/api/docs/guides/conversation-state). A geração é stateless; o modo manual reenvia as mensagens; a Conversations API persiste a lista; a janela inclui entrada, saída e, em alguns modelos, tokens de raciocínio.
- [Context windows, Anthropic](https://platform.claude.com/docs/en/build-with-claude/context-windows). O que entra na janela, inclusive sistema, mensagens, ferramentas e a própria resposta, e por que curar o contexto faz parte do desenho.
