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