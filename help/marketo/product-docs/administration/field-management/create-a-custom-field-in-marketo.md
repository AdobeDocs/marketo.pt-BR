---
unique-page-id: 2360287
description: Etapas para criar um novo campo personalizado no Marketo Engage para armazenar e capturar dados para pessoas ou empresas.
title: Criar um campo personalizado no Marketo
exl-id: 6face1d7-6a4e-412b-9708-6aa7e43e8c11
feature: Field Management
TQID: 'https://experienceleague.adobe.com/xdG07VzIcNYcqCsR3wfXHTGE07nsLYAvbM8QZZJf0oo'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
subfeature_v2:
  - id: f5e85a9b-a883-40d0-8759-f3651efb32e9
    internal-label: Field management
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '201'
ht-degree: 5%
---
# Criar um campo personalizado no Marketo {#create-a-custom-field-in-marketo}

Saiba como criar um campo personalizado no Marketo Engage para armazenar e capturar dados.

1. Em Meu Marketo, clique em **[!UICONTROL Administrador]**.

   ![](assets/create-a-custom-field-in-marketo-1.png)

1. Clique em **[!UICONTROL Gerenciamento de campos]**.

   ![](assets/create-a-custom-field-in-marketo-2.png)

   >[!TIP]
   >
   >Se quiser que os campos sejam mantidos em sincronia com o CRM, crie-os no CRM e eles serão criados automaticamente no Marketo.

1. Clique em **[!UICONTROL Novo Campo Personalizado]**.

   ![](assets/create-a-custom-field-in-marketo-3.png)

1. Escolha o _[!UICONTROL Objeto]_.

   ![](assets/create-a-custom-field-in-marketo-4.png)

   >[!NOTE]
   >
   >Embora você não possa selecionar o objeto _Empresa_ sozinho, é possível solicitá-lo entrando em contato com o [Suporte da Marketo](https://experienceleague.adobe.com/support/v2/?lang=pt-BR){target="_blank"}.

1. Escolha o campo _[!UICONTROL Tipo]_. Isso mudará como ele é renderizado em Smart Lists e formulários no Marketo.

   >[!TIP]
   >
   >Confira o [Glossário de Tipos de Campos Personalizados](/help/marketo/product-docs/administration/field-management/custom-field-type-glossary.md){target="_blank"}.

   ![](assets/create-a-custom-field-in-marketo-5.png)

1. Insira o _[!UICONTROL Nome]_ como deseja que apareça na Marketo (o _[!UICONTROL Nome da API]_ é gerado automaticamente). Escolha com cuidado, pois não é possível renomeá-lo após salvar. Clique em **[!UICONTROL Criar]** quando terminar.

>[!CAUTION]
>
>Nomes de campos não podem começar com os seguintes caracteres: **. &amp; +[]**

![](assets/create-a-custom-field-in-marketo-6.png)

>[!NOTE]
>
>O nome da API é usado pela API do SOAP e outros processos de back-end.

Agora você pode usar esse campo personalizado em formulários, etapas de fluxo e Smart Lists.
