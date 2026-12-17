# Arquitetura de sistemas de IA

Este ebook é material de estudo diário sobre o que muda num sistema quando um modelo de linguagem passa a fazer parte dele. O público é o Alisson, engenheiro de software sênior em Java e Kotlin em transição para AI Engineer, e amigos desenvolvedores no mesmo percurso.

O foco é arquitetura. Prompt bonito não entra aqui. Entra o que você decide antes de chamar o modelo: o que vai no contexto, onde o estado da conversa mora, como a resposta volta token a token, e como isso aparece em custo, latência e operação.

O site é atualizado capítulo a capítulo. A data no rodapé de cada página é a da última alteração daquele arquivo.

## Como ler

Os dois capítulos do topo mostram o sistema inteiro. O resto da trilha abre cada caixa.

1. **[Arquitetura de referência](arquitetura/referencia.md).** Camadas de um projeto com LLM, RAG e agente, o fluxo de uma requisição e quando usar cada caminho.
2. **[Estudo de caso: entregas](estudos-de-caso/loja-entregas.md).** A mesma arquitetura numa loja online, com "cadê meu pedido?" e atraso de entrega.
3. **[Fundamentos de LLM](fundamentos/index.md).** O mecanismo de uma chamada. O capítulo de tokens já está publicado.
4. **RAG, agentes e produção.** O detalhe de cada caixa. Vários capítulos ainda estão em breve.
5. **[Certificações](certificacoes/anthropic-e-google.md).** Em paralelo, se a meta é uma credencial da Anthropic ou do Google: quais existem e por onde estudar.
6. **[Novidades da IA](novidades/index.md).** Edição semanal, com o que saiu de novo e por que isso muda um sistema. Dá para acompanhar pelo RSS.

As seções de detalhe assumem o capítulo de tokens. A arquitetura de referência e o estudo de caso podem ser lidos antes: eles recapitulam o mínimo e apontam para o capítulo de tokens quando o mecanismo importa.

Páginas marcadas como **em breve** são lugar reservado na trilha. O título e o escopo ficam estáveis para os links não mudarem quando o texto entrar.

Leia com um serviço na cabeça: um endpoint Spring, um BFF em Kotlin, uma função que hoje devolve JSON. As perguntas do quadro **Para fixar** pedem uma resposta escrita sobre esse serviço. Uma página por dia chega. Reler o capítulo publicado quando o seguinte sair faz parte do método, porque os conceitos se empilham.

Números de preço e o tamanho da janela de cada modelo ficam de fora de propósito. Eles mudam por provedor e por versão. A decisão de arquitetura permanece: a chamada tem um orçamento de tokens, e a sua aplicação é quem monta esse orçamento.

## Onde estamos

| Seção | Agora |
| --- | --- |
| [Novidades da IA](novidades/index.md) | [Edição 1](novidades/index.md), de 15 de dezembro de 2026. Sai toda semana. |
| [Arquitetura](arquitetura/referencia.md) | [Arquitetura de referência](arquitetura/referencia.md) publicada. |
| [Estudos de caso](estudos-de-caso/loja-entregas.md) | [Loja online e entregas](estudos-de-caso/loja-entregas.md) publicado. |
| [Certificações](certificacoes/anthropic-e-google.md) | [Anthropic e Google](certificacoes/anthropic-e-google.md) publicado. |
| [Glossário](glossario.md) | Termos da trilha, com link para o capítulo de cada um. |
| [Fundamentos de LLM](fundamentos/index.md) | [Tokens, janela de contexto e statelessness](fundamentos/tokens-janela-contexto.md) publicado. Embeddings e parâmetros de geração em breve. |
| [RAG](rag/index.md) | Capítulos em breve. |
| [Agentes e tool calling](agentes/index.md) | Capítulos em breve. |
| [IA em produção](producao/index.md) | [Segurança](producao/seguranca.md) publicada. Avaliação, observabilidade e custo ainda em breve. |

## O que este ebook não substitui

A documentação do provedor que você for usar. Limite de contexto, formato da API e preço vigente estão lá, e este texto aponta para essas páginas em vez de copiar a tabela. Quando um capítulo citar um comportamento de API, a referência no final é a fonte.
