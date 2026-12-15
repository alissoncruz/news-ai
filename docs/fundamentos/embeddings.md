# Embeddings

!!! warning "Em breve"

    Este capítulo ainda está em escrita. O link permanece para a trilha não mudar quando o texto for publicado.

O capítulo vai tratar o embedding como representação numérica de um texto, produzida por um modelo próprio, em geral diferente do modelo que gera a resposta. Vai cobrir por que textos parecidos ficam próximos nesse espaço, o que uma busca por similaridade devolve, e o que um serviço precisa guardar junto do vetor: o texto original, a origem e o identificador.

Pré-requisito: [Tokens, janela de contexto e statelessness](tokens-janela-contexto.md). O embedding também é medido em tokens de entrada, e o texto recuperado volta a competir por lugar na janela.
