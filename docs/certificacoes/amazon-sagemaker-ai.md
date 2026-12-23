---
title: "Amazon SageMaker AI: objetivo, fundamento e por que existe"
---

# Amazon SageMaker AI

O **Amazon SageMaker AI** é o serviço da AWS para desenvolver, treinar e implantar modelos de machine learning, tanto os tradicionais quanto os foundation models. Antes chamava-se só SageMaker e foi renomeado em dezembro de 2024. O nome "Amazon SageMaker" hoje designa uma plataforma mais ampla, que reúne dados, analytics e IA.

## Objetivo

Dar a cientistas de dados e engenheiros de ML um ambiente para criar **seus próprios modelos**, com controle sobre dados, algoritmo, treinamento e implantação.

## Fundamento

Baseia-se no ciclo de vida do machine learning:

1. **Preparar os dados:** limpar e organizar os exemplos históricos.
2. **Treinar:** o algoritmo aprende padrões a partir desses dados, com algoritmos prontos ou código seu.
3. **Avaliar e ajustar:** medir os acertos e melhorar os hiperparâmetros.
4. **Implantar:** publicar o modelo em um *endpoint* que responde às aplicações.
5. **Monitorar:** detectar perda de qualidade com o tempo e retreinar (MLOps).

A AWS gerencia as máquinas, mas você decide o tipo e a escala delas.

## Por que existe

Treinar e colocar um modelo em produção exige montar servidores, instalar bibliotecas, controlar versões e escalar o serviço. O SageMaker reúne essas etapas em um só lugar, para a equipe se concentrar no problema.

**Exemplo:** um banco treina um detector de fraudes com o histórico das próprias transações.

## SageMaker AI x Bedrock

| | Bedrock | SageMaker AI |
|---|---|---|
| Ideia central | Usar modelos prontos | Construir e controlar modelos |
| Público | Desenvolvedores de aplicações | Cientistas de dados e engenheiros de ML |
| Infraestrutura | Sem servidores para gerenciar | Mais controle e mais configuração |
| Uso típico | Chatbot, RAG, agentes | Fraude, previsão, modelos próprios |

**Analogia:** o Bedrock é pedir comida em um restaurante, e o SageMaker AI é ter uma cozinha profissional equipada. Os dois podem ser usados juntos.

## Referências

- [Amazon Bedrock ou Amazon SageMaker AI? (guia de decisão da AWS, em inglês)](https://docs.aws.amazon.com/decision-guides/latest/bedrock-or-sagemaker/bedrock-or-sagemaker.html)
- [Comparação entre Bedrock e SageMaker (AWS, em inglês)](https://aws.amazon.com/compare/bedrock-and-sagemaker/)

*Informações consultadas em dezembro de 2026.*
