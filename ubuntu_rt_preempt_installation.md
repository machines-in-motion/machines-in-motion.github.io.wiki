# Install the official Ubuntu image

Git clone the [Ubuntu installation scripts repo](https://github.com/machines-in-motion/ubuntu_installation_scripts) and then run the following commands

```bash
cd official
sudo ./setup_ubuntu
# possible arguments are displayed, for example, installing all dependencies and tools via
sudo ./setup_ubuntu install all
```
The ```setup_ubuntu``` script has several installation options; namely ```[core|ros|laas|utils|all-code|all]```. We recommend the ```all``` option. If you decide to install the dependencies separately, always proceed in the order: ```core```, ```ros```, ```laas```, ```utils```. If you install with the ```laas``` option first, ros packages will not be installed correctly with the ```ros```option later.

At the time of writing, part of the LAAS package installation script is broken. However, Pinocchio will be installed correctly. 

# Install the preempt-rt patch
To do hardware experiments with ```dynamic_graph_head```, you will need patch your Ubuntu kernel with the preempt-rt patch. To do this, follow the following instructions.

First, check your Ubuntu kernel version
```bash
uname -r
```
Then, go to the [preempt-rt page](https://wiki.linuxfoundation.org/realtime/preempt_rt_versions) to find the patch version for your kernel. Now, you will need to update the installation script accordingly.
```bash
cd rt-preempt/ubuntu20.04/ # choose your Ubuntu version, we strongly recommend 20.04
```
Use your favorite editor to update the bash file ```install_rt_preempt_kernel.sh```. For Ubuntu 20.04.4 LTS, the corresponding preempt-rt patch should have the following version information
```
VERSION_MAJOR=5
VERSION_SECOND=14
VERSION_MINOR=2
VERSION=$VERSION_MAJOR.$VERSION_SECOND.$VERSION_MINOR
VERSION_PATCH=$VERSION-rt21
```

Then, run the following commands 
```bash
sudo ./enable_kernel_sources.sh
sudo ./install_rt_preempt_kernel.sh
```
After running the bash file, at some point you will be asked if you want to keep the local configuration, press Enter to continue.
After this, you will be asked to edit the config file, follow the instruction written [here](https://github.com/machines-in-motion/ubuntu_installation_scripts/blob/f0970e3c374f35584ad32400150e25af7e7da536/rt-preempt/ubuntu20.04/install_rt_preempt_kernel.sh#L51).
Save your changes to the ".config" file (default name) and exit the prompt.

The script will then start compiling the kernel and install it.

# Trouble Shooting

- If at any point the installation fails and you need to re-run the installation script, remove the files the script created
```bash
sudo rm -rf /root/Downloads/rt_preempt_kernel_install
```

- If the compilation process gets stuck without any warnings/errors, you can try an alternative compilation command 
```bash
make -j$(nproc) deb-pkg
```

- If for some reason, the kernel does not build, check if the following two lines edited the config file correctly:
```bash
scripts/config --disable SYSTEM_TRUSTED_KEYS
scripts/config --disable SYSTEM_REVOCATION_KEYS
```
Double check this in the ```.config``` file located in ```/root/Downloads/rt_preempt_kernel_install/linux-$VERSION_MAJOR.$VERSION_SECOND``` to make sure the following variables are set to blank strings, hence
```
CONFIG_SYSTEM_TRUSTED_KEYS=""
CONFIG_SYSTEM_REVOCATION_KEYS=""
```
More information [here](https://askubuntu.com/a/1329625). 
If this is not properly set and you decide to manually edit it, don't re-run the installing script from the start. Instead, start from the line of compilation, it should either be ```make deb-pkg``` or ```make-kpkg```

- If the patched kernel is compiled, yet the installation script shows a file not found error, it may have the wrong file name. In this case, install the following compiled files manually
```bash
sudo -s
cd /root/Downloads/rt_preempt_kernel_install/linux-$VERSION_PATCH 
# the following files may have different names, change them accordingly
sudo dpkg -i ../linux-headers-$VERSION_PATCH... .deb 
sudo dpkg -i ../linux-image-$VERSION_PATCH... .deb
sudo dpkg -i ../linux-libc-dev_$VERSION_PATCH... .deb
```

- If everything was correctly installed but the kernel does not load after the grub menu, deactivate secure boot in the BIOS.
