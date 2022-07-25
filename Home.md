Welcome to the matebooke2019kernel wiki!

@ubuntu 22.04LTS:

cd /home/river/github   
git clone https://github.com/riverzhou/matebooke2019kernel.git   

docker pull ubuntu

docker run -td --detach\
   --hostname ubuntu.riverzhou.cn\
   --name ubuntu\
   --volume /home/river/github:/github\
   --shm-size 1024m\
   ubuntu:latest 

docker exec -it ubuntu /bin/bash

sudo apt install gcc-12-aarch64-linux-gnu g++-12-aarch64-linux-gnu cpp-12-aarch64-linux-gnu gcc-12-locales gcc-12-doc binutils-aarch64-linux-gnu flex bison libssl-dev make bc libncurses-dev pkg-config file

update-alternatives --install /usr/bin/aarch64-linux-gnu-gcc aarch64-linux-gnu-gcc /usr/bin/aarch64-linux-gnu-gcc-12 40
update-alternatives --install /usr/bin/aarch64-linux-gnu-g++ aarch64-linux-gnu-g++ /usr/bin/aarch64-linux-gnu-g++-12 40

useradd -m -s /bin/bash river
su - river

cd /github/matebooke2019kernel

mkdir build

make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=build mbe19_defconfig  

make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=build menuconfig

time make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=build -j9 

exit
cd /github/matebooke2019kernel

make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=build install 

make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=build modules_install 

--------------------

result:   
kernel@  /boot   
modules@  /lib/modules   

--------------------
build busybox:  

cd /home/river/github    
git clone https://github.com/riverzhou/busybox    
cd busybox   
mkdir build   

make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=build mbe19_defconfig   
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=build menuconfig   
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=build -j9   

--------------------
build initrd.gz  

gzip -cd ../initrd.gz | cpio -imd   
find . | cpio -H newc -o | gzip -9 > ../initrd.gz   
