---
unique-page-id: 11378713
description: Como usar acionadores de adição ou alteração de objeto personalizado em uma lista inteligente do Campaign para objetos personalizados do Marketo, com etapas para adicionar o acionador e definir restrições.
title: Acionar alterações de objeto personalizado
exl-id: a2a3d82f-33ae-4191-b114-dbbf944a66c8
feature: Custom Objects
TQID: 'https://experienceleague.adobe.com/KjZuM-gPLIFa1umPF4pzN2OTak51i9I5TUcC7SacmZ8'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
subfeature_v2:
  - id: ea4e3ff5-e7b9-4b4c-a5a0-dc27cc3f4275
    internal-label: Custom objects
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '200'
ht-degree: 5%
---
# Acionar alterações de objeto personalizado {#trigger-off-custom-object-changes}

>[!NOTE]
>
>Este recurso está disponível somente:
>
>* Para uso somente com objetos personalizados do Marketo, não com objetos personalizados sincronizados por meio da integração [!DNL Salesforce] ou [!DNL Microsoft Dynamics] nativa
>
>* Como acionador, não como filtro
>
>Contate o [Suporte da Marketo](https://experienceleague.adobe.com/support/v2/?lang=pt-BR) para habilitar os Gatilhos de Alteração de Objeto Personalizado.

Em uma lista inteligente de campanha inteligente, é possível acionar uma ação de fluxo quando um objeto personalizado é adicionado a uma pessoa ou empresa. Você também pode criar uma lista inteligente que usa uma _alteração_ em um objeto personalizado como um disparador. Por exemplo, use-o para enviar um email quando um nome de curso for atualizado.

>[!NOTE]
>
>Uma entrada do log de atividades não é criada quando um registro de objeto personalizado é alterado.

1. No Marketo Engage, vá para **[!UICONTROL Atividades de marketing]**.

   ![](assets/trigger-off-custom-object-changes-1.png)

1. Crie ou abra uma Campanha inteligente existente e selecione a Lista inteligente.

   ![](assets/trigger-off-custom-object-changes-2.png)

1. Procure o acionador necessário e arraste-o até a tela.

   ![](assets/trigger-off-custom-object-changes-3.png)

1. Select o [!UICONTROL atributo do acionador].

   ![](assets/trigger-off-custom-object-changes-4.png)

1. Opcionalmente, defina uma restrição.

   ![](assets/trigger-off-custom-object-changes-5.png)

1. A alteração é salva automaticamente.

   ![](assets/trigger-off-custom-object-changes-6.png)

   >[!NOTE]
   >
   >* [Criar uma lista inteligente](/help/marketo/product-docs/core-marketo-concepts/smart-lists-and-static-lists/creating-a-smart-list/create-a-smart-list.md)
   >* [Noções básicas sobre objetos personalizados do Marketo](/help/marketo/product-docs/administration/marketo-custom-objects/understanding-marketo-custom-objects.md)
