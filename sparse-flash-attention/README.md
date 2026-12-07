# SparseFlashAttention

Раздел для конспектов о SparseFlashAttention. Темы раздела охватывают входы
оператора, sparse-индексы, страничный KV-кэш, работу Cube и Vector и разбор
оптимизаций ядра.

| Конспект | Что внутри |
|---|---|
| [Как работает ядро SparseFlashAttention](report_how_kernel_is_working.md) | Обработка нескольких запросов, аргументы ядра, разбиение по Q и S2 и конвейер Cube и Vector в baseline. |
| [MergeKv — сборка KV](merge-kv.md) | Разбиение S2 между AIV, адресация через block_table, перенос через UB и сигнал готовности. |
| [MM1 — оценки внимания](mm1.md) | Входы Cube, латентное и позиционное произведения, запись оценок в mm1ResGm. |
| [Vec1 — подготовка весов](vec1.md) | Маскирование, online softmax, веса BF16 и подготовка накопителя для MM2. |
| [MM2 — вклад тайла](mm2.md) | Произведение весов на латентные строки V и добавление результата в mm2ResGm. |
| [Vec2 — выход Q](vec2.md) | Проверка последнего тайла, итоговая нормировка и запись attentionOut. |
| [Lightning Indexer и выбор top-k](lightning-indexer-top-k.md) | Causal-кандидаты, оценки индексатора и передача логических позиций в SparseFlashAttention. |
