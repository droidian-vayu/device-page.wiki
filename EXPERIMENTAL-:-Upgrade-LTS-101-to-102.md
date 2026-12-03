⚠️ This is experimental and tested only a few times. ⚠️  
Always keep Wi-Fi on, because after reboot GUI will no longer work.  
You need to make droidian-apex-manager with a correction.  
In the last section you will find a link to a precompiled droidian-apex-manager.
   
## Download and install Droidian 101 LTS Vayu  
[LTS releases](https://github.com/droidian-xiaomi-vayu-lts/droidian-images/releases). Tested with Droidian 101 (patchlevel 2025-11-30 Adapt-3 RC4) 
## Upgrade Droidian 101  
`sudo apt upgrade`   
  
## Install SSH  
`sudo apt install droidian-quirks-devtools adaptation-hybris-devtools openssh-server`  
  
## Point to 102 sources  
`sudo nano /etc/apt/apt.conf.d/90-droidian-snapshot`   
Add one line : `Acquire::Droidian::Version "102";`

`sudo apt update`  

## Install droidian-apex-manager
You can find [here](#easier-procedure-to-avoid-building-and-gui-issues-after-reboot) the procedure to download and install the deb before the upgrade.  
So it not need to build it after upgrade anymore.   

## Upgrade with Software application
I think it is better with the update system of Software application. I used it.  
Go to updates and press the refresh button, and press download or install.  
It will download all new packages and reboot to install the update during boot, and reboot again.  
Now the system is 102 and GUI is broken (due to Halium).  

## Check failed services :  
`systemctl --failed`  
You should have lxc@android.service and lvm  
  
## Solve LVM :  
`sudo systemctl edit lvm2-monitor.service`   
add :  
`[Unit]`  
`After=systemd-tmpfiles-setup.service`  
reload :  
`sudo systemctl daemon-reload`  
  
## Solve lxc@android.service :  
Not need if you install droidian-apex-manager deb before upgrade : [here](#easier-procedure-to-avoid-building-and-gui-issues-after-reboot) 
### Packages need :  
`sudo apt install build-essential zlib1g-dev debhelper python3 dpkg-dev git cmake pkg-config`  
  
### git clone :  
```
mkdir droidian-apex-manager
cd droidian-apex-manager/  
git clone https://github.com/iverbovoy/droidian-apex-manager.git
git switch getprop-default
git branch
```
You may have :  
```
  droidian
* getprop-default
```
`git status`  
you may have :  
```
On branch getprop-default
Your branch is up to date with 'origin/getprop-default'.

nothing to commit, working tree clean
```
  
### make and install : 
``` 
make
sudo make install
```
   
## reboot and test :  
`systemctl --failed`   
You should have no result and the phone will boot to GUI. 
   
Have fun !

## Easier procedure to avoid building and GUI issues after reboot:

You can install a precompiled droidian-apex-manager.deb from our ports [mantainers github](https://github.com/DavidDharma/droidian-apex-manager/releases/download/latest/droidian-apex-manager_1.0.1+git20261127101627.856efa2.droidian_arm64.deb) and hold it with `sudo apt-mark hold droidian-apex-manager`, then edit lvm2-monitor.service BEFORE upgrading through Software app.

This way when you reboot after upgrading and rebooting you can get straight to GUI without needing SSH access to fix these issues.