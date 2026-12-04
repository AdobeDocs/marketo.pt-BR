---
unique-page-id: 11381156
description: Saiba mais sobre a correspondência entre lead e conta e como o Marketo corresponde leads a contas nomeadas em tempo quase real. Resolver correspondências fracas e acionar novos leads.
title: Correspondência entre leads e contas
exl-id: 676ae500-7691-492d-abec-0cac708216b7
feature: Target Account Management
TQID: https://experienceleague.adobe.com/UOnC6liEOBDJ7IbaKhf5lYjNfZgKJEXAYqaHrYLGErc
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: ea90ebee-5c84-42d9-8b21-006bdabc95a3
    internal-label: Reporting
subfeature_v2:
  - id: fd4ca7b1-bd80-47f4-ad1a-846912e45cc5
    internal-label: Target Account Management
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '509'
ht-degree: 1%
---
# Correspondência entre leads e contas {#lead-to-account-matching}

Corresponder leads certos a contas nomeadas certas usando a correspondência entre lead e conta da Marketo.

>[!NOTE]
>
>**Correspondência entre lead e conta** é um recurso interno do [!UICONTROL Gerenciamento de conta de destino] do Marketo. Ele usa lógica difusa para corresponder leads automaticamente às contas nomeadas certas em tempo quase real. Essas contas nomeadas podem ser contas CRM ou empresas Marketo.

## Visão geral {#overview}

A Vinculação entre lead e conta Marketo segue um processo de quatro etapas:

**Etapa 1 -** Nosso processo de correspondência começa usando as principais informações nos registros de clientes em potencial, como:

* Domínio de email (por exemplo, acme.com)
* Nome da empresa inferido do endereço IP
* Nome da empresa — pode ser o nome da conta do CRM ou o atributo do nome da empresa do cliente potencial (por exemplo, veio do preenchimento do formulário)

**Etapa 2 -** Normalizamos os nomes de empresas encontrados com base em vários atributos de clientes potenciais (por exemplo, Acme Inc. e Acme Corp são normalizados automaticamente para Acme). Essa etapa garante que tenhamos uma única representação da conta nomeada na Marketo e possamos ver todos os leads em uma única conta nomeada.

**Etapa 3 -** Particionamos clientes em potencial correspondentes em dois compartimentos: Correspondência Forte e Correspondência Fraca.

* Clientes potenciais com correspondência fraca aparecem nas contas nomeadas que podem ser resolvidos manualmente.

**Etapa 4 -** Apresentamos uma lista de empresas propostas com correspondência forte e fraca. Quando uma conta nomeada é criada com base em uma das empresas propostas, criamos regras de correspondência para associar automaticamente novos leads (por exemplo, lead preenchido em um formulário) seguindo para as contas nomeadas certas. Dessa forma, você pode se preocupar menos com leads correspondentes e mais com a obtenção de receita!

Como a correspondência entre lead e conta do Marketo é um recurso interno do [!UICONTROL Gerenciamento de conta de destino] do Marketo, a correspondência de leads com contas ocorre em tempo quase real (por exemplo, no momento em que um lead preenche um formulário do Marketo, associamos o lead à conta nomeada correta). Esse evento pode ser usado para acionar alertas e notificar os proprietários da conta sobre os novos leads que entram de suas contas nomeadas.

>[!NOTE]
>
>Se você usar LeanData no Salesforce para fazer a correspondência entre lead e conta, a Marketo terá uma integração que sincronizará essas correspondências com a sua instância do Marketo. Para habilitar esse recurso, contate o [Suporte da Marketo](https://experienceleague.adobe.com/support/v2/?lang=pt-BR). Saiba como configurar o LeanData abaixo.

## Utilização de LeanData para correspondência entre lead e conta {#using-leandata-for-lead-to-account-matching}

Depois que o [Suporte da Marketo](https://experienceleague.adobe.com/support/v2/?lang=pt-BR) tiver habilitado o LeanData para sua conta, siga as etapas abaixo para configurá-lo.

1. No Salesforce, clique em **[!UICONTROL Início da Instalação]** na navegação à esquerda.

1. Ainda na navegação à esquerda, em Administração, clique em **[!UICONTROL Usuários]** e depois em **[!UICONTROL Perfis]**.

1. Localize e selecione o perfil **Marketo Sync**.

1. Role para baixo até a seção Segurança de nível de campo e localize o objeto de cliente potencial. Select **[!UICONTROL Exibir]**.

1. Para o nome do campo &quot;Conta com Correspondência do Relatório&quot;, verifique se a caixa de seleção na coluna **[!UICONTROL Acesso de Leitura]** está marcada.

1. No Marketo, vá para a seção **[!UICONTROL Administrador]**.

   ![](assets/lead-to-account-matching-1.png)

1. **[!UICONTROL Gerenciamento de Campos]** do Select.

   ![](assets/lead-to-account-matching-2.png)

1. Confirme se o campo está lá pesquisando &quot;[!UICONTROL Conta Correspondente do Relatório].&quot;

   ![](assets/lead-to-account-matching-3.png)

>[!MORELIKETHIS]
>
>[Descobrir Contas](/help/marketo/product-docs/target-account-management/target/named-accounts/discover-accounts.md)
