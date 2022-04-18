
# `hyperbox.mutables`


<details>
<summary><b>  Mutable </b></summary>

## `hyperbox.mutables.Mutable`


### `hyperbox.mutables.CategoricalSpace`

### `hyperbox.mutables.OperationSpace`
### `hyperbox.mutables.InputSpace`
### `hyperbox.mutables.ValueSpace`

## `hyperbox.mutables.ops`

- `hyperbox.mutables.ops.FinegrainedModule`
- `hyperbox.mutables.ops.Conv1/2/3d`
- `hyperbox.mutables.ops.BatchNorm1/2/3d`
- `hyperbox.mutables.ops.Linear`

## `hyperbox.mutables.layers`


</details>

<details>
<summary><b> `Mutable.mask` 和 `Mutator._cache`的区别？</b></summary>

- 简单来说就是 `mask`是`Mutable`的属性， 每个mutable都有自己的mask
- 而`_cache`是`Mutator`的属性，它包含了一个网络里所有Mutable的结果

</details>

