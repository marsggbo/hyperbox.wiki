


# `Network`


<details>
<summary><b> BaseNASNetwork </b></summary>

## `hyperbox.networks.base_nas_network.BaseNASNetwork`


</details>

<details>
<summary><b>  Design a new NAS-based Network </b></summary>

1. create a new `hyperbox_app/my_app/my_net.py`

```python
import torch.nn as nn
from hyperbox.networks.base_nas_network import BaseNASNetwork
from hyperbox.mutables.spaces import OperationSpace

class MyNet(BaseNASNetwork):
    def __init__(self, ks_list=[3,5,7], mask=None):
        super(MyNet, self).__init__(mask)
        ops = []
        for ks in  ks_list:
            ops.append(nn.Conv2d(3, 16, ks, 1, padding=ks//2, bias=False))
        self.ops = OperationSpace(candidates=ops, key='conv_op', mask=self.mask)

    def forward(self, x):
        return self.ops(x)
```

2. create a new yaml config `hyperbox_app/my_app/configs/model/network_cfg/my_net.yaml`

```yaml
_target_: hyperbox_app.my_app.my_net.MyNet
ks_list: [3,5]
mask: null
```

3. setup experiment yaml file `my_exp.yaml`

```yaml
defaults:
  - override /model: random_model.yaml
  - override model/network_cfg: my_net.yaml
  ...

seed: 12345

trainer:
  min_epochs: 1
  max_epochs: 10

```
4. run

suppose the path to your app is `/abs/to/hyperbox_app/my_app`

```
python -m hyperbox.run \
hydra.searchpath=[file:///abs/to/hyperbox_app/my_app/configs] \
experiment=my_exp
```


</details>