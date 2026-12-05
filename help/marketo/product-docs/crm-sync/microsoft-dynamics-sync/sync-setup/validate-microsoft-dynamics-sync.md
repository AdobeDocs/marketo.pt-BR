---
unique-page-id: 8783322
description: Saiba como executar a ferramenta Validar sincronização para verificar a configuração do Microsoft Dynamics e do Marketo. Verifique a lista de verificação de sete etapas em Admin antes de fazer a conexão final.
title: Validar a sincronização de [!DNL Microsoft Dynamics]
exl-id: 00297a8d-36c3-42f6-a9b8-4a8dd7c1f30d
feature: Microsoft Dynamics
TQID: 'https://experienceleague.adobe.com/np-8Y0EGZYlWX-hKe64kP-iEDVN4tDR-gmMdX4jmBdU'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
subfeature_v2:
  - id: d5c7388a-594e-4d15-9b39-98d6ce479e8b
    internal-label: Microsoft Dynamics
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '264'
ht-degree: 0%
---
# Validar a sincronização de [!DNL Microsoft Dynamics] {#validate-microsoft-dynamics-sync}

>[!CAUTION]
>
>Se a Autenticação Multifator (MFA) estiver habilitada para a Sincronização do [!DNL Dynamics], você deverá desabilitá-la para que o [!DNL Dynamics] seja sincronizado corretamente com o Marketo. Para obter mais informações, contate o [Suporte da Marketo](https://experienceleague.adobe.com/support/v2/?lang=pt-BR).

## Executar Validar sincronização no Marketo {#run-validate-sync-in-marketo}

É muito importante executar a ferramenta Validar Sincronização para garantir que a Sincronização do [!DNL Microsoft Dynamics] com o Marketo esteja configurada corretamente antes de fazer a conexão final entre elas. O processo gera uma lista de verificação de sete etapas de configuração que indicam onde existem problemas. A verificação de que eles foram feitos corretamente pode economizar muito tempo depois.

1. Clique na guia **[!UICONTROL Admin]** e depois no link **[!DNL Microsoft Dynamics]** na área de Integração.

   ![](assets/image2015-9-28-16-3a7-3a51.png)

1. Selecione **[!DNL Microsoft]**.

   ![](assets/image2015-9-28-16-3a10-3a47.png)

1. Clique na guia **[!UICONTROL Validar configuração de sincronização]**.

   ![](assets/image2015-9-28-16-3a11-3a45.png)

1. Insira seu nome de usuário, senha e URL (ID do cliente e segredo do cliente são opcionais). Clique em **[!UICONTROL Avançar]** quando terminar.

   ![](assets/four-1.png)

   >[!NOTE]
   >
   >Se você tiver sincronizado anteriormente, o **CRM** na árvore esquerda lerá **[!DNL Microsoft Dynamics]** e os dados no formulário acima poderão ser pré-preenchidos.

1. Se tudo estiver bem, a Sincronização de Validação gera uma lista de verificação cheia de marcas de seleção verdes ![—](assets/check.png).

   ![](assets/image2015-9-22-15-3a58-3a12.png)

1. Se você vir um ![—](assets/delete.png), essa etapa tem um problema. Consulte [Corrigir [!DNL Dynamics] Problemas de Sincronização de Validação](/help/marketo/product-docs/crm-sync/microsoft-dynamics-sync/sync-setup/validate-microsoft-dynamics-sync/fix-dynamics-validation-sync-issues.md) para identificar e corrigir o problema. Em seguida, execute novamente as etapas de validação de sincronização até que o resultado se pareça com a imagem acima.

   >[!CAUTION]
   >
   >No momento, não oferecemos suporte à atualização da sandbox para a sincronização [!DNL Marketo Dynamics]. Se precisar atualizar sua sandbox do CRM [!DNL Dynamics], uma nova sandbox da Marketo será necessária. Entre em contato com o Gerente de sucesso do cliente para obter mais detalhes.

>[!MORELIKETHIS]
>
>[Correção [!DNL Dynamics] Problemas de Sincronização de Validação](/help/marketo/product-docs/crm-sync/microsoft-dynamics-sync/sync-setup/validate-microsoft-dynamics-sync/fix-dynamics-validation-sync-issues.md)
