安装配置jep：（python 安装目录根据节点实际配置路径修改）
    pip install jep
    配置环境变量：
      export PYTHONHOME=/home/anaconda3
      export PYTHONPATH=.:$PYTHONHOME:$PYTHONHOME/lib/site-packages
      export LD_PRELOAD=/home/anaconda3/lib/libpython3.5m.so
      export LD_LIBRARY_PATH=/home/anaconda3/lib/python3.5/site-packages/jep:$LD_LIBRARY_PATH
      export PATH=....:$PATH:$PYTHONHOME:$PYTHONPATH