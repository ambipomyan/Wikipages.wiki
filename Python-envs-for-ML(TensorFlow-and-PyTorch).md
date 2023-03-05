### Download and install miniconda3
```
curl https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -o Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```
Use ```source ~/.bashrc``` to refresh/restart terminal before using ```conda```

### Create env
```
(base)conda create -n py39 python=3.9
(base)conda activate py39
(py39)
```

### Use conda to install cuda(cudatoolkit), cuDNN, and OpenCV
```
(py39)conda install -c conda-forge cudatoolkit=11.2.2 cudnn=8.1.0 opencv=4.6.0
```

### Use conda to install TensorFlow
```
(py39)conda install tensorflow==2.11.*
```

### Work around with TensorFlow2
- If the code is implemented by Tensorflow1, then change `import tensorflow as tf` to `import tensorflow.compat.v1 as tf`
- If `slim` is not working, then package `tf_slim` is needed, also, in the code, replace `slim = tf.contrib.slim` by `import tf_slim as slim`
- If `libnvinfer.so.7`/`libnvinfer_plugin.so.7` symbol not found is reported, then download the package `tensorRT` to get `libnvinfer.so.8`/`libnvinfer_plugin.so.8`and create soft-link of `libnvinfer.so.7`/`libnvinfer_plugin.so.7` in path `env/py39/lib/`

### Use conda to install PyTorch
```
(py39)conda install pytorch torchvision -c pytorch
```

### Work around with PyTorch
- If `cudaGetStatusString` symbol not found is reported, then there could be something wrong with `torch` install, considering using the line `(py39)conda install pytorch -c pytorch` instead of `(py39)pip install torch`