---
title: "Amazon Bedrock: objetivo, fundamento e por que existe"
---

# Amazon Bedrock

**Amazon Bedrock** é o serviço da AWS para criar aplicações e agentes de IA generativa usando modelos já prontos.

## Objetivo

Permitir que empresas coloquem IA em seus produtos sem precisar gerenciar infraestrutura, como servidores e GPUs.

## Fundamento

Baseia-se em *foundation models*: grandes modelos pré-treinados que servem para muitas tarefas. O Bedrock é um serviço totalmente gerenciado que oferece, por meio de uma API unificada, mais de 100 modelos da Amazon e de outras empresas de IA, como Anthropic, DeepSeek e OpenAI.

A aplicação envia o pedido pela API, o modelo escolhido processa e a cobrança é feita pelo uso (há também outras modalidades).

Sobre essa base, é possível:

- conectar o modelo aos seus próprios documentos (RAG), para respostas baseadas neles;
- ajustar modelos com seus dados (*fine-tuning*);
- aplicar filtros de segurança (*Guardrails*);
- criar agentes que executam tarefas (*AgentCore*).

## Por que existe

Usar IA generativa por conta própria é caro e complexo: é preciso hardware, contratos com vários fornecedores, segurança e escala. O Bedrock resolve isso dentro da AWS, onde muitas empresas já guardam seus dados, e facilita trocar de modelo quando surge um melhor. Para a Amazon, é também a forma de competir na corrida da IA com a Microsoft e o Google.

## Analogia

É como uma tomada de energia para IA: você liga sua aplicação e consome, sem precisar construir a usina.

## Referências

- [O que é o Amazon Bedrock? (documentação da AWS)](https://docs.aws.amazon.com/pt_br/bedrock/latest/userguide/what-is-bedrock.html)
- [Visão geral do Amazon Bedrock, em inglês](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)

*Informações consultadas em dezembro de 2026.*
