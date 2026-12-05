---
unique-page-id: 11377395
description: Adicione domínios de marca extras para várias marcas em uma instância, de modo que cada uma tenha seus próprios links de rastreamento com marca.
title: Adicionar um novo domínio de marca
exl-id: df6e5afe-dbb0-4fbe-bf06-79d92a91b986
feature: Email Setup
TQID: 'https://experienceleague.adobe.com/sPW8Gy4nhaxQ3kx7VPMaPG1ZrmE8ZnAN65qas0Idwqw'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
subfeature_v2:
  - id: a03c57fb-0705-4a0d-b463-bbc931d4cefa
    internal-label: Email setup
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '693'
ht-degree: 15%
---
# Adicionar um novo domínio de marca {#add-an-additional-branding-domain}

Adicione outro domínio de marca ao executar várias marcas em uma única instância do Marketo e quiser que cada uma tenha seus próprios links de rastreamento de marca.

>[!PREREQUISITES]
>
>Você deve [substituir o link de rastreamento genérico](/help/marketo/product-docs/administration/email-setup/add-multiple-branding-domains/edit-your-default-branding-domain.md){target="_blank"} por um domínio com marca antes de adicionar outros domínios com marca.

1. Em Meu Marketo, clique em **[!UICONTROL Administrador]**.

   ![](assets/add-an-additional-branding-domain-1.png)

1. Clique em **[!UICONTROL Email]**.

   ![](assets/add-an-additional-branding-domain-2.png)

1. Clique em **[!UICONTROL Adicionar]** para adicionar outro domínio de marca.

   ![](assets/add-an-additional-branding-domain-3.png){width="600"}

1. Insira o nome do novo domínio de marca, selecione _Tornar Domínio Primário_ e/ou _Gerar Certificado SSL_ (ambos opcionais) e clique em **[!UICONTROL Salvar]**.

   ![](assets/add-an-additional-branding-domain-4.png)

>[!NOTE]
>
>* _Tornar Domínio Primário_: Transforme este domínio em seu domínio primário. Todos os emails existentes não enviados que estiverem definidos como &quot;Padrão&quot; e todos os emails recém-criados serão padronizados para o domínio primário. Você pode [substituir isto por email](/help/marketo/product-docs/administration/email-setup/add-multiple-branding-domains/overwrite-primary-domain-for-emails.md){target="_blank"}.
>
>* _Gerar Certificado SSL_: você pode criar uma SSL (Secure Sockets Layer) com a criação do domínio. O primeiro domínio de rastreamento iniciará uma configuração única da infraestrutura que pode levar algumas horas. Você será notificado após a conclusão e poderá configurar o primeiro domínio. Para adicionar SSL aos seus domínios existentes, contate o [Suporte da Marketo](https://experienceleague.adobe.com/support/v2/?lang=pt-BR){target="_blank"}.

## Editar SSLs para domínios existentes

Siga estas etapas para habilitar o SSL nos domínios existentes.

1. Na área _[!UICONTROL Administrador]_, selecione **[!UICONTROL Email]**.

1. Na guia _[!UICONTROL Domínio]_, selecione a linha de domínio e clique em **[!UICONTROL Adicionar SSL]**.

   ![Administrador - Email - Domínio - Adicionar SSL](./assets/admin-email-branding-domain-add-ssl.png){width="600"}

1. Na caixa de diálogo, clique em **[!UICONTROL Confirmar]**.

   ![Adicionar SSL - Confirmar](./assets/generate-ssl-cert-confirm.png){width="400"}

## Mensagens de erro {#error-messages}

<table><thead>
  <tr>
    <th>Erro</th>
    <th>Detalhes</th>
  </tr></thead>
<tbody>
<tr>
    <td><i>O domínio já existe.</i></td>
    <td>Já existe um domínio com o mesmo nome.</td>
  </tr>
  <tr>
    <td><i>O domínio não está mapeado para o domínio padrão.</i></td>
    <td>O domínio personalizado não está mapeado corretamente para o domínio padrão. Verifique as configurações de mapeamento de domínio e certifique-se de que a configuração DNS aponte para o domínio padrão correto.</td>
  </tr>
  <tr>
    <td><i>Não foi possível emitir certificados SSL devido a registros CAA sem suporte. Solicite que a equipe de TI atualize seus registros de CAA.</i></td>
    <td>Os registros CAA não estão atualizados. Para aqueles que usam certificados SSL gerenciados pela Marketo Engage, os registros CAA precisam ser atualizados para certificados recomendados pelo fornecedor da Marketo. Entre em contato com o departamento de TI para atualizar os registros de CAA. Consulte <a href="https://nation.marketo.com/t5/product-blogs/changes-to-marketo-engage-secured-domains-platform/ba-p/329305#M2246">esta página</a> para obter detalhes adicionais.</td>
  </tr>
  <tr>
    <td><i>O certificado SSL já foi emitido.</i></td>
    <td>Já existe um certificado SSL para este domínio personalizado. Nenhuma ação adicional é necessária, a menos que o certificado tenha expirado ou precise ser reemitido.</td>
  </tr>
  <tr>
    <td><i>O domínio padrão não foi encontrado. Entre em contato com o Suporte para obter assistência.</i></td>
    <td>Ocorreu um problema ao tentar localizar o domínio padrão. Entre em contato com o suporte para obter uma investigação.</td>
  </tr>
  <tr>
    <td><i>Erro inesperado encontrado ao criar um domínio. Entre em contato com o Suporte para obter assistência.</i></td>
    <td>Ocorreu um erro inesperado. Colete logs e detalhes de erros e encaminhe o problema para o <a href="https://experienceleague.adobe.com/support/v2/?lang=pt-BR" target="_blank">Suporte da Marketo</a>.</td>
  </tr>
</tbody></table>

## Itens a Observar {#things-to-note}

* **Mapeamento de DNS para o domínio para o Marketo Engage**: antes de adicionar domínios na interface do usuário, você deve [mapear CNAMEs para um domínio fornecido pela Marketo](https://experienceleague.adobe.com/pt-br/docs/marketo/using/getting-started/initial-setup/setup-steps#customize-your-landing-page-urls-with-a-cname){target="_blank"}.

* **SSLs personalizados**: se você precisar de um SSL personalizado, envie um [Tíquete de suporte](https://experienceleague.adobe.com/support/v2/?lang=pt-BR){target="_blank"}. Não use a caixa de seleção de autoatendimento para criação de SSL.

* **SSLs pré-existentes**: ao adicionar um domínio, o sistema verifica se há SSLs pré-existentes, que podem ter sido criados manualmente anteriormente. Se encontrar essa validação, crie seu domínio sem selecionar a criação de SSL e contate o [Suporte](https://experienceleague.adobe.com/support/v2/?lang=pt-BR){target="_blank"} para conectá-los.

* **Exclusão de domínios**: a exclusão automática de um domínio **não** exclui o certificado SSL. Essa proteção evita erros de usuário que resultam na ausência de certificados SSL em um site. Se você deseja remover os certificados SSL, [contate o Suporte](https://experienceleague.adobe.com/support/v2/?lang=pt-BR){target="_blank"}.

* Se o domínio adicionado estiver listado como qualquer coisa diferente de CNAME, a capacidade de adicionar mais domínios de rastreamento de marca será bloqueada. Será necessário editar qualquer domínio existente e garantir que ele seja um registro CNAME e não, por exemplo, um registro A. O botão Adicionar verifica dinamicamente apenas CNAMEs.

>[!MORELIKETHIS]
>
>[Editar Seu Domínio De Identidade Visual Padrão](/help/marketo/product-docs/administration/email-setup/add-multiple-branding-domains/edit-your-default-branding-domain.md){target="_blank"}
