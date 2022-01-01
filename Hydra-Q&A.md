# 1. yaml文件多路径设置

hydra支持多路径的参数文件 (yaml) 设置，这个路径其实就类似于`PYTHONPATH`，不同路径是会有先后顺序的。

我们先看下面的例子：
```
| Provider                         | Search path                                               |
------------------------------------------------------------------------------------------------
| hydra                            | pkg://hydra.conf                                          |
| main                             | file:///home/username/hyperbox/hyperbox/configs           |
| hydra-colorlog                   | pkg://hydra_plugins.hydra_colorlog.conf                   |
| hydra.searchpath in command-line | file:////home/username/hyperbox_app/mnist/configs         |
| schema                           | structured://                                             |
------------------------------------------------------------------------------------------------
```
- 可以看到最优先的是`hydra`自身的`pkg://hydra.conf`模块，可以看到前面有`pkg://`标识，这个表示`hydra.conf`是以 python 模块的形式读取的，实现方式官方有给[示例](https://github.com/facebookresearch/hydra/blob/22b8bcbcfa14193eeaa5a09f0a370c0578b96184/examples/advanced/config_search_path/my_app.py#L7)。
- 第二的是`main`，其实就是`@hydra.main(config_path='/home/username/hyperbox/hyperbox/configs', , config_name=1config.yaml1)`
假设运行`@hydra.main`的文件名是`run.py`，那么`config_path`一般来说就是要设置成相对于`run.py`的配置文件的路径，当然你也可以设置成绝对路径
- 排在第四的是`hydra.searchpath`，你可以在命令后面手动设置这个参数来增加新的配置文件路径.



注意：
- `@hydra.main`只能设置路径
- `hydra.searchpath`即可以设置路径，也可以设置成一个python模块
   - 路径: `[:file//+路径]`，注意事项双斜线。 例子：`python run.py hydra.searchpath=[:file///home/username/hyperbox_app/mnist/configs]`
   - 模块: `[:pkg//+路径]`，例子： `python run.py hydra.searchpath=[:pkg//hyperbox.configs]`
 
将配置文件设置成python的可import模块的例子如下

```yaml
your_app
|_configs
  |_ __init__.py
  |_ data
    |_ data1.yaml
    |_ data2.yaml
  |_ models
    |_ model1.yaml
|_models
  |_ model1.py
  |_ model2.py
...
```
