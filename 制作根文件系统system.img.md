安装make_ext4fs
```sh
sudo apt-get install android-tools-fsutils
```

制作文件系统命令：
```sh
make_ext4fs -s -l 314572800 -L linunx system.img rootfs
```