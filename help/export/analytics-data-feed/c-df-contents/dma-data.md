---
title: Dados de DMA em feeds de dados
description: Saiba mais sobre a próxima alteração nos dados do Nielsen DMA em feeds de dados e como continuar recebendo dados DMA se sua organização tiver uma licença do Nielsen.
feature: Data Feeds
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b8734a57-d5fb-44a8-8ee1-65225cecaeae
    internal-label: Data configuration and collection
subfeature_v2:
  - id: ede9f3ba-4ee4-4497-9d8e-e9da5848bda0
    internal-label: Data feeds
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: b7bde4b2df8a34316d8c55ed2a42f8c3fdbeec89
workflow-type: tm+mt
source-wordcount: '442'
ht-degree: 1%
---
# Dados de DMA em feeds de dados

A Nielsen atualizou os termos de licenciamento para seus dados de Área de mercado designada (DMA), pois estão relacionados aos feeds de dados. A partir de **31 de março de 2027**, os dados DMA de nível de evento em feeds de dados serão preenchidos somente se a organização tiver um contrato de licença diretamente com a Nielsen. Essa alteração pode afetar seus processos de negócios.

>[!IMPORTANT]
>
>As alterações nos pipelines de dados existentes podem exigir planejamento. Avalie todas as dependências downstream de dados de DMA e, se necessário, conclua o processo de licenciamento com a Nielsen antes de 31 de março de 2027 para evitar interrupções. Consulte [Continuar recebendo dados DMA em feeds de dados](#keep-receiving-dma-data).

## O que está mudando {#changing}

A partir de 31 de março de 2027, as seguintes colunas do feed de dados serão preenchidas somente para organizações que tenham um contrato de licenciamento direto com a Nielsen:

* `geo_dma`
* `m_geo_dma`

Para organizações sem um contrato de licenciamento direto, essas colunas permanecem nos feeds de dados para que as configurações e os esquemas de feed existentes continuem a funcionar. No entanto, em arquivos de feed de dados recém-entregues, essas colunas contêm uma cadeia de caracteres vazia (`""`) em vez de um valor DMA.

## O que não está mudando {#not-changing}

* **Dados DMA no Analysis Workspace, Data Warehouse e relatórios agendados:** os dados DMA nessas ferramentas não são afetados. Não é necessário licenciamento adicional com o Nielsen para continuar usando-o.
* **Arquivos de feed de dados entregues anteriormente:** os arquivos de feed de dados entregues antes de 31 de março de 2027 continuam a incluir valores DMA. Os arquivos não são alterados após a entrega.

## Continuar recebendo dados de DMA nos feeds de dados {#keep-receiving-dma-data}

Conclua as etapas a seguir para determinar se sua organização precisa dos dados de DMA em feeds de dados e, em caso afirmativo, para continuar recebendo-os após 31 de março de 2027.

### Etapa 1: Determinar se você usa dados DMA

Revise como sua organização usa feeds de dados e determine se algum processo ou consulta downstream depende das colunas `geo_dma` ou `m_geo_dma`.

* Se você depende dos dados DMA, continue para [Etapa 2](#obtain-license).
* Se você não precisar de dados DMA, verifique se o feed de dados funciona corretamente quando essas colunas estiverem vazias.

### Etapa 2: obter uma licença do Nielsen {#obtain-license}

Para discutir os dados de DMA de licenciamento do seu caso de uso, entre em contato com o representante da Nielsen ou envie um email para [nielsendma@nielsen.com](mailto:nielsendma@nielsen.com).

Inicie esse processo bem antes de 31 de março de 2027 para evitar uma interrupção no serviço.

### Etapa 3: confirme sua licença do Nielsen com o Adobe

Depois que o contrato com a Nielsen estiver em vigor, [entre em contato com o Atendimento ao Cliente](https://experienceleague.adobe.com/pt-br?support-solution=Analytics&lang=pt-BR#support). A Adobe pode então ativar os dados de DMA para sua organização.

Depois que os dados do DMA forem habilitados, as colunas `geo_dma` e `m_geo_dma` continuarão sendo preenchidas em arquivos de feed de dados recém-entregues.

Em caso de dúvidas sobre como essa alteração afeta sua implementação, entre em contato com a equipe de conta da Adobe.
