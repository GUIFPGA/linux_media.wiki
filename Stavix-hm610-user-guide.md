Welcome to wiki!Stavix latest News and new product you can find here http://www.stavix.cn
## **Note**
 If you are installs this drive for the first time, you need to prioritize the following library files
```
sudo apt-get install gcc
sudo apt-get install patchutils
sudo apt-get install libproc-processtable-perl
```
## **Downloading and building**

```
git clone https://github.com/GUIFPGA/media_build.git
git clone --depth=1 https://github.com/GUIFPGA/linux_media.git -b latest ./media
cd media_build
make dir DIR=../media
make allyesconfig
make -j4
sudo make install
sudo reboot
```


## **Upgrading sources and re-installing**

```
~ $ cd media
~/media $ git remote update
~/media $ git pull
~/media $ cd ../media_build
~/media_build $ git remote update
~/media_build $ git pull
~/media_build $ make
~/media_build $ sudo make install
(now you can reboot or unload/reload modules manually:)
~/media_build $ sudo reboot
```


## FAQ
If you find module load errors like "module has wrong symbol version", this means that there still are old modules from your previous Media Tree installation (usually duplicated modules in two different places).
   ```
   sudo rm -rf /lib/modules/ $(uname -r) /kernel/drivers/media/*
   
   ```
thank you!









