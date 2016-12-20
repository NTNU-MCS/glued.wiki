Prerequisites: Docker-Engine (https://docs.docker.com/engine/installation/linux/ubuntulinux/)

git clone github.com:LSTS/glued
cd glued/docker
make
make shell

* Inside Docker:
./mkconfig.bash asv-jetyak
./mksystem.bash ntnu-rpi/asv-jetyak.bash
./pkrootfs.bash ntnu-rpi/asv-jetyak.bash

* Outside Docker:
cd ..
sudo ./mkdisk.bash ntnu-rpi/asv-jetyak.bash <USD_BLOCK_DEV>
