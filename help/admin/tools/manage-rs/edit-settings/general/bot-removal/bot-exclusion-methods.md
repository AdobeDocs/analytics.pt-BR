---
title: Comparação de diferentes métodos de exclusão de bots
description: Permite comparar diferentes métodos de exclusão de bots.
exl-id: c54ba98a-b396-479e-bfe8-dc6211b26f61
role: Admin
feature: Bot Removal
TQID: 'https://experienceleague.adobe.com/lbb7D0NNvtqw-65JRgT-K7I1k0lBw2ekfcoOTAmbQi0'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: ff9b434a-2221-4df7-81d1-5bcbf5f80bce
    internal-label: Admin Tools
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
subfeature_v2:
  - id: ec140990-1570-4311-94d4-2d6b38511bbe
    internal-label: Bot removal
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 3212b6e570278c2c9143306303cf9e949bc2fd52
workflow-type: tm+mt
source-wordcount: '402'
ht-degree: 39%
---
# Comparação de diferentes métodos de exclusão de bots

A tabela a seguir mostra diferentes métodos de exclusão de bots e como eles se comparam.

| Método | Regras de bot | Excluir por endereço IP | Atributos do cliente | Segmentação | Pontuação de terceiros + Segmentação | Pontuação de bot do Edge Network + Segmentação | Suprimir Chamada de servidor para bots no tempo de execução | Regra VISTA DB personalizada |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Descrição do método de exclusão de dados** | Excluir com base no agente do usuário, endereço IP ou intervalo de endereços IP | Endereço IP | Um sinalizador nos atributos do cliente que identifica a ECID como um bot | Critérios em um segmento do Analytics que identifica bots conhecidos com base no comportamento do bot | Terceiros, como [Perímetro X](https://www.perimeterx.com) ou [Akamai Bot Manager](https://www.akamai.com/br/pt/products/security/bot-manager.jsp) atribuem a cada exibição de página uma pontuação em relação à probabilidade de ser um bot. A pontuação é enviada para o Analytics e os segmentos podem ser usados para filtrar dados com base na pontuação. | A detecção de bot da sequência de dados adiciona uma pontuação de bot a cada evento enviado pela Edge Network. Uma regra de processamento copia a pontuação para uma eVar, e os segmentos podem ser usados para filtrar dados com base na pontuação. Consulte [Usar a pontuação de bot do Edge Network](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-removal.md#edge-bot-score). | A lógica do lado do cliente impede que a chamada de servidor do Analytics seja executada para bots. | Uma regra VISTA moverá o tráfego de bots que atendem a determinados critérios para um conjunto de relatórios separado. |
| **Os nomes de bot estão disponíveis para relatórios?** | Sim | Não | Não | Não | Não | Sim, se você também mapear o nome do bot para uma eVar | Não | Sim |
| **É possível ver quais páginas estão sendo visitadas por bots?** | Sim | Não | Não | Não | Sim | Sim | Não | Sim |
| **Representa o custo de chamada de servidor para bots?** | Sim | Sim | Sim | Sim | Sim | Sim | Não | Sim |
| **Dados de bot disponíveis nos feeds de dados?** | Não | Não | Sim | Não | Sim | Sim | Não | Sim |
| **É possível relatar o tráfego de bot como se fossem chamadas de servidor reais?** | Não | Não | Sim | Sim | Sim | Sim | Não | Não |
| **É possível remover dados retroativamente de um conjunto de dados?** | Não | Não | Sim, depois que as IDs declaradas são implementadas | Sim | Sim, depois que as pontuações são implementadas | Sim, depois que a pontuação é mapeada para uma eVar | Não | Não |
| **Está sujeito a limites únicos nos critérios?** | Não | Não | Não | Sim | Não | Não | Não | Não |
| **Está sujeito a custo adicional?** | Não | Não | Possivelmente, dependendo da SKU do Analytics | Não | Sim | Não | Não | Sim - custo para implementar e manter uma regra VISTA |
