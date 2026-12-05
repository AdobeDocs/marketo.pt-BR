---
unique-page-id: 1147108
description: Saiba como importar um programa para o Marketo. Traga um programa da biblioteca ou de outra instância.
title: Importar um programa
exl-id: 15e23e38-a24b-45b3-89a9-ffec85649f4a
feature: Programs
TQID: https://experienceleague.adobe.com/uQNr3WjiGA4EIjRwxQ4nZqXG6CxuMRQj2Hz5aGX6hb8
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: d65b4a73-87a3-4d56-b638-74e74d9939ce
    internal-label: Design Studio
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
subfeature_v2:
  - id: a1d50dda-6d94-4e16-8c30-5eb7181c4650
    internal-label: Segmentation
  - id: cdd4e0f6-e87e-453f-88ee-2ee54a7de272
    internal-label: Dynamic content
  - id: df8eb12b-4f82-491f-acbb-d74012ca5654
    internal-label: Snippets
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '570'
ht-degree: 2%
---
# Importar um programa {#import-a-program}

Um programa pode ser importado de uma assinatura do Marketo Engage para outra. Por exemplo, você pode criar um programa em uma sandbox e importá-lo para a sua assinatura em tempo real. Além disso, você pode importar um programa pré-criado da [Biblioteca de Programas da Marketo](/help/marketo/product-docs/core-marketo-concepts/programs/program-library/program-import-library-overview.md){target="_blank"}.

>[!CAUTION]
>
>
>* Ao importar um programa, os emails/Landing Pages que contêm trechos ou [conteúdo dinâmico](/help/marketo/product-docs/personalization/segmentation-and-snippets/segmentation/understanding-dynamic-content.md){target="_blank"} serão ignorados.
>
>* Programas que possuem Smart Lists contendo um acionador &quot;Objeto personalizado atualizado&quot; farão com que a importação falhe. Remova esse acionador de todas as Smart Lists antes de seguir as etapas descritas abaixo.

## Importando um programa {#importing-a-program}

1. Acesse **[!UICONTROL Atividades de marketing]**.

   ![](assets/import-a-program-1.png)

1. Clique no menu suspenso **[!UICONTROL Novo]** e selecione **[!UICONTROL Importar programa]**.

   ![](assets/import-a-program-2.png)

   >[!NOTE]
   >
   >* A Importação de programa só está disponível para usuários com as funções com a permissão Importar programa habilitada. Saiba mais sobre [gerenciamento de funções e permissões de usuário](/help/marketo/product-docs/administration/users-and-roles/managing-user-roles-and-permissions.md){target="_blank"}.
   >
   >* Para conectar uma conta de sandbox à sua assinatura ativa, contate o [Suporte da Marketo](https://experienceleague.adobe.com/support/v2/?lang=pt-BR){target="_blank"}.

1. Select uma **[!UICONTROL Assinatura]** do Marketo e um programa para importar. Clique em **[!UICONTROL Next]**.

   ![](assets/import-a-program-3.png)

1. Especifique uma **[!UICONTROL Pasta de campanha]** para o programa importado. Clique em **[!UICONTROL Next]**.

   ![](assets/import-a-program-4.png)

   >[!NOTE]
   >
   >Verifique se as regras **[!UICONTROL Usar conflito padrão]** estão selecionadas. As regras de conflito são necessárias ao importar programas para uma instância que tenha ativos com o mesmo nome.

1. Escolha os Detalhes do Conflito desejados e clique em **[!UICONTROL Avançar]**.

   ![](assets/import-a-program-5.png)

   >[!NOTE]
   >
   >Ao importar um programa que use Etapas de fluxo personalizadas ou regras de Smart List derivadas de um Serviço de Etapa de Fluxo para uma instância de destino em que haja mais de um provedor de serviços compatível, o usuário importador será solicitado a atribuir etapas ou regras ao provedor de serviços correto na instância de destino.

1. Visualize os detalhes e **[!UICONTROL Importe]** o programa.

   ![](assets/import-a-program-6.png)

Uma confirmação por email é enviada após a conclusão da importação.

>[!NOTE]
>
>Você precisará reagendar campanhas em lote importadas e ativar campanhas de acionador. O sistema desativa automaticamente os cronogramas da campanha e aciona campanhas no programa importado.

## Impacto no Assets externo durante as importações de programa {#impact-on-external-assets-during-program-imports}

Os programas usam ativos externos, como modelos de email, modelos de landing page, imagens, formulários, tokens e tags de programa. Você pode configurar como os modelos de página de aterrissagem e as tags de programa são tratados, e o Marketo gerencia o restante automaticamente.

**Modelos de email/página de aterrissagem:** modelos de email/página de aterrissagem são importados para o Design Studio. Você pode usar as regras de conflito para configurar o comportamento quando existir um modelo com o mesmo nome. Usando a regra padrão, um número será anexado a um modelo se existir um com o mesmo nome. Por exemplo, se você já tiver um modelo chamado &quot;Modelo padrão&quot;, o novo será chamado de &quot;Modelo padrão - 1&quot;.

**Landing Pages/Forms:** Se existir um formulário ou uma Landing Page com o mesmo nome no Design Studio, eles ainda serão importados, mas com um número anexado ao seu nome (por exemplo: Landing Page - 1).

**Imagens:** imagens usadas pelas Páginas de Aterrissagem são importadas para o estúdio de design, a menos que exista uma com o mesmo nome.

**Tokens:** os tokens localizados fora de um programa serão convertidos em tokens locais durante o processo de importação.

>[!CAUTION]
>
>Meus tokens de tipo de imagem não são compatíveis com importações de programas. Se um programa com o tipo de imagem dos meus tokens for importado, _não_ tokens serão exibidos.

**Marcas de programa:** Você pode usar regras de conflito para controlar como as marcas de programa que não existem na conta de destino serão tratadas. Usar a regra padrão criará as tags do programa ou você poderá optar por ignorá-las.
