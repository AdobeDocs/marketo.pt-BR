---
description: Saiba mais sobre modelos de Públicos preditivos e fatores que influenciam o. Use os insights de IA para ajustar o direcionamento e melhorar o desempenho da campanha.
title: Modelos e insights
exl-id: 7a01d6f0-000a-4b9a-8abb-9e7f9c4b1679
feature: Predictive Audiences
TQID: 'https://experienceleague.adobe.com/ikS8VQJfQ9ndHrtDY5K8GYbNYwJjk1nYkuqxnwfcWPY'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: 60e4be0b-b3ea-5f4e-8b8c-da0f5a08dacd
    internal-label: Predictive Audiences
topic_v2:
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '231'
ht-degree: 2%
---
# Modelos e insights {#models-and-insights}

O desempenho de seus modelos depende da qualidade e da integridade dos dados de entrada. Consulte o principal fator de influência para cada um dos modelos de IA de probabilidade. Além disso, consulte os principais fatores que resultam em um registro de evento mais alto/mais baixo, participação no evento ou cancelamentos de inscrição.

>[!NOTE]
>
>Comportamentos marcados com (+) influenciam positivamente as previsões (e vice-versa).

Use o seguinte para avaliar a integridade do seu modelo.

Navegue até a seção **[!UICONTROL Modelos e Integridade dos Dados]** em **[!UICONTROL Predictive Audiences]** na área **[!UICONTROL Administrador]** do Marketo Engage. Todos os modelos e seus status são mostrados aqui.

![Imagem 1](assets/models-and-insights-1.png)

* **Status do Treinamento**: indica se seu modelo está treinando ativamente (melhorando as previsões). O treinamento ocorre automaticamente a cada duas semanas. Qualquer modelo que esteja _Processando_ pode levar até 24 horas para ser concluído. Para qualquer modelo _com falha_, contate o [Suporte da Marketo](https://experienceleague.adobe.com/support/v2/?lang=pt-BR){target="_blank"}.
* **Status da Pontuação**: indica se o modelo está calculando previsões ativamente (porcentagens de probabilidade) para membros do programa.
* **Desempenho**: categorização da integridade do seu modelo com base na Integridade dos Dados e na Qualidade dos Dados (veja abaixo).
* **Integridade dos Dados**: porcentagem de atributos de dados que estão presentes/completos.
* **Qualidade dos dados**: porcentagem de atributos que contêm dados válidos e utilizáveis.
* **Último treinamento**: a data do modelo que é a melhor da avaliação entre o modelo atual e o novo modelo que é treinado a cada duas semanas.
