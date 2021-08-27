## GPUを使う
- ``pip install tensorflow-gpu`` とする。``print(tf.__version__)`` でバージョン確認。
- [TensorFlowのGPUサポートのページ](https://www.tensorflow.org/install/gpu)を見て CUDA 関係をインストールする
    - 古いCUDAが必要な場合は [CUDA Toolkit Archive](https://developer.nvidia.com/cuda-toolkit-archive) から入手
- 次のコードでGPUが使える状態になったか確認できる
```python
from tensorflow.python.client import device_lib
device_lib.list_local_devices()
```
