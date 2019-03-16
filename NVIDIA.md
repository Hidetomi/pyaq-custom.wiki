- custom状況
```
$ python pyaq.py --config_file=exsample.ini --learn
WARNING:tensorflow:From /home/ubuntu/.local/lib/python3.6/site-packages/tensorflow/python/framework/op_def_library.py:263: colocate_with (from tensorflow.python.framework.ops) is deprecated and will be removed in a future version.
Instructions for updating:
Colocations handled automatically by placer.
WARNING:tensorflow:From /home/ubuntu/pyaq-custom/model.py:42: calling dropout (from tensorflow.python.ops.nn_ops) with keep_prob is deprecated and will be removed in a future version.
Instructions for updating:
Please use `rate` instead of `keep_prob`. Rate should be set to `rate = 1 - keep_prob`.
WARNING:tensorflow:From /home/ubuntu/pyaq-custom/model.py:88: div (from tensorflow.python.ops.math_ops) is deprecated and will be removed in a future version.
Instructions for updating:
Deprecated in favor of operator or tf.math.divide.
WARNING:tensorflow:From /home/ubuntu/.local/lib/python3.6/site-packages/tensorflow/python/ops/math_ops.py:3066: to_int32 (from tensorflow.python.ops.math_ops) is deprecated and will be removed in a future version.
Instructions for updating:
Use tf.cast instead.
2019-03-17 04:10:02.582266: I tensorflow/core/platform/cpu_feature_guard.cc:141] Your CPU supports instructions that this TensorFlow binary was not compiled to use: AVX2 FMA
2019-03-17 04:10:02.664176: I tensorflow/stream_executor/cuda/cuda_gpu_executor.cc:998] successful NUMA node read from SysFS had negative value (-1), but there must be at least one NUMA node, so returning NUMA node zero
2019-03-17 04:10:02.665033: I tensorflow/compiler/xla/service/service.cc:150] XLA service 0x23602c0 executing computations on platform CUDA. Devices:
2019-03-17 04:10:02.665062: I tensorflow/compiler/xla/service/service.cc:158]   StreamExecutor device (0): Tesla K80, Compute Capability 3.7
2019-03-17 04:10:02.683948: I tensorflow/core/platform/profile_utils/cpu_utils.cc:94] CPU Frequency: 2300060000 Hz
2019-03-17 04:10:02.684291: I tensorflow/compiler/xla/service/service.cc:150] XLA service 0x2484b70 executing computations on platform Host. Devices:
2019-03-17 04:10:02.684318: I tensorflow/compiler/xla/service/service.cc:158]   StreamExecutor device (0): <undefined>, <undefined>
2019-03-17 04:10:02.684977: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1433] Found device 0 with properties:
name: Tesla K80 major: 3 minor: 7 memoryClockRate(GHz): 0.8235
pciBusID: 0000:00:1e.0
totalMemory: 11.17GiB freeMemory: 11.11GiB
2019-03-17 04:10:02.685009: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1512] Adding visible gpu devices: 0
2019-03-17 04:10:02.686010: I tensorflow/core/common_runtime/gpu/gpu_device.cc:984] Device interconnect StreamExecutor with strength 1 edge matrix:
2019-03-17 04:10:02.686033: I tensorflow/core/common_runtime/gpu/gpu_device.cc:990]      0
2019-03-17 04:10:02.686047: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1003] 0:   N
2019-03-17 04:10:02.686621: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1115] Created TensorFlow device (/job:localhost/replica:0/task:0/device:GPU:0 with 10805 MB memory) -> physical GPU (device: 0, name: Tesla K80, pci bus id: 0000:00:1e.0, compute capability: 3.7)
Reading......: 100%|??????????????????????????????????????????????????????????????????????????????????????????| 34572/34572 [00:14<00:00, 2356.81it/s]
Converting...: 100%|???????????????????????????????????????????????????????????????????????????????????????????| 34226/34226 [03:13<00:00, 177.31it/s]
Converting...: 100%|???????????????????????????????????????????????????????????????????????????????????????????????| 346/346 [00:01<00:00, 175.75it/s]
learning rate=0.0003
epocs:   0%|                                                                                                                   | 0/40 [00:00<?, ?it/s2019-03-17 04:13:33.797964: I tensorflow/stream_executor/dso_loader.cc:152] successfully opened CUDA library libcublas.so.10.0 locally [00:00<?, ?it/s]

Training.....:  44%|????????????????????????????????????????                                                   | 61323/140103 [15:31<19:56, 65.85it/s]
```

- tensorflowとNDIVAのランタイム対応  
[https://www.tensorflow.org/install/source](https://www.tensorflow.org/install/source)

- GPU使用率を確認したい場合
```
$ nvidia-smi -l
Sun Mar 17 04:18:24 2019
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 418.39       Driver Version: 418.39       CUDA Version: 10.1     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  Tesla K80           On   | 00000000:00:1E.0 Off |                    0 |
| N/A   65C    P0   122W / 149W |  11027MiB / 11441MiB |     76%      Default |
+-------------------------------+----------------------+----------------------+

+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID   Type   Process name                             Usage      |
|=============================================================================|
|    0      4209      C   python3                                    11014MiB |
+-----------------------------------------------------------------------------+
```