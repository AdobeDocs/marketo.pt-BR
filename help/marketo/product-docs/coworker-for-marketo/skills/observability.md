---
description: Saiba como a habilidade de observabilidade do colaborador responde a perguntas simples sobre listas, pessoas, emails, campanhas e atividade de sincronização de CRM no Marketo Engage.
title: Capacidade de observação
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
source-git-commit: 0785c266cefb455e6ae0d78426837de97bd552fc
workflow-type: tm+mt
source-wordcount: '1160'
ht-degree: 0%
---
# Capacidade de observação {#observability}

Faça perguntas em linguagem simples para entender a atividade no seu ambiente do Marketo Engage, por exemplo, o que mudou o campo de uma pessoa, por que uma campanha agiu ou não, como alguém ingressou em uma lista, se um email foi entregue ou o que está programado para ser executado.

## Sobre a habilidade de observabilidade {#about-the-observability-skill}

A habilidade de observabilidade está disponível no painel de bate-papo do Colaborador em uma página do Marketo. Ele seleciona uma fórmula de habilidade correspondente e executa essa fórmula uma vez. A fórmula lê os dados do Marketo por meio de `marketo-mcp` ferramentas, lida com paginação e contagem e retorna um resultado compacto para o agente explicar.

As respostas identificam as causas do registro da atividade, por exemplo, uma campanha, uma fonte como uma importação, API, sincronização de CRM ou formulário, um usuário do Marketo ou um motivo registrado. A habilidade não chuta. Em **Como é respondido**, cada resposta mostra a etapa da habilidade, o comando e as chamadas de ferramenta usadas.

## Itens a serem observados {#things-to-note}

- **Somente leitura:** A habilidade lê e explica dados; ela não altera os dados do Marketo.
- **Histórico de atividades:** o Marketo retém a atividade por aproximadamente 90 dias. Alterações mais antigas podem não estar visíveis; a resposta observa isso quando a janela de tempo é importante.
- **Fuso horário:** os horários em respostas estão em UTC. O painel de chat pode exibi-los no fuso horário local.
- **Tempo de resposta:** a maioria das respostas leva alguns segundos do tempo da ferramenta. As adições e remoções de lista por semana podem levar cerca de 20 segundos.

## O que você pode investigar {#what-you-can-investigate}

| Área | Perguntas que você pode fazer | Exemplo do resultado |
| --- | --- | --- |
| **Listas** | Se uma lista estática existe, listas criadas durante um período, detalhes da lista e contagem de membros, quem está em uma lista, adições e remoções ao longo do tempo e como as pessoas foram adicionadas. | Uma contagem de membros, uma tabela de adições/remoções semanais ou adições agrupadas por campanha, importação e API. |
| **Pessoas** | Quem ou o que alterou um campo; por que uma pontuação mudou; como uma pessoa foi criada ou adicionada a uma lista; status de cancelamento de inscrição e email inválido; se um preenchimento de formulário foi processado; e quem excluiu as pessoas. | A campanha e a ação de fluxo que alterou um campo, com o tempo e a origem. |
| **Emails** | Se um email foi enviado a uma pessoa, entregue ou rejeitado; por que ele foi rejeitado; e por que ele foi enviado mais de uma vez. | Detalhes da entrega ou rejeição e, quando disponível, o motivo da rejeição registrada. |
| **Campanhas** | Por que uma campanha agiu ou ignorou uma pessoa; qual acionador foi disparado; regras de campanha e critérios não atendidos; a última etapa do fluxo alcançada; quanto tempo a campanha levou para agir; o que acontece após uma etapa de espera; e execuções programadas. | Por que uma pessoa correspondeu a um acionador, mas não executou novamente, como uma regra de qualificação. |
| **Sincronização do CRM** | Se a integração do Salesforce ainda está criando pessoas e quando a pessoa mais recente chegou. | Se uma pessoa foi criada, quando a mais recente chegou, e os resultados agrupados pelo Lead Source. |
| **Importações, API e integrações** | Falhas de webhook durante uma janela de tempo, incluindo erros e campanhas relacionadas. | Falhas agrupadas por erro e campanha ou confirmação de que nenhuma falha foi encontrada no período solicitado. |

## Como usar {#how-to-use}

1. No Marketo Engage, clique no ícone **Colaborador** para acessar o painel de chat do Colaborador.

   ![](assets/observability-1.png)

1. Faça uma pergunta em linguagem simples. Inclua a pessoa, a campanha, a lista ou o nome ou ID do email exato quando possível.

1. Revise a resposta e seus detalhes de **Como ela é respondida** para ver a etapa da habilidade, o comando e as chamadas de ferramenta.

1. Acompanhe se precisar de mais detalhes. As respostas podem oferecer informações relacionadas, como as etapas de fluxo de uma campanha.

>[!TIP]
>
>Os prompts marcados **(Abrir a lista primeiro)** usam a lista aberta ao lado do chat. Abra a lista relevante antes de perguntar.

## Exemplo de prompts {#example-prompts}

Substitua o texto entre colchetes por seus próprios valores. Use nomes exatos, IDs, campos e janelas de tempo sempre que possível.

### Listas {#lists}

- Existe uma lista estática chamada &quot;[nome da lista]&quot;?
- Quais listas estáticas foram criadas em [mês]?
- Abra a lista [ID da lista] no Marketo.
- Mostre-me esta lista. **(Abra a lista primeiro.)**
- Quantas pessoas estão nessa lista? **(Abra a lista primeiro.)**
- Quem está nessa lista? **(Abra a lista primeiro.)**
- Por semana, quem foi adicionado ou removido desta lista desde [data]? **(Abra a lista primeiro.)**
- Como as pessoas entraram nessa lista: quais campanhas, importações ou chamadas de API as adicionaram? **(Abra a lista primeiro.)**

### Pessoas {#people}

- Quem alterou o [campo] para [endereço de email] e qual foi a origem?
- Por que a pontuação de lead do [endereço de email] aumentou em [número]?
- Qual sistema alterou pela última vez o [campo] para o [endereço de email]: uma sincronização do CRM, uma importação, um formulário ou a API?
- Como o [endereço de email] foi criado: por um formulário, uma importação, a API ou uma sincronização do CRM?
- Por que [endereço de email] foi adicionado à lista [nome da lista]?
- A inscrição da pessoa [ID da pessoa] foi cancelada ou o endereço de email está marcado como inválido?
- O preenchimento do formulário do [endereço de email] foi processado? Que campanha ele acionou?
- Quem deletou pessoas nos últimos 90 dias, e quando?

### Emails {#emails}

- O email &quot;[nome de email]&quot; foi enviado à pessoa [ID de pessoa] e foi entregue ou foi rejeitado?
- Por que a pessoa [ID da pessoa] recebeu o email &quot;[nome de email]&quot; [número] vezes em [data]?
- Por que o email &quot;[nome de email]&quot; para a pessoa [ID de pessoa] foi rejeitado?

>[!TIP]
>
>Se o nome do email usar o formato `Program.Email` do Marketo, talvez seja necessário tentar novamente usando o próprio nome ou ID do email, ou pedir que você escolha entre os emails correspondentes. Fornecer a ID de email antecipadamente pode evitar essa ambiguidade.

### Campanhas {#campaigns}

- Por que o &quot;[nome da campanha]&quot; agiu no [endereço de email]? Qual gatilho acionou?
- Por que o &quot;[nome da campanha]&quot; não agiu em [endereço de email] quando [ação] pela segunda vez?
- Por que o [email A] se qualificou para o &quot;[nome de campanha]&quot;, mas o [email B] não?
- Quais são as regras para &quot;[nome da campanha]&quot; e quais [endereço de email] não atende?
- Por que &quot;[nome da campanha]&quot; ignorou [endereço de email] pela segunda vez? Era a regra de qualificação ou os limites de comunicação?
- Qual etapa do &quot;[nome da campanha]&quot; fez o último [endereço de email] alcançar e quando?
- Por quanto tempo depois que [endereço de email] preencheu o formulário, o &quot;[nome da campanha]&quot; agiu sobre eles?
- A próxima etapa para o [endereço de email] em &quot;[nome da campanha]&quot; é uma espera e quando deve terminar?
- Todas as campanhas em lote programadas para hoje foram executadas?
- Quais campanhas estão programadas para serem executadas nos próximos 7 dias?

### Sincronização, importações e integrações do CRM {#crm-sync-imports-and-integrations}

- Nossa integração com o Salesforce ainda está criando novas pessoas? Quando chegou a última?
- Quais webhooks falharam nas últimas [horas], com quais erros e em quais campanhas?

## Obtenha respostas melhores {#get-better-answers}

- **Nomeie a pessoa e a campanha.** Use o endereço de email ou a ID da pessoa e o nome exato da campanha. Isso ajuda a pergunta a funcionar em um novo chat de qualquer página.
- **Especifique o campo ou a janela de tempo.** Por exemplo, pergunte sobre `Lead Status`, &quot;desde 7 de agosto&quot; ou &quot;os últimos 90 dias&quot;.
- **Solicitar a causa.** Perguntas como &quot;por que&quot; e &quot;qual sistema&quot; ajudam a identificar a fonte registrada na atividade.
- **Acompanhar os detalhes oferecidos.** Se a resposta oferecer informações relacionadas, como etapas de fluxo da campanha, peça.
- **Verificar anotações de &quot;Alterações após&quot;.** Algumas respostas são alteradas após uma data conhecida, como quando uma etapa de espera termina.
