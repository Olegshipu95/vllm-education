# Attention

Как устроено внимание в языковых моделях. Здесь собраны конспекты
о Q и KV-головах, позициях токенов и выборе KV для sparse attention.

| Конспект | Что внутри |
|---|---|
| [MQA vs GQA vs MHA vs MLA](attention-mha-gqa-mqa-mla.md) | Как Q-головы используют K и V, что лежит в KV-кэше и как MLA считает attention в латентном пространстве. |
| [RoPE — позиционная информация в Q и K](rope.md) | Как повороты Q и K кодируют относительную позицию, что хранится в KV-кэше и как RoPE используется в MLA. |
| [Lightning Indexer и выбор top-k](lightning-indexer-top-k.md) | Causal-кандидаты, оценки индексатора и передача логических позиций в SparseFlashAttention. |
| [Online softmax и FlashAttention](online-softmax-flash-attention.md) | Расчёт внимания по двум тайлам, обновление максимума и накопителей, связь с Vec1, MM2 и Vec2. |
| [Какие столбцы обрабатывает attention](attention-columns-and-tp.md) | Входные компоненты, локальные Q-головы при TP, частичные произведения и строки sparse KV. |
