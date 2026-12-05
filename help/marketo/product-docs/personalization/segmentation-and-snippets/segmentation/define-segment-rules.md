---
unique-page-id: 2359449
description: Saiba como definir regras de segmento que categorizam pessoas em grupos mutuamente exclusivos. Adicione filtros da Smart List, visualize Pessoas (Rascunho) e aprove segmentos para conteúdo dinâmico.
title: Definir regras de segmento
exl-id: e6631848-aa8c-4709-b182-4c88abbd365b
feature: Segmentation
TQID: https://experienceleague.adobe.com/MUGzaH4Rvuvy7aH9z4TUL8YVSZT163k3xcQ6XwMwY-8
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
subfeature_v2:
  - id: a1d50dda-6d94-4e16-8c30-5eb7181c4650
    internal-label: Segmentation
  - id: df8eb12b-4f82-491f-acbb-d74012ca5654
    internal-label: Snippets
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '400'
ht-degree: 1%
---
# Definir regras de segmento {#define-segment-rules}

A definição de Regras de segmento permite categorizar suas pessoas em diferentes grupos mutuamente exclusivos.

>[!PREREQUISITES]
>
>[Criar uma segmentação](/help/marketo/product-docs/personalization/segmentation-and-snippets/segmentation/create-a-segmentation.md)

1. Vá para o **[!UICONTROL Banco de Dados]**.

   ![](assets/image2017-3-28-14-3a7-3a42.png)

1. **[!UICONTROL Segmentações]** do Select a partir da árvore, em seguida, clique em um **Segmento** específico.

   ![](assets/image2017-3-28-14-3a11-3a15.png)

1. Clique em **[!UICONTROL Smart List]** e adicione filtros.

   ![](assets/image2017-3-28-14-3a18-3a19.png)

   >[!CAUTION]
   >
   >Atualmente, os segmentos não oferecem suporte aos operadores _No Passado_ e _No Período_ em filtros. Isso ocorre porque as segmentações só verificam atualizações quando um valor de dados de alteração é registrado. Esses valores são _não_ registrados para coisas que mudam automaticamente, como campos de fórmulas e datas. Além disso, operadores de data com intervalos de datas relativos não são compatíveis, pois são calculados no momento da aprovação da segmentação, não no momento de uma atividade Alterar valor de dados.

   >[!NOTE]
   >
   >No momento, os filtros &quot;Tipo de SFDC&quot; e &quot;Tipo de Microsoft&quot; não são compatíveis com as listas inteligentes de segmentação.

1. Preencha os valores apropriados para os filtros.

   ![](assets/image2017-3-28-14-3a18-3a33.png)

   >[!CAUTION]
   >
   >O comportamento do registro de atividades para campos de Conta pode afetar a qualificação. Portanto, desaconselhamos o uso de campos Account ao definir regras de segmento.

1. Clique na guia **[!UICONTROL Pessoas (Rascunho)]** para exibir as pessoas que podem se qualificar para serem membros deste segmento.

   ![](assets/image2017-3-28-14-3a20-3a15.png)

1. Vá para **[!UICONTROL Ações de segmentação]**. Clique em **[!UICONTROL Aprovar]**.

   ![](assets/image2014-9-15-11-3a36-3a7.png)

   >[!CAUTION]
   >
   >O número total de segmentos que você pode criar em uma segmentação depende do número e do tipo de filtros usados e também da complexidade da lógica dos seus segmentos. Embora você possa criar até 100 segmentos usando campos padrão, usar outros tipos de filtros pode aumentar a complexidade e sua segmentação pode deixar de ser aprovada. Alguns exemplos são: campos personalizados, membro de lista, campos de proprietário de lead e estágios de receita.
   >
   >Se você receber uma mensagem de erro durante a aprovação e precisar de assistência para reduzir a complexidade da segmentação, contate o [Suporte da Marketo](https://experienceleague.adobe.com/support/v2/?lang=pt-BR).

1. Confira o painel para obter uma visão geral rápida dos segmentos em um gráfico de pizza, bem como as regras aplicadas.

   ![](assets/image2014-9-15-11-3a36-3a19.png)

Bom trabalho! Esses segmentos serão úteis em vários lugares do Marketo.

>[!NOTE]
>
>Uma pessoa pode se qualificar para diferentes segmentos, mas eventualmente pertence a apenas um que depende da [ordem de prioridade dos segmentos](/help/marketo/product-docs/personalization/segmentation-and-snippets/segmentation/segmentation-order-priority.md).

>[!NOTE]
>
>A tela [!UICONTROL Pessoas (Rascunho)] mostra todas as pessoas que se qualificam para serem membros e nem sempre é a lista final de pessoas. Aprove seu segmento para ver a lista final.

>[!MORELIKETHIS]
>
>[Aprovar uma segmentação](/help/marketo/product-docs/personalization/segmentation-and-snippets/segmentation/approve-a-segmentation.md)
