# SparseFlashAttention

Разбор BF16 MLA prefill в baseline vLLM Ascend v0.30.0.
Открой обзор, затем читай стадии в порядке их прохождения по конвейеру.

| Конспект | Что внутри |
|---|---|
| [Как работает ядро SparseFlashAttention](overview.md) | Обработка нескольких запросов, аргументы ядра, разбиение по Q и S2 и конвейер Cube и Vector в baseline. |
| [Как читать код SparseFlashAttention](reading-the-code.md) | Маршрут по baseline от вызова оператора до стадий Cube и Vector, с функциями, строками и буферами. |
| [MergeKv — сборка KV](merge-kv.md) | Разбиение S2 между AIV, адресация через block_table, перенос через UB и сигнал готовности. |
| [MM1 — оценки внимания](mm1.md) | Входы Cube, латентное и позиционное произведения, запись оценок в mm1ResGm. |
| [Vec1 — подготовка весов](vec1.md) | Маскирование, online softmax, веса BF16 и подготовка накопителя для MM2. |
| [MM2 — вклад тайла](mm2.md) | Произведение весов на латентные строки V и добавление результата в mm2ResGm. |
| [Vec2 — выход Q](vec2.md) | Проверка последнего тайла, итоговая нормировка и запись attentionOut. |

Входные sparse-индексы готовит [Lightning Indexer](../../attention/lightning-indexer-top-k.md).
Страницы для KV выделяет [менеджер кэша](../../serving/paged-attention-kv-cache.md).
