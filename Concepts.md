# 1. `Mutable.mask` 和 `Mutator._cache`的区别？

- 简单来说就是 `mask`是`Mutable`的属性， 每个mutable都有自己的mask
- 而`_cache`是`Mutator`的属性，它包含了一个网络里所有Mutable的结果