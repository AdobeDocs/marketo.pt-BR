---
description: Saiba como a migração do AWS afeta sua assinatura do Marketo Engage, incluindo o agendamento, os impactos esperados no serviço e as etapas de preparação recomendadas.
title: Migração do AWS
feature: Getting Started
exl-id: a4bb6c23-ec63-43ec-9fbe-b1cb3928f233
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: 7bfc0dc0-0151-5cd6-9a7c-88bf3d0d493c
    internal-label: Getting Started
source-git-commit: 3d6924894c5de2b13e55051eb7cb8a7544304e8a
workflow-type: tm+mt
source-wordcount: '1459'
ht-degree: 5%
---
# Migração do AWS {#aws-migration}

Nos próximos meses, todas as assinaturas do Marketo Engage estarão sendo migradas de um data center privado para a nuvem pública da AWS para melhorar a confiabilidade, a escalabilidade e a velocidade.

Você receberá um email e uma notificação no aplicativo aproximadamente 30 dias antes da [migração](#identify). Use este guia para se preparar.

## Ações recomendadas {#actions}

Durante a janela de migração, todos os serviços da Marketo Engage ficarão indisponíveis. Recomendamos seguir as etapas a seguir para atenuar qualquer impacto em sua empresa.

* **Evite criar ou atualizar clientes potenciais/pessoas** ou executar processos que modificam registros de Pessoa.

* **Não acionar processos de acompanhamento**, pois todas as campanhas agendadas serão pausadas.

* **Desabilite temporariamente todas as integrações** que enviam ou recebem dados para ou da Marketo Engage.

* **Evite executar** importações ou exportações de dados ou qualquer campanha principal de geração de leads/pessoas.

* **Revise e atualize as incluis na lista de permissões de IP** para logon, acesso à API, envio de email, rastreamento Web e integrações (como sincronização de CRM e Webhooks).

* **Adicione novos endereços IP** e mantenha seus IPs atuais como estão. Consulte a [tabela abaixo](#ip-addresses) para obter os endereços IP a serem adicionados.

## Impactos esperados do serviço {#impacts}

Os impactos abaixo não exigem nenhuma ação da sua parte.

* **As integrações de CRM e os serviços do LaunchPoint** serão desabilitados, mas serão retomados automaticamente depois.
* **As páginas de aterrissagem, os formulários e a coleção de dados** não estarão disponíveis e uma mensagem de manutenção será exibida (veja abaixo).

  ![Mensagem que seus clientes veem quando acessam suas Páginas de Aterrissagem da Marketo Engage durante o tempo de inatividade](assets/maintenance-in-progress.png)

>[!IMPORTANT]
>
>Se você usa [formulários externos](/help/marketo/product-docs/demand-generation/forms/form-actions/embed-a-form-on-your-website.md){target="_blank"} e deseja evitar a perda de dados de envio de formulário coletados enquanto o Marketo Engage não estiver disponível durante a janela de migração, contate o [Suporte da Adobe](https://experienceleague.adobe.com/pt-br/support){target="_blank"} **com pelo menos dois dias úteis** de antecedência e forneça a ID do Formulário e a Munchkin ID da sua assinatura.

## Identificar o data center/pod {#identify}

Antes de revisar o agendamento abaixo, [saiba como identificar](/help/marketo/getting-started/things-to-know/system-status-notifications.md#identify){target="_blank"} em qual data center e pod/servidor sua assinatura está localizada.

## Cronograma {#schedule}

Novas datas e informações de data center/pod são adicionadas ou alteradas periodicamente, portanto, monitore essa programação para obter atualizações. Não há opção de recusar ou solicitar que sua migração seja movida para uma data diferente.

Se, por algum motivo, uma migração não for bem-sucedida, você será notificado, e a Adobe a reagendará.

+++Cronograma de 2026

### Julho de 2026 {#july-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Data</th>
   <th style="width:25%">Data Center/Pod</th>
   <th style="width:25%">Hora</th>
   <th style="width:25%">Status</th>
  </tr>
  <tr>
   <td>8 de julho de 2026</td>
   <td>AB69<br>
   AB64</td>
   <td>17:00 PDT<br>
   18:00 PDT</td>
   <td>Concluído<br>
   Concluído</td>
  </tr>
  <tr>
   <td>9 de julho de 2026</td>
   <td>AB70</td>
   <td>17:00 PDT</td>
   <td>Concluído</td>
  </tr>
  <tr>
   <td>11 de julho de 2026</td>
   <td>AB46</td>
   <td>10h PDT (horário do Pacífico)</td>
   <td>Concluído</td>
  </tr>
  <tr>
   <td>13 de julho de 2026</td>
   <td>NLD101</td>
   <td>10h PDT (horário do Pacífico)</td>
   <td>Concluído</td>
  </tr>
  <tr>
   <td>15 de julho de 2026</td>
   <td>NLD102<br>
   NLD104</td>
   <td>10h PDT (horário do Pacífico)<br>
   11:00 PDT</td>
   <td>Concluído<br>
   Concluído</td>
  </tr>
  <tr>
   <td>17 de julho de 2026</td>
   <td>NLD103<br>
   NLD105</td>
   <td>10h PDT (horário do Pacífico)<br>
   11:00 PDT</td>
   <td>Concluído<br>
   Concluído</td>
  </tr>
  <tr>
   <td>21 de julho de 2026</td>
   <td>AB54</td>
   <td>17:00 PDT</td>
   <td>Concluído</td>
  </tr>
  <tr>
   <td>23 de julho de 2026</td>
   <td>AB48</td>
   <td>17:00 PDT</td>
   <td>Concluído</td>
  </tr>
  <tr>
   <td>31 de julho de 2026</td>
   <td>AB43</td>
   <td>15h PDT</td>
   <td>Concluído</td>
  </tr>
  </tbody>
</table>

### Agosto de 2026 {#aug-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Data</th>
   <th style="width:25%">Data Center/Pod</th>
   <th style="width:25%">Hora</th>
   <th style="width:25%">Status</th>
  </tr>
  <tr>
   <td>12 de agosto de 2026</td>
   <td>AB61<br>
   AB17</td>
   <td>15h PDT<br>
   16:00 PDT</td>
   <td>Concluído<br>
   Concluído</td>
  </tr>
  <tr>
  <td>13 de agosto de 2026</td>
   <td>AB68</td>
   <td>16:00 PDT</td>
   <td>Concluído</td>
  </tr>
  <tr>
   <td>20 de agosto de 2026</td>
   <td>AB42</td>
   <td>17:00 PDT</td>
   <td>Concluído</td>
  </tr>
  <tr>
   <td>26 de agosto de 2026</td>
   <td><i>AB40</i><br>
   AB50</td>
   <td>PDT</i><br> às 17h<i>
   18:00 PDT</td>
   <td><i>Adiado (data a ser definida)</i><br>
   Concluído</td>
  </tr>
  <tr>
   <td>28 de agosto de 2026</td>
   <td><i>AB53</i><br>
   AB56</td>
   <td>PDT</i><br> às 15h<i>
   16:00 PDT</td>
   <td><i>Adiado (data a ser definida)</i><br>
   Concluído</td>
  </tr>
  </tbody>
</table>

### Setembro de 2026 {#sep-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Data</th>
   <th style="width:25%">Data Center/Pod</th>
   <th style="width:25%">Hora</th>
   <th style="width:25%">Status</th>
  </tr>
  <tr>
   <td>8 de setembro de 2026</td>
   <td>AB01<br>
   AB02</td>
   <td>17:00 PDT<br>
   18:00 PDT</td>
   <td>Concluído<br>
   Concluído</td>
  </tr>
  <tr>
   <td>10 de setembro de 2026</td>
   <td>AB03</td>
   <td>17:00 PDT</td>
   <td>Concluído</td>
  </tr>
  <tr>
   <td>15 de setembro de 2026</td>
   <td>AB05</td>
   <td>17:00 PDT</td>
   <td>Concluído</td>
  </tr>
  <tr>
   <td>17 de setembro de 2026</td>
   <td>AB07</td>
   <td>17:00 PDT</td>
   <td>Concluído</td>
  </tr>
  <tr>
   <td>22 de setembro de 2026</td>
   <td>AB09</td>
   <td>17:00 PDT</td>
   <td>Concluído</td>
  </tr>
  <tr>
   <td>25 de setembro de 2026</td>
   <td><i>AB10</i><br>
   AB11</td>
   <td>PDT</i><br> às 16h<i>
   17:00 PDT</td>
   <td><i>Adiado (data a ser definida)</i><br>
   Concluído</td>
  </tr>
  <tr>
   <td>29 de setembro de 2026</td>
   <td><i>AB14</i></td>
   <td><i>18:00 PDT</i></td>
   <td><i>Adiado (data a ser definida)</i></td>
  </tr>
  </tbody>
</table>

### Outubro de 2026 {#oct-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Data</th>
   <th style="width:25%">Data Center/Pod</th>
   <th style="width:25%">Hora</th>
   <th style="width:25%">Status</th>
  </tr>
  <tr>
   <td>1 de outubro de 2026</td>
   <td>AB16</td>
   <td>18:00 PDT</td>
   <td>Concluído</td>
  </tr>
  <tr>
   <td>9 de outubro de 2026</td>
   <td>AB19<br>
   AB22</td>
   <td>16:00 PDT<br>
   17:00 PDT</td>
   <td>Concluído<br>
   Concluído</td>
  </tr>
  <tr>
   <td>16 de outubro de 2026</td>
   <td>AB23</td>
   <td>16:00 PDT</td>
   <td>Concluído</td>
  </tr>
   <tr>
   <td>21 de outubro de 2026</td>
   <td>AB38</td>
   <td>17:00 PDT</td>
   <td>Concluído</td>
  </tr>
  <tr>
   <td>22 de outubro de 2026</td>
   <td>AB51<br>
   AB52</td>
   <td>17:00 PDT<br>
   18:00 PDT</td>
   <td>Concluído<br>
   Concluído</td>
  </tr>
  <tr>
   <td>28 de outubro de 2026</td>
   <td>AB15<br>
   AB25</td>
   <td>17:00 PDT<br>
   18:00 PDT</td>
   <td>Concluído<br>
   Concluído</td>
  </tr>
  </tbody>
</table>

### Novembro de 2026 {#nov-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Data</th>
   <th style="width:25%">Data Center/Pod</th>
   <th style="width:25%">Hora</th>
   <th style="width:25%">Status</th>
  </tr>
  <tr>
   <td>6 de novembro de 2026</td>
   <td>AB18</td>
   <td>16:00 PST</td>
   <td>Concluído</td>
  </tr>
  <tr>
   <td>18 de novembro de 2026</td>
   <td><i>SJ14</i></td>
   <td><i>17:00 PST</i></td>
   <td><i>Adiado (data a ser definida)</i></td>
  </tr>
  <tr>
   <td>20 de novembro de 2026</td>
   <td>AB44<br>
   SJ38</td>
   <td>17:00 PST<br>
   18h00 PST</td>
   <td>Concluído<br>
   Concluído</td>
  </tr>
  </tbody>
</table>

+++

<table>
 <tbody>
  <tr>
   <th style="width:25%">Data</th>
   <th style="width:25%">Data Center/Pod</th>
   <th style="width:25%">Hora</th>
   <th style="width:25%">Status</th>
  </tr>
  <tr>
   <td>14 de janeiro de 2027</td>
   <td>SJ01<br>
   ABQ</td>
   <td>16:00 PST<br>
   17:00 PST</td>
   <td>No cronograma<br>
   No prazo</td>
  </tr>
  <tr>
   <td>20 de janeiro de 2027</td>
   <td>AB04<br>
   SJ19</td>
   <td>16:00 PST<br>
   17:00 PST</td>
   <td>No cronograma<br>
   No prazo</td>
  </tr>
  <tr>
   <td>22 de janeiro de 2027</td>
   <td>SJ27<br>
   AB21</td>
   <td>16:00 PST<br>
   17:00 PST</td>
   <td>No cronograma<br>
   No prazo</td>
  </tr>
  <tr>
   <td>27 de janeiro de 2027</td>
   <td>SJ03<br>
   AB12</td>
   <td>16:00 PST<br>
   17:00 PST</td>
   <td>No cronograma<br>
   No prazo</td>
  </tr>
  <tr>
   <td>29 de janeiro de 2027</td>
   <td>SJ39<br>
   SJ29</td>
   <td>16:00 PST<br>
   17:00 PST</td>
   <td>No cronograma<br>
   No prazo</td>
  </tr>
  </tbody>
</table>

## Endereços IP a serem adicionados {#ip-addresses}

Se sua organização usar um incluo na lista de permissões IP, firewall, lista de controle de acesso, grupo de segurança ou qualquer outro servidor ou serviço de terceiros configurado para aceitar conexões da Marketo Engage, trabalhe com seu departamento de TI para adicionar os endereços IP listados na tabela abaixo para seu data center.

<table>
<tbody>
<tr>
  <th style="width:25%">Centro de dados</th>
  <th style="width:75%">Endereços IP</th>
</tr>
<tr>
  <td>AB</td>
  <td>54.160.246.246<br>
  54.237.141.197<br>
  52.20.211.99</td>
</tr>
<tr>
  <td>NLD</td>
  <td>34.247.24.245<br>
18.200.201.81<br>
54.220.138.65</td>
</tr>
<tr>
  <td>SJ</td>
  <td>54.212.167.17<br>
35.165.244.220<br>
44.235.171.179</td>
</tr>
</tbody>
</table>

## Atualizações e suporte {#support}

Para obter as informações mais recentes, salve esta página como favorita.

Para obter atualizações de status, você pode [inscrever-se para recebê-las](https://experienceleague.adobe.com/pt-br/docs/marketo/using/getting-started/things-to-know/system-status-notifications){target="_blank"} no início e na conclusão da migração. Você também pode visitar [status.adobe.com](https://status.adobe.com/pt-br/){target="_blank"} durante a janela de migração.

Em caso de dúvidas, entre em contato com o Suporte da Adobe pelo Portal de suporte da Admin Console ou [Experience League](https://experienceleague.adobe.com/pt-br/support){target="_blank"}.

## Perguntas frequentes {#faq}

**Onde os dados são armazenados?**

Todos os dados de usuários do Marketo são armazenados no Amazon Web Services (AWS). A Marketo migrou sua infraestrutura de data centers físicos próprios para a plataforma de nuvem corporativa da AWS.

**Onde especificamente são armazenados os dados pessoais?**

Os dados pessoais são armazenados no Amazon Aurora, o serviço de banco de dados relacional totalmente gerenciado da AWS. A Aurora replica dados de seis maneiras em três zonas de disponibilidade separadas na região da AWS para proteger os dados pessoais contra falhas de hardware, degradação do armazenamento e eventos localizados de infraestrutura.

**Quem é o proprietário do ambiente de armazenamento?**

A infraestrutura de armazenamento pertence e é operada pela Amazon Web Services (AWS). A Adobe (Marketo) opera como cliente da AWS sob um modelo de responsabilidade compartilhada: a AWS é responsável pela segurança e disponibilidade da infraestrutura subjacente, enquanto a Adobe é responsável pela segurança dos dados e aplicativos em execução nela.

**Quais são os detalhes completos sobre produção, locais de backup/DR e tecnologia de armazenamento?**

O Marketo usa o Amazon Aurora, um mecanismo de banco de dados relacional nativo em nuvem totalmente gerenciado pela AWS, como sua tecnologia de banco de dados principal. A Aurora dissocia o computador e o armazenamento, replicando automaticamente os dados de seis maneiras em três zonas de disponibilidade na região de produção e exigindo um quorum de quatro cópias para confirmar qualquer operação de gravação.

O Aurora também executa backups automáticos contínuos no Amazon S3 em tempo real, permitindo a recuperação point-in-time (PITR) a qualquer segundo dentro da janela de retenção configurada.

No momento, a implantação do Marketo Aurora opera em uma única região da AWS, sem replicação entre regiões. Os dados de produção permanecem dentro da infraestrutura regional designada, e a recuperação de desastres é fornecida por meio da redundância de armazenamento de dados de vários AZ e backups contínuos do Aurora, em vez de failover geográfico para uma região secundária. Isso pode ser avaliado ainda mais à medida que a infraestrutura AWS da Marketo amadurece.

**Como as cancelamentos de assinatura são tratados durante o tempo de inatividade?**

As cancelamentos de assinatura padrão e de lista (de clientes de email) ainda são recebidos e serão processados logo após a migração.

**Há alguma alternativa para pausar campanhas?**

Sim. Se quiser impedir que as pessoas avancem, mas não quiser perder os dados recebidos, considere estas opções:

* Adicionar uma etapa de escolha: em vez de desabilitar a campanha, deixe-a ativa, mas adicione uma [etapa do fluxo de espera](https://experienceleague.adobe.com/pt-br/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/wait/wait-overview){target="_blank"} ou uma etapa imediata de &quot;Não fazer nada&quot; bem na parte superior do fluxo. Defina uma [regra de Escolha](https://experienceleague.adobe.com/pt-br/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/use-add-choice-in-a-flow-step){target="_blank"} que direcione seus usuários para esse estado pausado e atualize as regras de Escolha quando estiver pronto.
* Remover do Fluxo: se as pessoas já tiverem entrado na campanha, mas você precisar interromper o progresso, use a ação [Remover do Fluxo](https://experienceleague.adobe.com/pt-br/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/remove-from-flow){target="_blank"} para retirá-las sem desabilitar permanentemente o acionador da campanha.
* Alternativa em lote: considere converter Campanhas de acionador em Campanhas em lote se não precisar de encaminhamento ou respostas instantâneas e se quiser apenas processar pessoas durante a noite ou em intervalos programados.
