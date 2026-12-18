# Блок-схема экранов в FigJam

Рисуй через generate_diagram, тип flowchart LR. Перед вызовом
загрузи навык figma-generate-diagram из плагина Figma.
Одна фича — одна схема, общая для mobile и web.

| Фигура | Что значит | Mermaid |
|---|---|---|
| Овал | начало или конец сценария | `start(["Opened the app"])` |
| Прямоугольник | экран, всегда с кодом | `a1["A1 · Menu"]` |
| Ромб | условие или решение системы, не экран | `paid{"Payment went through?"}` |
| Параллелограмм | внешнее событие: пуш, SMS, письмо | `push[/"Push “Coffee is ready”"/]` |
| Рамка | дорожка: один сценарий | `subgraph laneA ["A · Choosing a drink"]` |
| Стрелка с подписью | действие пользователя | `a1 -->|"picked a cappuccino"| a2` |

1. Дорожка = subgraph: id laneA, laneB; заголовок «A · Lane name».
   Порядок дорожек — по пути пользователя.
2. Экран = прямоугольник a1["A1 · Screen name"]. Код и название —
   как в brief.md.
3. Условие или решение системы = ромб, без кода: это не экран.
   Если повесить на ромб код, cfa-figma попробует нарисовать экран.
4. Начало и конец = овал. Пуш, SMS, письмо = параллелограмм.
5. Каждая стрелка между экранами подписана действием пользователя
   его словами. Переход без действия (система сама) — без подписи.
6. Ветки и исключения идут после основного пути той же дорожки.
7. id узлов латиницей в camelCase. Не end, graph, subgraph.
8. В подписях без эмодзи, HTML и \n. Подпись с символами — в кавычках.
9. После генерации сверь узлы с таблицей экранов в brief.md
   и впиши ссылку на доску в раздел «Схема».
10. Все подписи схемы — на языке интерфейса (у CFA английский):
    заголовки дорожек, экраны, ромбы, овалы, стрелки («tapped “Pay”»).
    cfa-figma копирует подписи стрелок в макет дословно.

## Пример

```mermaid
flowchart LR
  start(["Opened the app"])
  subgraph laneA ["A · Choosing a drink"]
    a1["A1 · Menu"]
    a2["A2 · Drink options"]
  end
  subgraph laneB ["B · Payment"]
    b1["B1 · Cart"]
    b2["B2 · Checkout"]
    paid{"Payment went through?"}
    b3["B3 · Order placed"]
    b4["B4 · Payment failed"]
  end
  start --> a1
  a1 -->|"picked a cappuccino"| a2
  a2 -->|"tapped “Add to cart”"| b1
  b1 -->|"tapped “Checkout”"| b2
  b2 -->|"tapped “Pay”"| paid
  paid -->|"yes"| b3
  paid -->|"no"| b4
```
