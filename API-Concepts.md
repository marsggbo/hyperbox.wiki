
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





# `hyperbox.mutator`


<details>
<summary><b>  Mutator </b></summary>

## `hyperbox.mutator.base_mutator.BaseMutator`

## `hyperbox.mutator.default_mutator.Mutator`



</details>

<details>
<summary><b>  Mutator Examples </b></summary>

## `hyperbox.mutator.darts_mutator.DartsMutator`

## `hyperbox.mutator.random_mutator.RandomMutator`

## `hyperbox.mutator.enas_mutator.EnasMutator`


</details>



# `hyperbox.models`


<details>
<summary><b>  Models </b></summary>

## `hyperbox.models.base_model.BaseModel`

</details>



# `engine`


<details>
<summary><b> `engine`的调用入口</b></summary>

`hyperbox`下有一个`engine`的模块，它提供了用户一个自定义流程的接口，调用的入口在`train.py`里，核心代码如下



```
# hyperbox/train.py
def train(config):
    ...
    if config.get("only_test"):
        # Only test the model
        ...
    elif config.get('engine') is not None and len(config.get('engine')) > 0:
        # customized engine
        engine = hydra.utils.instantiate(config.engine, 
            trainer=trainer, model=model, datamodule=datamodule, cfg=config, _recursive_=False)
        log.info(f"Running customized engine: {engine.__class__}")
        result = engine.run()
    else:
        # Train the model
        ...
```


可以看到默认情况下我们的流程支持
- `only_test`： 即如果你设置了这个参数，那么就只会运行test
- `engine`参数默认为空字典，如果你没有设置，就会执行`trainer.fit`
- 第三种情况就是我们指定了自定义的engine，就表示按照我们自己的的流程执行代码。可以看到首先代码会拿到`config.engine`定义的参数，之后也会把trainer, model等已经实例化的对象作为参数，通过调用`hydra.utils.instantiate`来实例化自定义的engine类。那么如何创建自定义engine呢？

</details>

<details>
<summary><b> 自定义engine  </b></summary>

1. 首先你需要按照[hyperbox_app](https://github.com/marsggbo/hyperbox/wiki/Hyperbox-Apps%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95)里的步骤创建你自己的新项目。假设你的新项目的目录结构如下
```
hyperbox_app
|_my_app
  |_ __init__.py
  |_ configs (该目录需要与`hyperbox`的`config`目录保持一致)
    |_ experiment
      |_ my_exp.yaml
    |_ engine
      |_ my_engine.yaml
  |_ my_engine.py
```

2. `my_engine.py`示例如下

```
from omegaconf import DictConfig

from hyperbox.engine.base_engine import BaseEngine

class MyEngine(BaseEngine):
    def __init__(
        self,
        trainer: "pl.trainer",
        model: "pl.lightning_module",
        datamodule: "pl.datamodule",
        cfg: DictConfig,
        new_arg1,
        new_arg2
    ):
        super().__init__(trainer, model, datamodule, cfg)

    def run(self):
        print('this is new engine')
        result = ... # should be a dict
        return result
```

3. `my_engine.yaml`示例如下

```
_target_: hyperbox_app.my_app.my_engine.MyEngine
new_arg1: 16
new_arg2: 'test'
```

4. 运行代码

假设你这个项目的绝对路径是 `/abs/to/hyperbox_app/my_app`，运行命令如下：

```
python -m hyperbox.run hydra.searchpath=[file:///abs/to/hyperbox_app/my_app/configs] experiment=my_exp engine=my_engine
```

</details>


<details>
<summary><b>  Template  </b></summary>

</details>