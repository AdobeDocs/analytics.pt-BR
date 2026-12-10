---
title: Remoção de bot no Adobe Analytics
description: Como remover bots no Adobe Analytics
feature: Bot Removal
role: Admin
exl-id: 6d4b1925-4496-4017-85f8-82bda9e92ff3
TQID: 'https://experienceleague.adobe.com/oAChv7R7BAOTvI4mKpkHsYLyaxhXSxXDWq4R8ma1n-M'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
subfeature_v2:
  - id: b0a1f9d5-5795-42a3-a6d0-bd0e2748fd06
    internal-label: Components
  - id: ef60b66e-5984-4336-ba72-6d978b1b6f87
    internal-label: Report suites
  - id: ec140990-1570-4311-94d4-2d6b38511bbe
    internal-label: Bot removal
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 49d506c48f136a15587f0576edf7bd4032034722
workflow-type: tm+mt
source-wordcount: '1083'
ht-degree: 35%
---
# Remoção de bot no Adobe Analytics

O Adobe Analytics fornece várias opções para remover o tráfego de bot dos relatórios:

## Usar regras de bot

Os métodos padrão e personalizados de filtragem de bots são compatíveis em **[!UICONTROL Analytics]** > **[!UICONTROL Administração]** > **[!UICONTROL Conjuntos de relatórios]** > **[!UICONTROL Editar configurações]** > **[!UICONTROL Geral]** > **[!UICONTROL Regras de bot]**:

| Tipo de regra | Descrição |
|--- |--- |
| Regras de bot IAB padrão | Selecionar **[!UICONTROL Habilitar regras de filtragem de bots IAB]** usa a Lista internacional de spiders e bots (International Advertising Bureau&#39;s) da [IAB](https://www.iab.com/) para remover o tráfego de bot. A maioria dos clientes seleciona essa opção, no mínimo. |
| Regras de bot personalizadas | Você pode definir e adicionar regras de bot personalizadas com base em agentes de usuário, endereços IP ou intervalos IP. |

Para obter mais detalhes, consulte [Entender e configurar regras de bot](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-rules.md).

## Usar a pontuação de bot do Edge Network {#edge-bot-score}

Se você enviar dados para a Adobe Analytics por meio do Adobe Experience Platform Edge Network, também poderá usar a [detecção de bot da sequência de dados](https://experienceleague.adobe.com/pt-br/docs/experience-platform/datastreams/bot-detection). A detecção de bot da sequência de dados adiciona uma pontuação de bot de `0` até `1` a cada evento, em que `0` significa que o evento não é considerado tráfego de bot. Dependendo da configuração da sequência de dados, a pontuação pode incluir valores decimais que refletem a confiança na Edge Network de que um evento vem de um bot.

Os dados do Analytics enviados pela Edge Network passam por ambos os sistemas: a detecção de bot da sequência de dados adiciona a pontuação do bot e o Analytics aplica as [regras de bot](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-rules.md) do conjunto de relatórios. As regras de bot do Analytics não usam a pontuação de bot, portanto, a pontuação não remove nenhum dado do relatório por conta própria. Como as regras de bot do Analytics já removem as ocorrências correspondentes, a pontuação do bot é mais útil para o tráfego que essas regras não capturam, como eventos sinalizados pela detecção baseada em sinal ou pelas regras de detecção de bot da sequência de dados. Para usar a pontuação de bot no seu relatório:

1. Crie uma [regra de processamento](/help/admin/tools/manage-rs/edit-settings/general/processing-rules/pr-overview.md) que copie a variável de dados de contexto `a.x.botdetection.score` para uma eVar. A pontuação chega como esta variável de dados de contexto porque `botDetection.score` não é um dos [campos XDM que o Analytics mapeia automaticamente](/help/implement/aep-edge/xdm-var-mapping.md).
1. Nas [configurações](/help/admin/tools/manage-rs/edit-settings/conversion-var-admin/conversion-var-admin.md) do eVar, defina **[!UICONTROL Expirar após]** como **[!UICONTROL Acerto]** para que cada pontuação se aplique somente ao evento do qual foi originada.
1. [Crie um segmento](/help/components/segmentation/segmentation-workflow/seg-build.md) que exclua os valores de pontuação de bot considerados para o tráfego de bot. Aplique o segmento aos seus projetos do Analysis Workspace ou use-o em um [conjunto de relatórios virtuais](/help/components/vrs/vrs-about.md) para remover esse tráfego de todos os relatórios.

>[!TIP]
>
>Os valores de eVar são texto, portanto, os segmentos não podem comparar as pontuações de bot numericamente. Em vez disso, use operadores de texto, como **[!UICONTROL igual]** `1` ou **[!UICONTROL começa com]** `0.9`.

Para relatar também o nome do bot ou regra correspondente, mapeie `a.x.botdetection.name` para um segundo eVar.

## Usar uma combinação de ferramentas da Adobe

Além disso, como os bots estão se modificando rapidamente, a Adobe oferece vários outros recursos avançados que, quando combinados de forma adequada e regular, podem ajudar a remover esses inimigos da qualidade dos dados. Esses recursos são: Serviço de ID do visitante, segmentação, Data Warehouse, atributos do cliente e conjuntos de relatórios virtuais. Esta é uma visão geral de como você pode usar essas ferramentas.

### Etapa 1: transmita a ECID de seus visitantes para uma nova ID declarada {#step-1-pass-your-visitors-experience-cloud-id-into-a-new-declared-id}

Para iniciar, crie uma nova ID declarada no [Serviço principal de pessoas](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=pt-BR). Transmita a ECID do visitante para esta nova ID declarada, o que pode ser feito de forma rápida e fácil com [tags na Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/id-service/overview.html?lang=pt-BR). Vamos usar o nome &quot;ECID&quot; para a ID declarada.

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-cust-attr-setup.png)

Veja como essa ID pode ser capturada por meio do elemento de dados. Preencha corretamente a ID da organização IMS no elemento de dados.

`return Visitor.getInstance("REPLACE_WITH_YOUR_ECORG_ID@AdobeOrg").getExperienceCloudVisitorID();`

Depois que este elemento de dados for configurado, siga [estas instruções](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/id-service/overview.html?lang=pt-BR) para transmitir IDs declaradas para a ferramenta ECID usando tags na Adobe Experience Platform.

### Etapa 2: usar segmentação para identificar bots

Agora que a ECID do visitante foi transmitida para uma ID declarada, você pode usar a [segmentação na Analysis Workspace](/help/analyze/analysis-workspace/components/segments/t-freeform-project-segment.md) para identificar os visitantes que atuam como bots. Os bots são frequentemente definidos pelo seu comportamento: visitas de acesso único, agentes de usuário incomuns, informações desconhecidas do dispositivo/navegador, nenhum referenciador, novos visitantes, páginas de aterrissagem incomuns etc. Use os poderes de detalhamento e segmentação do Workspace para identificar os bots que escaparam da filtragem IAB e as regras de bot do conjunto de relatórios. Por exemplo, esta é uma captura de tela de um segmento que você pode usar:

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-filter-seg1.png)

### Etapa 3: exportar tudo [!DNL ECIDs] do segmento pelo Data Warehouse {#step-3-export-all-experience-cloud-ids-from-the-segment-via-data-warehouse}

Agora que você identificou os bots usando segmentos, a próxima etapa é usar o Data Warehouse para extrair todas as ECIDs associadas a esse segmento. Esta captura de tela mostra como você deve configurar a solicitação do [Data Warehouse](/help/export/data-warehouse/data-warehouse.md):

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-dwh-3.png)

Lembre-se de usar a [!UICONTROL ID de visitante da Experience Cloud] como dimensão e aplicar o segmento &quot;Bots&quot;.

### Etapa 4: transmitir essa lista para a Adobe como um atributo do cliente

Quando o relatório do Data Warehouse chegar, você terá uma lista de ECIDs que precisam ser filtradas dos dados históricos. Copie e cole esses ECIDs em um arquivo .CSV em branco com apenas duas colunas, ECID e Sinalizador de bot.

* **ECID**: verifique se este cabeçalho de coluna corresponde ao nome que você deu à nova ID declarada acima.
* **Sinalizador de bot**: adicione &quot;Sinalizador de bot&quot; como uma dimensão de esquema de atributo do cliente.

Use esse arquivo .CSV como seu arquivo de importação do atributo do Cliente e assine os conjuntos de relatórios no atributo do Cliente, conforme descrito nesta [publicação do blog](https://blog.adobe.com/en/publish/2016/10/20/link-digital-behavior-customers).

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-csv-4.png)

### Etapa 5: criar um segmento que aproveite o novo atributo do cliente

Assim que o conjunto de dados for processado e integrado ao Analysis Workspace, crie mais um segmento que aproveita a nova dimensão de atributo de cliente &quot;Sinalizador de bot&quot; e um container [!UICONTROL Excluir]:

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-filter-seg2.png)

### Etapa 6: usar esse segmento como filtro do conjunto de relatórios virtual

Finalmente, crie um [Conjunto de relatórios virtuais](/help/components/vrs/vrs-about.md) que usa esse segmento para filtrar os bots identificados:

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-vrs.png)

Esse conjunto de relatórios virtuais recém-segmentado resultará em um conjunto de dados mais limpo, com os bots identificados removidos.

### Etapa 7: repita as etapas 2, 3 e 4 regularmente

Defina pelo menos um lembrete mensal para identificar e filtrar novos bots, talvez antes da análise programada regularmente.

>[!MORELIKETHIS]
>
>* [Bloqueio de bot melhor (Parte 1): Noções básicas](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-1-the-basics/ba-p/715839?profile.language=pt)
>* [Bloqueio de bot melhor (Parte 2): Identificando bots e utilizando CIDR](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-2-identifying-bots-and-leveraging-cidr/ba-p/722132?profile.language=pt)
>* [Melhor Bloqueio De Bots (Parte 3): O Controlador De Ocorrências](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-3-the-hit-governor/ba-p/727051?profile.language=pt)

