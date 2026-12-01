---
description: Saiba como o Surface Insights permite fazer perguntas em linguagem simples ao Colaborador sobre relatórios, análises, uso de ativos e integridade da capacidade de entrega do Marketo Engage.
title: Insights de superfície
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
source-git-commit: 93860bbe8ed1d8396c0d97692fe45609932cc060
workflow-type: tm+mt
source-wordcount: '1250'
ht-degree: 1%
---
# Insights de superfície {#surface-insights}

O Surface Insights permite que você faça perguntas sobre seus dados do Marketo Engage na linguagem diária por meio do Colaborador. Use-o para explorar relatórios e análises, investigar o uso de ativos e campanhas e resumir resultados sem criar manualmente um relatório ou pesquisar pelo Marketo.

>[!NOTE]
>
>O Surface Insights é somente leitura: analisa e resume dados, mas não altera clientes em potencial, programas, campanhas ou ativos. Os resultados são limitados aos espaços de trabalho que você pode acessar, e as atualizações de dados de relatórios diariamente.

## Antes de começar {#before-you-begin}

Verifique se:

- O Surface Insights está habilitado para sua assinatura do Marketo Engage.
- Você está conectado à assinatura do Marketo Engage que deseja consultar. O colega de trabalho deve ser capaz de verificar sua sessão.
- Você tem acesso aos espaços de trabalho cujos dados deseja analisar.

A disponibilidade e os recursos ativados podem variar de acordo com a assinatura. Se o Surface Insights ou um recurso específico estiver indisponível, entre em contato com o administrador do Marketo ou com o suporte da Adobe.

## Como acessar {#how-to-access}

1. Em **Minha Marketo**, selecione o bloco **CX Enterprise Coworker para Marketo Engage**.

1. No painel de bate-papo do Colaborador, faça sua pergunta em linguagem simples. Inclua um período relevante (por exemplo, &quot;últimos 90 dias&quot; ou &quot;1º trimestre de 2026&quot;).

1. Para invocar Insights de Superfície explicitamente, insira `/surface-insights`.

1. Revise a resposta, que pode incluir uma tabela ou gráfico. Faça uma pergunta complementar para restringir ou estender a análise (por exemplo, &quot;Agora mostrar apenas programas de webinário&quot; ou &quot;Detalhar por mês&quot;).

## O que você pode perguntar {#what-you-can-ask}

O Surface Insights inclui vários tipos de perguntas. Os recursos disponíveis para você dependem da sua assinatura.

### Relatórios e análises {#reporting-and-analytics}

Pergunte sobre desempenho e delivery de email, programas, canais, receita e banco de dados de clientes potenciais. Por exemplo:

- &quot;Os 10 principais emails por taxa de clique para abrir nos últimos 90 dias.&quot;
- &quot;Compare as taxas de sucesso entre canais este ano.&quot;
- &quot;Mostrar custo por sucesso para programas de webinário.&quot;
- &quot;Quais programas influenciaram mais o pipeline?&quot;
- &quot;Resumir meu banco de dados de clientes potenciais: comercializável vs. recusa vs. inválido.&quot;
- &quot;Novos leads mensais nos últimos 12 meses.&quot;

### Pesquisa de ativos e campanhas {#asset-and-campaign-search}

Pesquise onde campanhas inteligentes, campos, emails, landing pages, formulários e trechos são usados ou pergunte sobre o conteúdo. Esse recurso é habilitado separadamente para cada assinatura. Se as perguntas sobre ativos não funcionarem, pergunte ao administrador do Marketo ou ao suporte da Adobe se a pesquisa de ativos e campanhas está ativada.

Exemplo de perguntas:

- &quot;Quais campanhas inteligentes são acionadas no Formulário de Preenchimento &quot;Fale Conosco&quot;?&quot;
- &quot;Quais campanhas alteram o status do lead em seu fluxo?&quot;
- &quot;Onde é usada a Pontuação de lead de campo?&quot;
- &quot;Quais emails criamos esta semana?&quot;
- &quot;Quais landing pages ainda mencionam um domínio antigo?&quot;

### Perguntas personalizadas {#custom-questions}

Se um relatório preparado não se ajustar à sua pergunta, o Colaborador poderá criar uma análise a partir de seus dados. Cada análise é verificada antes de ser executada e os resultados vêm de consultas validadas somente leitura.

Por exemplo: &quot;Qual porcentagem de leads de webinários pagos no primeiro trimestre atingiu o MQL em 90 dias?&quot;

### Verificações de integridade da capacidade de entrega {#deliverability-health-checks}

Solicite uma verificação de integridade da capacidade de entrega para receber um veredicto sobre a integridade do envio recente. Os limites documentados são:

| Métrica | Limite de veredicto |
| --- | --- |
| Taxa de rejeição permanente | **Falha** em 2% ou mais |
| Taxa de reclamações de spam | **Falha** em 0,1% ou superior |
| Taxa de cancelamentos de assinatura | **Aviso** em 0,5% ou superior |
| Taxa de entrega | **Aviso** abaixo de 95% |

Por exemplo, pergunte: &quot;Execute uma verificação de integridade da capacidade de entrega nos últimos 30 dias&quot;.

## Obtenha respostas mais úteis {#get-more-useful-answers}

- **Especifique um período.** &quot;Últimos 30 dias&quot; ou &quot;Primeiro trimestre de 2026&quot; é mais claro do que &quot;recentemente&quot;.
- **Nomeie o item desejado.** Inclua o nome do email, programa, canal ou campanha quando souber.
- **Solicitar uma contagem quando os resultados forem extensos.** Por exemplo: &quot;Quantas campanhas de acionador ativas usam a Criação de Pessoa?&quot;
- **Usar nomes da interface do Marketo.** O colega de trabalho entende &quot;Pessoa&quot; e &quot;Líder&quot; nos nomes de campanha e de campos.
- **Verificar atualização de dados.** Os dados são atualizados diariamente, portanto, as atividades de hoje podem não aparecer ainda.
- **Restrinja as perguntas ao acesso ao seu espaço de trabalho.** Se não conseguir acessar cada espaço de trabalho ativo, pergunte sobre um espaço de trabalho que você pode acessar, em vez de solicitar um relatório de todos os espaços de trabalho.

## Acesso aos dados e limitações {#data-access-and-limitations}

### Acesso ao Workspace {#workspace-access}

Os resultados incluem apenas dados de espaços de trabalho que você pode acessar. Alguns relatórios cobrem todos os espaços de trabalho e estão disponíveis somente para usuários que podem acessar cada espaço de trabalho ativo. Se você não tiver acesso a todos os espaços de trabalho, faça uma pergunta mais específica que nomeie um espaço de trabalho que você pode acessar ou peça a um administrador para executar o relatório.

### Atualização e datas dos dados {#data-freshness-and-dates}

- Os resultados refletem a atualização diária mais recente; a atividade de hoje pode não aparecer ainda.
- Os filtros de data de criação são confiáveis. Os filtros de data atualizados podem ser imprecisos para alguns tipos de ativos, incluindo páginas de aterrissagem e trechos. Para perguntas como &quot;criado nesta semana&quot;, use um filtro de data de criação.
- As pesquisas de campanha não são filtradas por alterações recentes. Em vez disso, solicite campanhas criadas após uma data especificada.

### Pesquisa de conteúdo do ativo {#asset-content-search}

A pesquisa de texto dentro de ativos abrange o conteúdo da página inicial. Ele não pesquisa corpos de email ou assuntos e não encontra tokens de personalização. Para encontrar o uso de token, pergunte quais ativos usam um token específico.

Se o colaborador disser que os dados do ativo ainda não estão disponíveis, os dados do ativo da sua assinatura ainda poderão estar sendo carregados. Tente novamente mais tarde ou entre em contato com o Suporte da Adobe.

## Solução de problemas {#troubleshooting}

| O que você vê | O que fazer |
| --- | --- |
| O colaborador diz que as ferramentas de relatório estão desativadas neste ambiente. | O Surface Insights pode não estar habilitado para sua assinatura. Entre em contato com o administrador do Marketo ou com o Suporte da Adobe. |
| O colega de trabalho não pode verificar seu acesso à assinatura. | Saia do Marketo Engage, entre novamente e tente novamente. Se o problema continuar, entre em contato com o Suporte da Adobe. |
| &quot;Você não tem acesso ao espaço de trabalho &#39;X&#39;.&quot; | Pergunte sobre um espaço de trabalho que você pode acessar ou peça acesso ao administrador. |
| &quot;Este relatório ainda não está disponível com acesso com escopo de espaço de trabalho.&quot; | O relatório abrange todos os espaços de trabalho e requer acesso a cada espaço de trabalho ativo. Faça uma pergunta mais restrita ou peça a um administrador para executá-la. |
| &quot;Os dados solicitados não estão disponíveis&quot; ou &quot;O acesso aos dados solicitados é restrito.&quot; | Os dados podem não estar disponíveis para a sua assinatura. Tente um intervalo de tempo diferente ou entre em contato com o Suporte da Adobe. |
| &quot;Os dados de relatórios estão temporariamente indisponíveis.&quot; | Tente novamente em alguns minutos. |
| As perguntas do ativo retornam &quot;A pesquisa de ativos não está habilitada para esta assinatura&quot;. | Peça ao administrador ou ao Suporte da Adobe para ativar a Pesquisa de ativos e campanhas. |
| Resultados diferentes do que você espera. | Verifique o intervalo de datas e o espaço de trabalho, confirme se os dados foram atualizados e compare com o mesmo relatório no Marketo Engage. Se a diferença persistir, entre em contato com o Suporte da Adobe com sua pergunta e o tempo aproximado. |

## Exemplo de perguntas {#example-questions}

Use esses prompts como ponto de partida. Substitua datas e nomes por valores relevantes à sua assinatura do Marketo Engage.

### Desempenho e capacidade de entrega de email {#email-performance-and-deliverability}

- &quot;Mostre-me a integridade do email nos últimos 90 dias.&quot;
- &quot;Os 10 principais emails por taxa de clique para abrir nos últimos 90 dias.&quot;
- &quot;Execute uma verificação de integridade da capacidade de entrega nos últimos 30 dias.&quot;
- &quot;Mostrar taxas de rejeição e reclamação por domínio de recipient.&quot;
- &quot;Quantos clientes potenciais não se envolveram em 180 dias?&quot;

### Programas, canais e receita {#programs-channels-and-revenue}

- &quot;Quais programas adquiriram mais leads no ano passado?&quot;
- &quot;Compare as taxas de sucesso entre canais este ano.&quot;
- &quot;Mostrar custo por sucesso para programas de webinário.&quot;
- &quot;Quais programas influenciaram mais o pipeline?&quot;

### Banco de dados de clientes potenciais {#lead-database}

- &quot;Resumir meu banco de dados de clientes potenciais: comercializável vs. recusa vs. inválido.&quot;
- &quot;De onde vêm meus leads?&quot;
- &quot;Quais fontes têm as piores taxas de e-mail inválidas?&quot;
- &quot;Novos leads mensais nos últimos 12 meses.&quot;

### Governança de campanhas, campos e ativos {#campaign-field-and-asset-governance}

- &quot;Quais campanhas inteligentes são acionadas no Formulário de Preenchimento &quot;Fale Conosco&quot;?&quot;
- &quot;Quais campanhas alteram o status do lead em seu fluxo?&quot;
- &quot;Onde é usada a Pontuação de lead de campo?&quot;
- &quot;Quais emails criamos esta semana?&quot;
- &quot;Quais landing pages ainda mencionam um domínio antigo?&quot;
