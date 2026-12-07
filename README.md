# vLLM Education

Конспекты об инференсе языковых моделей. Примеры из GLM-5.3 и vLLM Ascend
связывают устройство attention, работу сервера и исполнение на NPU.

| Раздел | На какой вопрос отвечает |
|---|---|
| [Attention](attention/README.md) | Что вычисляет внимание, как оно учитывает позиции и выбирает токены истории? |
| [Обслуживание запросов](serving/README.md) | Как сервер хранит KV и готовит очередной шаг обработки запроса? |
| [Ядра инференса](kernels/README.md) | Как оператор читает данные, выполняет вычисления и записывает результат? |

## Маршруты чтения

**От модели к ядру.** Начни с [MHA, GQA, MQA и MLA](attention/attention-mha-gqa-mqa-mla.md)
и [RoPE](attention/rope.md). Затем разбери [KV-кэш](serving/paged-attention-kv-cache.md),
[Lightning Indexer](attention/lightning-indexer-top-k.md) и
[общую схему SFA](kernels/sparse-flash-attention/overview.md).

**По коду SparseFlashAttention.** Начни с [общей схемы](kernels/sparse-flash-attention/overview.md)
и пройди по стадиям [MergeKv](kernels/sparse-flash-attention/merge-kv.md) →
[MM1](kernels/sparse-flash-attention/mm1.md) → [Vec1](kernels/sparse-flash-attention/vec1.md) →
[MM2](kernels/sparse-flash-attention/mm2.md) → [Vec2](kernels/sparse-flash-attention/vec2.md).
