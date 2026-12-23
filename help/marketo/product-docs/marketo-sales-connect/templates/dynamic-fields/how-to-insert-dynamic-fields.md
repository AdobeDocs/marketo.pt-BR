---
unique-page-id: 14352592
description: Saiba como inserir campos dinâmicos em modelos do Sales Connect. Adicione o nome, a empresa e outros campos de mesclagem no editor de modelo.
title: Como inserir campos dinâmicos
exl-id: e4989350-872d-47a1-84b0-210e631ae23a
feature: Marketo Sales Connect
TQID: 'https://experienceleague.adobe.com/WwKaorfXBu5Ah9wD6pXf5U4YzlpP9MoUMg-TtDzXDRo'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
  - id: ab9cc269-26ac-5c58-b645-e0736aefe9f3
    internal-label: Marketo Sales Connect
source-git-commit: f8f9d0bc881c93c43ff736d1e5434f67c5432a70
workflow-type: tm+mt
source-wordcount: '238'
ht-degree: 4%
---
# Como inserir campos dinâmicos {#how-to-insert-dynamic-fields}

Permitimos que você personalize seus modelos de email com atributos predefinidos como `{{first_name}}` ou `{{company}}`. Esses campos permitem personalizar emails para vários contatos sem inserir manualmente as informações de cada contato.

>[!TIP]
>
>Os campos &quot;first_name&quot;, &quot;last_name&quot;, &quot;name&quot; e &quot;company&quot; serão verificados no Sales Connect e no Salesforce. Se um desses campos estiver em branco para um contato no [aplicativo Web](https://toutapp.com/login), procuraremos em [!DNL Salesforce] um contato ou cliente potencial com um endereço de email correspondente e usaremos o valor desse registro. Em seguida, usamos as informações desse registro para preencher o campo.

## Inserir um campo dinâmico em um modelo {#insert-a-dynamic-field-into-a-template}

1. Em **[!UICONTROL Modelos e Campanhas]**, encontre o modelo que deseja editar e clique em **[!UICONTROL Editar Modelo]**.

1. Clique Em **[!UICONTROL Tout Campos Dinâmicos]**.

   >[!NOTE]
   >
   >Ao enviar por email contatos que existem no [!DNL Sales Connect], você pode usar os campos dinâmicos básicos. Eles extrairão diretamente do contato.

Se você estiver enviando emails para contatos existentes no [!DNL Salesforce], poderá aproveitar os campos dinâmicos do [!DNL Salesforce]. Todos eles começam com &quot;sfdc&quot;. Desde que você tenha uma conexão com [!DNL Salesforce], esses campos extrairão informações diretamente do cliente potencial ou contato em [!DNL Salesforce] para preencher as informações no modelo.

## Inserir Campos Dinâmicos em uma Linha de Assunto {#insert-dynamic-fields-in-a-subject-line}

Copie e cole os campos dinâmicos no campo de assunto do email, garantindo que sua formatação esteja correta.
