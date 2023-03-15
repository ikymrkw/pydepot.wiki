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
  こんなメッセージが出てきたら成功
  ```
  Created device /device:GPU:0 with 4621 MB memory:  -> device: 0, name: NVIDIA GeForce GTX 1660 Ti, pci bus id: 0000:01:00.0, compute capability: 7.5
  ```
- よくあるエラー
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
    - CUDA のバージョン違い
        - ドライバーと CUDA のバージョンが不整合、と言われる（`nvidia-smi` でもエラーが出る）
        - 上にも書いたとおり、 TF は CUDA 12.x に未対応（少なくともビルド済みパッケージは）。CUDA 11.x を入れるべし。 TF のサイトには CUDA 11.2 と書いてあるが、11.8 でも行けた（11.2 は 2021 年リリースだから、Ubuntu 22.04 LTS に対応した deb が配布されてない）
        - CUDA のパスが LD_LIBRARY_PATH に入っていないだけかもしれないので注意。 Ubuntu で、NVIDIA からの deb を使った場合、/usr/local/cuda*/lib64 あたりにある。
    - libnvinfer.so.7, libnvinfer_plugin.so.7 がない
        - TensorRT が入っていない。これはオプションなので入れなくてもよい。
    - libcudnn.co.* がない
        - CuDNN が入っていない。
        - TF のページでは CuDNN 8.1.0 と指定されているが、 8.8.0 でも行けそう。CUDA 11.x に対応しているほうを入れること。

