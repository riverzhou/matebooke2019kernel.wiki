Welcome to the matebooke2019kernel wiki!

ubuntu 22.04LTS:

sudo apt install gcc-12-aarch64-linux-gnu g++-12-aarch64-linux-gnu gcc-12-locales gcc-12-doc flex bison libssl-dev

cd matebooke2019kernel

mkdir build

make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=build mbe19_defconfig  

make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=build menuconfig

time make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=build -j9 


