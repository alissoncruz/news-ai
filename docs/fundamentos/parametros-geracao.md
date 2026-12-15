# Parâmetros de geração

!!! warning "Em breve"

    Este capítulo ainda está em escrita. O link permanece para a trilha não mudar quando o texto for publicado.

O capítulo vai tratar os controles de uma geração: temperatura, `top_p`, sequências de parada e o teto de tokens de saída. O eixo é de arquitetura. Esses parâmetros mudam variância, tamanho da resposta, latência e custo. Não é um catálogo de valores recomendados.

Pré-requisito: [Tokens, janela de contexto e statelessness](tokens-janela-contexto.md). O teto de saída reserva espaço dentro da janela e limita quanto a geração token a token pode durar.
