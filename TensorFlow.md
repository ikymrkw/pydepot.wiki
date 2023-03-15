## GPUを使う
- `pip install tensorflow` とする。`print(tf.__version__)` でバージョン確認。
    - 以前は `tensorflow-gpu` というパッケージが分かれていたが、今は `tensorflow` に統一されている
- [TensorFlowのGPUサポートのページ](https://www.tensorflow.org/install/gpu)を見て CUDA 関係をインストールする
    - 古いCUDAが必要な場合は [CUDA Toolkit Archive](https://developer.nvidia.com/cuda-toolkit-archive) から入手
        - たとえば 2023年3月時点で CUDA の最新版は 12.1 だが、 Tensorflow は 11.2 までしか対応していないので、 12.1 を入れても動かない。ソースコードから自分でビルドすればいけるのかもしれないが……
- 次のコードでGPUが使える状態になったか確認できる
  ```python
  from tensorflow.python.client import device_lib
  device_lib.list_local_devices()
  ```
- NUMA ノードエラー
    - `there must be at least one NUMA node, so returning NUMA node zero` が出た場合
    - これをする: https://gist.github.com/zrruziev/b93e1292bf2ee39284f834ec7397ee9f
        - OS側の問題で、 root 権限が必要
          ```shell
          lspci | grep -i nvidia  # => GPUデバイスのアドレスを確認。たとえば 01:00
          ls /sys/bus/pci/devices/  # => 0000:01:00.0 が存在することを確認
          cat /sys/bus/pci/devices/0000\:01\:00.0/numa_node  # => -1 が返されるはず
          sudo echo 0 | sudo tee -a /sys/bus/pci/devices/0000\:01\:00.0/numa_node
          cat /sys/bus/pci/devices/0000\:01\:00.0/numa_node  # => 0 が返されるはず
          ```