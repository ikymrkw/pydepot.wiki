## GPUを使う
- pip install tensorflow-gpu とする。``print(tf.__version__)`` でバージョン確認。
- ここを見て CUDA 関係をインストールする: https://www.tensorflow.org/install/gpu
- 古いCUDAが必要な場合は [CUDA Toolkit Archive](https://developer.nvidia.com/cuda-toolkit-archive) から入手
- 次のコードでGPUが使える状態になったか確認できる
```python
from tensorflow.python.client import device_lib
device_lib.list_local_devices()
```
