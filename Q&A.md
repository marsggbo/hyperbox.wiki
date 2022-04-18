
<details>
<summary><b> 如何基于之前的实验配置重新跑一组实验？  </b></summary>
 
## 1. 如何基于之前的实验配置重新跑一组实验？

> 太长不看可以直接跳到 1.3 节

### 1.1 Hyperbox读取实验配置的逻辑

整个框架的入口是`run.py`,实验参数配置都是通过`@hydra.main`函数读取的，如下面代码所示，其中`config_path`指的是yaml文件的相对路径，注意你需要输入的是**相对路径**，`config_name`则是文件名。下面的代码的意思就是会自动读取`configs/config.yaml`得到参数设置。

```python
#run.py
@hydra.main(config_path="configs/", config_name="config.yaml")
def main(config: DictConfig):
    ....
```

### 1.2 日志信息

每次跑一组实验后，默认情况下会在 `logs/runs`路径下生成对应的实验日志信息，比如是`logs/runs/2021-07-21/22-52-36`,这个文件夹的结构如下：


```
logs/runs/2021-07-21/22-52-36
|_.hdyra
  |_config.yaml
  |_hydra.yaml
  |_overrides.yaml
```

`overrides.yaml`记录了之前实验从命令行输入的命令，`config.yaml`包含了之前实验的所有配置信息，当然也包含了`overrides.yaml`，所以你需要重新读取`config.yaml`即可。

### 1.3 重新读取配置

方法很简单，你只需要修改`--config-path`即可，示例命令如下（你可以在后面继续添加新的需要override的参数）

```
python run.py --config-path=logs/runs/2021-07-21/22-52-36/.hydra datamodule.batch_size=128
```
注意带`--`的参数一定要放在前面，因为它们是`hydra`库自带的参数，在解析参数时需要优先解析这些参数。
</details>


<details>
<summary><b> 如果要传入的参数中含有`=`该怎么办？ </b></summary>
 


## 2. 如果要传入的参数中含有`=`该怎么办？

> 参考: https://github.com/facebookresearch/hydra/issues/938

`Hyperbox`框架支持命令行修改参数配置，命令是 `arg=value`,其中`arg`就是某一个具体的变量名，例如 `datamodule.batch_size`,`value`就是具体的值。 可以看到是通过使用等于符号，即`=`完成赋值操作的，但是有的时候我们的`value`里可能也会含有`=`，这个时候该怎么办呢？方法很简单，我们用一个例子来演示：

假设我们想基于之前的一个checkpoint重新跑一遍代码，路径是`./logs/run/20210606/checkpoints/epoch=66/acc=66.66.ckpt`,命令如下：

```
python run.py "trainer.resume_from_checkpoint='./logs/run/20210606/checkpoints/epoch=66/acc=66.66.ckpt'"
```

</details>

<details>
<summary><b> `trainer.resume_from_checkpoint`和`model.load_from_checkpoint`有什么区别？ </b></summary>
 

## 3. `trainer.resume_from_checkpoint`和`model.load_from_checkpoint`有什么区别？

`model.load_from_checkpoint`只会load模型权重， `trainer.resume_from_checkpoint`会resume上一次实验的所有配置，包括模型权重，优化器状态，scheduler状态等


</details>

<details>
<summary><b> 如何基于之前的实验配置重新跑一组实验？ </b></summary>
 

## 4. 如何基于之前的实验配置重新跑一组实验？

> 太长不看可以直接跳到 4.3 节

### 4.1 Hyperbox读取实验配置的逻辑

整个框架的入口是`run.py`,实验参数配置都是通过`@hydra.main`函数读取的，如下面代码所示，其中`config_path`指的是yaml文件的相对路径，注意你需要输入的是**相对路径**，`config_name`则是文件名。下面的代码的意思就是会自动读取`configs/config.yaml`得到参数设置。

```python
#run.py
@hydra.main(config_path="configs/", config_name="config.yaml")
def main(config: DictConfig):
    ....
```

### 4.2 日志信息

每次跑一组实验后，默认情况下会在 `logs/runs`路径下生成对应的实验日志信息，比如是`logs/runs/2021-07-21/22-52-36`,这个文件夹的结构如下：


```
logs/runs/2021-07-21/22-52-36
|_.hdyra
  |_config.yaml
  |_hydra.yaml
  |_overrides.yaml
```

`overrides.yaml`记录了之前实验从命令行输入的命令，`config.yaml`包含了之前实验的所有配置信息，当然也包含了`overrides.yaml`，所以你需要重新读取`config.yaml`即可。

### 4.3 重新读取配置

方法很简单，你只需要修改`--config-path`即可，示例命令如下（你可以在后面继续添加新的需要override的参数）

```
python run.py --config-path=logs/runs/2021-07-21/22-52-36/.hydra datamodule.batch_size=128
```

</details>
<details>
<summary><b> 如果要传入的参数中含有`=`该怎么办？ </b></summary>
 

## 5. 如果要传入的参数中含有`=`该怎么办？

> 参考: https://github.com/facebookresearch/hydra/issues/938

`Hyperbox`框架支持命令行修改参数配置，命令是 `arg=value`,其中`arg`就是某一个具体的变量名，例如 `datamodule.batch_size`,`value`就是具体的值。 可以看到是通过使用等于符号，即`=`完成赋值操作的，但是有的时候我们的`value`里可能也会含有`=`，这个时候该怎么办呢？方法很简单，我们用一个例子来演示：

假设我们想基于之前的一个checkpoint重新跑一遍代码，路径是`./logs/run/20210606/checkpoints/epoch=66/acc=66.66.ckpt`,命令如下：

```
python run.py "trainer.resume_from_checkpoint='./logs/run/20210606/checkpoints/epoch=66/acc=66.66.ckpt'"
```

</details>
<details>
<summary><b> `trainer.resume_from_checkpoint`和`model.load_from_checkpoint`有什么区别？ </b></summary>
 

## 6. `trainer.resume_from_checkpoint`和`model.load_from_checkpoint`有什么区别？

`model.load_from_checkpoint`只会load模型权重， `trainer.resume_from_checkpoint`会resume上一次实验的所有配置，包括模型权重，优化器状态，scheduler状态等

</details>
<details>
<summary><b> `LightningModule.log`中的`on_step`,`on_epoch`和`sync_dist`区别是什么？ </b></summary>
 

## 7. `LightningModule.log`中的`on_step`,`on_epoch`和`sync_dist`区别是什么？

> 参考:
> - https://pytorch-lightning.readthedocs.io/en/latest/extensions/logging.html#logging-from-a-lightningmodule
> - https://github.com/PyTorchLightning/pytorch-lightning/discussions/8806#discussioncomment-1149287

</details>

<details>
<summary><b>  嵌套override配置 </b></summary>
 

## 8. 嵌套override配置

假如`example_darts.yaml`原本设置如下：

```yaml
defaults:
  - override /model: random_model.yaml
```
 可以看到我们通过 `- override /`命令将`model`设置成了`random_model.yaml`文件中指定的配置。在Hyperbox中，`model`包含了多个模块，如`network_cfg`,`mutator_cfg`等，他们都可以由一个yaml文件来指定。

如果我们想在`example_darts.yaml`中修改`model.network_cfg`，方式如下：
```yaml
defaults:
  - override /model: random_model.yaml
  - override /model/network_cfg: resnet.yaml
```

所以可以看出`/`是用来指定`yaml`文件的,如果我们只是想修改某一个属性的值，比如network最后的类别数量，方式如下
```yaml
defaults:
  - override /model: random_model.yaml
  - override /model/network_cfg: resnet.yaml
model:
  network_cfg:
    num_classes: 10
```

</details>
