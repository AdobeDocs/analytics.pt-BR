---
title: Notas de versão atuais do Adobe Analytics
description: Visualizar as notas de versão atuais do Adobe Analytics
feature: Release Notes
exl-id: 97d16d5c-a8b3-48f3-8acb-96033cc691dc
TQID: 'https://experienceleague.adobe.com/yw30Yij2NBaeuWFqxD4-VH1Hysf8dxOpxHUwsFCYEw8'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
  - id: b3f03848-ae12-48b2-8aab-cad18567eb32
    internal-label: Metrics
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
  - id: eb9732ab-8232-4b21-bc4c-89de86dbe4d7
    internal-label: Integrations
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
  - id: a421fb65-2c82-457a-921c-28c46b697a39
    internal-label: Analytics basics
subfeature_v2:
  - id: d89ba969-e026-48bf-927e-e9df2f1e34f3
    internal-label: Release notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 63fd2c99dcb3dd4abc07c1a49ce7cae813c5d929
workflow-type: tm+mt
source-wordcount: '2173'
ht-degree: 23%
---
# Notas de versão atuais do Adobe Analytics (outubro a dezembro de 2026)

**Última atualização**: 16 de dezembro de 2026

Essas notas de versão abordam o período de outubro de 2026. As versões do Adobe Analytics operam em um [modelo de entrega contínua](releases.md) que permite uma abordagem mais escalável e em fases para a implantação de recursos. Dessa forma, essas notas de versão são atualizadas várias vezes por mês. Verifique-as regularmente.

## Novos recursos ou melhorias {#features}

| Recurso e descrição | [Início da implantação](releases.md) | [Disponibilidade geral](releases.md) |
| ----------- | ---------- | ---- |
| **Permissão somente leitura para o servidor MCP do Adobe Analytics**<br/> Os administradores agora podem conceder aos usuários acesso somente leitura ao servidor MCP do Adobe Analytics. O novo item de permissão [!UICONTROL Acesso Somente Leitura do MCP] dá aos usuários acesso a todas as ferramentas somente leitura, sem permitir que eles criem projetos, segmentos ou métricas calculadas.<p>O item de permissão existente [!UICONTROL Acesso ao MCP] foi renomeado para [!UICONTROL Acesso Completo ao MCP]. Os usuários com essa permissão mantêm acesso a todas as ferramentas, incluindo ferramentas que criam, alteram ou excluem componentes.</p><p>Para obter mais informações, consulte [Configurar permissões](https://developer.adobe.com/analytics-mcp/docs/guides/permissions) na documentação do servidor MCP do Adobe Analytics.</p> | | 6 de outubro de 2026 |
| **Tela de Jornada: Comparar porcentagens**<br/> Ao comparar uma jornada com um período anterior, você pode habilitar a nova opção [!UICONTROL Comparar porcentagens] para mostrar a alteração nos pontos percentuais para cada nó, seta e fallout. Isso é útil ao comparar taxas, como retenção entre nós ou fallout, pois a comparação permanece precisa mesmo quando o número de pessoas na jornada é diferente entre os intervalos de datas.<p>Para obter mais informações, consulte &quot;Comparar porcentagens&quot; em [Configurar uma visualização da tela de Jornada](/help/analyze/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings).</p> | | 19 de outubro de 2026 |
| **Rótulos de legenda concisos em visualizações**<br/> Agora é possível encurtar os rótulos de legenda de visualização, permitindo que você os diferencie rapidamente. A configuração [!UICONTROL Rótulos concisos] se concentra, de forma inteligente, nas informações que diferenciam um rótulo de outro, removendo métricas, segmentos, itens de dimensão ou nomes de intervalo de datas compartilhados por cada rótulo.<p>Sem rótulos concisos, cada rótulo de legenda repete os nomes compartilhados, o que pode resultar em rótulos longos cujas diferenças são visíveis apenas ao passar o mouse.</p><p>Por padrão, os rótulos concisos estão desativados e estão disponíveis para visualizações de área, barra, combinação, rosca, histograma, barra horizontal, linha e Venn, incluindo versões empilhadas.</p><p>Para obter mais informações, consulte [Rótulos concisos](/help/analyze/analysis-workspace/visualizations/freeform-analysis-visualizations.md#concise-labels).</p> | | 29 de outubro de 2026 |
| **Gerar automaticamente descrições de componentes e projetos** <br/>Agora você pode gerar automaticamente descrições de dimensões, métricas, métricas calculadas, segmentos e intervalos de datas. Isso ajuda os usuários do Workspace a entender quais componentes usar, especialmente em organizações com grandes bibliotecas de componentes. <p>Você pode gerar uma descrição para um único componente ou gerar descrições para muitos componentes ao mesmo tempo. Para obter mais informações, consulte [Gerar descrições automaticamente](/help/analyze/analysis-workspace/components/add-component-descriptions.md#automatically-generate-descriptions).</p><p>Você também pode gerar descrições para projetos Workspace quando [salvar um projeto](/help/analyze/analysis-workspace/build-workspace-project/save-projects.md) ou a partir de [Informações e configurações do projeto](/help/analyze/analysis-workspace/build-workspace-project/create-projects.md#project-info-settings).</p> | 29 de outubro de 2026 | 18 de novembro de 2026 |
| **Melhorias de dados de classificação nos relatórios do Data Warehouse**<br/> Os dados de classificação agora estão mais precisos nos relatórios do Data Warehouse. Com essas melhorias, você pode notar as seguintes diferenças nos relatórios do Data Warehouse:<ul><li>**Valores em branco nos quais você viu anteriormente valores de classificação**: quando um valor de classificação é excluído de um conjunto de classificações, o Data Warehouse agora mostra corretamente um em branco. Anteriormente, um valor de classificação excluído podia continuar aparecendo nos relatórios posteriores.</li><li>**Mais valores de classificação completos**: em alguns casos, o Data Warehouse mostrava anteriormente apenas um de vários valores de classificação diferentes. O Data Warehouse agora mostra cada valor.</li><li>**Os valores de classificação podem ser representados de forma diferente no Analysis Workspace (incomum)**: o Data Warehouse pode exibir todos os valores de classificação associados, enquanto o Analysis Workspace apresenta um único valor. Como resultado, os valores de classificação podem ocasionalmente diferir entre o Data Warehouse e o Analysis Workspace.</li></ul><p>Para obter mais informações, consulte [Dimensões de classificação no Data Warehouse](/help/export/data-warehouse/component-support.md#classifications).</p> | 14 de outubro de 2026 | Janeiro de 2027 |
| **Manuseio de espaços aprimorado em segmentos do Data Warehouse**<br/> Para se alinhar mais ao Analysis Workspace, o Data Warehouse agora retém espaços em valores de segmento. Isso inclui espaços no início, no meio ou no fim de um valor.<p>Antes, o Data Warehouse lidava com espaços da seguinte maneira:</p><ul><li>Os espaços no início e no fim de um valor de segmento foram removidos.</li><li>Os espaços entre palavras foram tratados como separadores para operadores &quot;contém&quot;, então cada palavra foi avaliada como um valor separado.</li><li>Valores que continham apenas espaços foram ignorados para operadores &quot;contains&quot;.</li></ul><p>Como resultado dessa alteração, alguns relatórios do Data Warehouse que usam segmentos podem retornar resultados diferentes. Se os segmentos usarem valores que incluem espaços, verifique se esses relatórios retornam os resultados esperados.</p><p>Para obter mais informações, consulte [Espaços em valores de segmento](/help/components/segmentation/seg-reference/seg-operators.md#spaces).</p> | | 4 de janeiro de 2027 |
| **Integração com o Adobe Brand Visibility**<br/> Conecte o Adobe Brand Visibility aos dados do Adobe Analytics de sua organização para que você possa medir como a descoberta orientada por IA se traduz em envolvimento real com o site e em resultados comerciais.<p>(Link para a documentação a seguir).</p> | | A definir <br/> (originalmente planejado para outubro de 2026) |
| **CX Enterprise Coworker: Analisar dados do Adobe Analytics no Chat do Colaborador** <br/>O Chat do Adobe CX Enterprise Coworker agora pode executar a análise avançada de dados que anteriormente só era possível no Analysis Workspace. O Bate-papo com colegas de trabalho acessa os dados dos seus conjuntos de relatórios do Adobe Analytics, permitindo que você explore esses dados e obtenha respostas para prompts em linguagem natural.<p>Para obter mais informações, consulte [Analisar dados com o Chat do Colaborador](https://experienceleague.adobe.com/pt-br/docs/coworker/content/chat/use-cases/data-insights/analytics-overview) na documentação do Adobe CX Enterprise Coworker.</p> | 2 de outubro de 2026 | 29 de outubro de 2026<p>(Planejado originalmente para 25 de setembro de 2026)</p> |
| **CX Enterprise Coworker: análise da causa de problemas para dados do Adobe Analytics**<br/> O Chat do Colaborador agora pode investigar por que uma métrica mudou em seus conjuntos de relatórios do Adobe Analytics, em vez de apenas relatar que mudou. Pergunte sobre uma alteração em uma métrica conhecida durante um período conhecido, como &quot;Por que a receita aumentou na terça-feira?&quot;, e o Bate-papo com colegas de trabalho exibe as dimensões e os segmentos que contribuíram para a alteração.<p>Para obter mais informações, consulte [Visão geral do desempenho empresarial](https://experienceleague.adobe.com/pt-br/docs/coworker/content/chat/use-cases/data-insights/business-performance/business-performance) na documentação do Adobe CX Enterprise Coworker.</p> | 13 de outubro de 2026 | 29 de outubro de 2026 |
| **CX Enterprise Coworker: Abrir visualizações no Analysis Workspace**<br/> Quando o Chat do Colaborador criar uma visualização com base nos dados do Adobe Analytics, você poderá abri-la em um novo projeto do Analysis Workspace para análise mais profunda e controle mais granular. <p>Para obter mais informações, consulte [Abrir uma visualização no Analysis Workspace](https://experienceleague.adobe.com/pt-br/docs/coworker/content/chat/use-cases/data-insights/analytics-chat#open-a-visualization-in-analysis-workspace) na documentação do Adobe CX Enterprise Coworker.</p> | 13 de outubro de 2026 | 29 de outubro de 2026 |
| **CX Enterprise Coworker: Migrar projetos para o Customer Journey Analytics**<br/> Agora você pode usar o Colaborador para migrar projetos do Adobe Analytics e seus componentes associados para o Customer Journey Analytics. O parceiro valida se as dimensões e métricas do seu projeto estão mapeadas para a visualização de dados do Customer Journey Analytics, ajuda a mapear qualquer uma que não esteja e recria o projeto no Customer Journey Analytics. Os usuários com a permissão [!UICONTROL Migração de componente] podem migrar projetos com o Colaborador, mesmo que não sejam administradores. <p>Anteriormente, só era possível migrar projetos na interface do usuário do Adobe Analytics ou com as APIs do Adobe Analytics 2.0.</p><p>Para obter mais informações, consulte [Migrar projetos do Adobe Analytics para o Customer Journey Analytics com Colaborador](https://experienceleague.adobe.com/pt-br/docs/coworker/content/chat/use-cases/data-insights/intelligent-implementation-and-administration/migrate-projects-aa-cja) na documentação do Adobe CX Enterprise Coworker.</p> | 26 de outubro de 2026 | 29 de outubro de 2026 |

### Correções no Adobe Analytics

<!--This is currently through Dec 11 @3:24pm-->

**Activity Map**: AN-510096, AN-503091, AN-496222, AN-493863, AN-494351
**Analysis Workspace**: AN-512027, AN-506723, AN-509075, AN-509084, AN-506166, AN-503554, AN-504059, AN-504714, AN-503131, AN-503120, AN-497754, AN-496202, AN-496176, AN-499785, AN-492837, AN-493675, AN-514215, AN-514246, AN-514354, AN-468343, AN-454991, AN-468242, AN-467910, AN-510057
**Classificações**: AN-512607, AN-506741, AN-508162, AN-507906, AN-507909, AN-508517, AN-506222, AN-500535, AN-504169, AN-504585, AN-503092, AN-502917, AN-501788, AN-501783, AN-503575, AN-503860, AN-503165, AN-500962, AN-498807, AN-496198, AN-495622, AN-495205, AN-495819, AN-495341, AN-499745, AN-496967, AN-490948, AN-493498, AN-498821, AN-498768, AN-498556, AN-510527, AN-509709, AN-506799, AN-512661, AN-498926, AN-496836, AN-467069, AN-466014, AN-493538, AN-406222, AN-349920, AN-510479, AN-514768, AN-504243, AN-512641, AN-514649, AN-496741, AN-406130
**Feeds de dados e Data Warehouse**: AN-518742, AN-512188, AN-509486, AN-506156, AN-507875, AN-508572, AN-503189, AN-504152, AN-504273, AN-494765, AN-511676, AN-514109, AN-510039, AN-517925, AN-514104, AN-514133, AN-435001, AN-438439, AN-441914, AN-512233, AN-504171, AN-502897, AN-503551
**Migração**: AN-504339, AN-505417
**Exportações**: AN-505906, AN-502102, AN-497063
**Report Builder**: AN-507040, AN-503623, AN-498671, AN-496203, AN-495591, AN-499565, AN-499494, AN-502100, AN-513348, AN-452887, AN-441864, AN-377504
**Relatórios**: AN-497784, AN-502251, AN-498998, AN-493268, AN-494748, AN-451383, AN-519210
**Conjuntos de relatórios**: AN-512625, AN-506697, AN-495181, AN-499750, AN-510645, AN-502121, AN-466966
**Relatórios agendados**: AN-512029, AN-498635, AN-494373, AN-493900
**Segmentação**: AN-501768, AN-504667, AN-510436, AN-510285, AN-513289, AN-458284, AN-463078
**Outros**: AN-511521, AN-508173, AN-508526, AN-510535, AN-504260, AN-502125, AN-501895, AN-504002, AN-498558, AN-497014, AN-495628, AN-499726, AN-499399, AN-510733

### Avisos importantes para administradores do Adobe Analytics {#admin}

| Aviso | Data de adição ou atualização | Descrição |
| --- | --- | --- |
| **Alteração futura nos dados de DMA em feeds de dados** | 15 de dezembro de 2026 | A Nielsen atualizou os termos de licenciamento para seus dados de Área de mercado designada (DMA), pois estão relacionados aos feeds de dados. A partir de **31 de março de 2027**, as colunas `geo_dma` e `m_geo_dma` dos feeds de dados serão preenchidas somente para organizações que tenham um contrato de licença diretamente com a Nielsen. Para todas as outras organizações, essas colunas permanecem nos feeds de dados para que as configurações de feed existentes continuem a funcionar, mas contêm uma cadeia de caracteres vazia (`""`) nos arquivos recém-entregues.<p>Essa alteração não afeta dados DMA no Analysis Workspace, Data Warehouse ou relatórios agendados. Os arquivos de feed de dados entregues antes de 31 de março de 2027 não são alterados.</p><p>Se sua organização depender dos dados DMA em feeds de dados, comece o processo de licenciamento do Nielsen bem antes de 31 de março de 2027 para evitar interrupções.</p><p>Para obter mais informações, incluindo como habilitar os dados DMA para sua organização depois de obter uma licença do Nielsen, consulte [dados DMA em feeds de dados](/help/export/analytics-data-feed/c-df-contents/dma-data.md).</p> |

### Avisos de fim da vida útil (EOL) {#eol}

| Fim da vida útil do produto ou recurso | Data de adição ou atualização | Descrição |
| --- | --- | --- |
| **Report Builder legado** | 18 de junho de 2025 | O suplemento herdado do Report Builder foi removido em junho de 2026. Todos os usuários devem começar a atualizar suas pastas de trabalho legadas para o [novo Report Builder](/help/analyze/report-builder/rb-overview.md). O novo Report Builder está disponível para clientes do Adobe Analytics e do Customer Journey Analytics. Ele tem [quase todos os recursos da versão anterior](/help/analyze/report-builder/convert-workbooks.md#unsupported), além de muitos novos recursos e melhorias convenientes para a interface. Para facilitar o processo de atualização, o novo Report Builder inclui um recurso fácil de conversão de pastas de trabalho. O novo Report Builder está disponível somente como complemento por meio da Microsoft Store. Muitas organizações exigem um processo de aprovação interna para que o complemento possa ser disponibilizado aos usuários. Reserve tempo para esse processo e comece a trabalhar com sua organização agora para garantir que tenha tempo suficiente para atualizar suas pastas de trabalho antes do fim da vida útil. |
| **API do Adobe Analytics (versão 1.4)** | 17 de julho de 2024 | Em **31 de agosto de 2026**, os seguintes serviços de API herdados do Analytics atingiram seu fim de vida útil e foram encerrados, e todas as integrações criadas usando esses serviços não funcionarão mais:<ul><li>API do Adobe Analytics (versão 1.4)</li><li>Autenticação WSSE do Adobe Analytics</li></ul><p>As integrações que usam a API do Adobe Analytics (versão 1.4) devem migrar para a [API 2.0 do Adobe Analytics](https://developer.adobe.com/analytics-apis/docs/2.0/), enquanto as integrações do WSSE devem migrar para um protocolo de autenticação baseado em OAuth no [Adobe Developer Console](https://developer.adobe.com/console).</p><p>Consulte as [Perguntas frequentes sobre o fim da vida útil da API do Adobe Analytics 1.4](https://developer.adobe.com/analytics-apis/docs/1.4/guides/eol/) para obter respostas a perguntas comuns e mais orientações.</p> |

## AppMeasurement

Para obter as atualizações mais recentes sobre as versões do AppMeasurement, consulte as [notas de versão do AppMeasurement](https://github.com/adobe/appmeasurement/releases).

## Recursos adiados

| Recurso e descrição | [Início da implantação](releases.md) | [Disponibilidade geral](releases.md) |
| -----------|-----------|-----------|
| **Serviços de mídia de streaming: compatibilidade com dados de programação** <br/>Agora é possível fazer upload de dados de programação de conteúdo ao vivo anterior de mídia de streaming para acompanhar o número de visualizadores de forma mais fácil e precisa.<p>Veja a seguir alguns exemplos de conteúdo ao vivo que são compatíveis com o upload de dados de programação:</p><ul><li>Plataformas FAST (TV com suporte a anúncios gratuitos)</li><li>Transmissões locais</li><li>Esportes ao vivo</li></ul><p>O upload de dados de programação permite acompanhar os dados de de número de visualizadores de programas individuais que foram executados durante o período designado no arquivo de upload. É possível até coletar dados do número de visualizadores para tópicos ou segmentos de programa específicos.</p><p>Esses recursos estão disponíveis independentemente de como você implementou a coleta de mídias de transmissão.</p><p>Anteriormente, era difícil vincular com precisão uma determinada sessão a programas específicos ao analisar o conteúdo ao vivo e não era possível vincular uma determinada sessão a tópicos ou segmentos de programa individuais.</p><p>Para obter mais informações, consulte [Carregar dados de agendamento para rastrear o conteúdo ao vivo](https://experienceleague.adobe.com/pt-br/docs/media-analytics/using/media-use-cases/track-schedule-data).</p> | 29 de outubro de 2025 | A ser determinado<p>(Planejado originalmente para 29 de outubro de 2025)</p> |


>[!MORELIKETHIS]
>
>* [Notas de versão anteriores para 2026](/help/release-notes/2026.md)
>* [Notas de versão do Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/releases/latest.html?lang=pt-BR)
>* [Notas de versão dos serviços de mídia de streaming](https://experienceleague.adobe.com/pt-br/docs/media-analytics/using/release-notes/release-notes)
>* As atualizações de versão mais recentes para [produtos Adobe CX Enterprise](https://business.adobe.com/br/products/adobe-experience-cloud-products.html)

