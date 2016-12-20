Prerequisites: Docker-Engine (https://docs.docker.com/engine/installation/linux/ubuntulinux/)<br>

git clone github.com:LSTS/glued<br>
cd glued/docker<br>
make<br>
make shell<br>

* Inside Docker:<br>
./mkconfig.bash asv-jetyak<br>
./mksystem.bash ntnu-rpi/asv-jetyak.bash<br>
./pkrootfs.bash ntnu-rpi/asv-jetyak.bash<br>

* Outside Docker:<br>
cd ..<br>
sudo ./mkdisk.bash ntnu-rpi/asv-jetyak.bash SD_BLOCK_DEV <br>

SD_BLOCK_DEV = mmcblk0, sdb etc.
