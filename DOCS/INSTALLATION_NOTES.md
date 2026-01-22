# NerfStudioTutorial

## WINZOZZ

Enter wsl ubuntu..


## Installation

conda create --name nerfstudio -y python=3.8
conda activate nerfstudio
python -m pip install --upgrade pip

### see cuda options for pytorch
https://docs.nerf.studio/quickstart/installation.html

### actual used
pip install torch==2.1.2+cu118 torchvision==0.16.2+cu118 --extra-index-url https://download.pytorch.org/whl/cu118

conda install -c "nvidia/label/cuda-11.8.0" cuda-toolkit

## tiny cuda
### in caso di problemi
sudo apt-get update
sudo apt-get install -y gcc-11 g++-11

### verifica
gcc-11 --version
g++-11 --version
### pulizia (importante)
pip uninstall -y tinycudann
pip cache purge

### compila usando gcc-11
export CC=gcc-11
export CXX=g++-11

## fix pulito per simlink
LIBCUDA1=$(ldconfig -p | awk '/libcuda.so.1/{print $NF; exit}')
echo "$LIBCUDA1"

ln -sf "$LIBCUDA1" "$CONDA_PREFIX/lib/libcuda.so"

# verifica
ls -l "$CONDA_PREFIX/lib/libcuda.so"


### install tiny cuda
pip install --no-build-isolation --no-cache-dir ninja git+https://github.com/NVlabs/tiny-cuda-nn/#subdirectory=bindings/torch

# install nerf studio

pip install nerfstudio


# to remove conda env
conda remove -n nerfstudio --all


## install colmap
ATTENZIONA COLMAP MAX 3.11 SENNO NON E' COMPATIBILE

https://colmap.github.io/install.html

### se ci sono cuda toolking su ubuntu e toolkit su conda

sudo apt-get install gcc-10 g++-10
export CC=/usr/bin/gcc-10
export CXX=/usr/bin/g++-10
export CUDAHOSTCXX=/usr/bin/g++-10

rm -rf *
cmake .. -GNinja \
  -DCUDA_ENABLED=OFF \
  -DGUI_ENABLED=OFF \
  -DOPENGL_ENABLED=OFF
ninja
sudo ninja install

