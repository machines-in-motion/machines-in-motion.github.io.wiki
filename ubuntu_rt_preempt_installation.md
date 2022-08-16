# Setup the official Ubuntu image

Git clone the [Ubuntu installation scripts repo](https://github.com/machines-in-motion/ubuntu_installation_scripts)

```bash
cd official
sudo ./setup_ubuntu
# possible arguments are displayed, for example
sudo ./setup_ubuntu install all
```

# Installation of the rt-preempt patch

```bash
cd rt-preempt/ubuntu----/
sudo bash enable_kernel_sources.sh
sudo bash install_rt_preempt_kernel.sh
```
WARNING: If at any point the installation fails, running the bash file above again will NOT work. Instead, (after you fixed the issues) run each line in the bash file manually (with sudo) from where it stopped. While doing everything manually, also make sure you're in the correct directory as the bash file would cd into some other directories in the process.

After running the bash file, at some point you will be asked if you want to keep the local configuration, press Enter to continue.
After this, you will be asked to edit the config file, follow the instruction written [here](https://github.com/machines-in-motion/ubuntu_installation_scripts/blob/f0970e3c374f35584ad32400150e25af7e7da536/rt-preempt/ubuntu20.04/install_rt_preempt_kernel.sh#L51).
Save your changes to the ".config" file (default name) and exit the prompt.

If for some reason, the kernel does not build, check if the following two lines edited the config file correctly:
```bash
scripts/config --disable SYSTEM_TRUSTED_KEYS
scripts/config --disable SYSTEM_REVOCATION_KEYS
```
Double check this in the ```.config``` file located in ```~/Downloads/rt_preempt_kernel_install/linux-$VERSION_MAJOR.$VERSION_SECOND``` to make sure the following variables are either commented out or set to blank strings, hence
```
# CONFIG_SYSTEM_TRUSTED_KEYS is not set
# CONFIG_SYSTEM_REVOCATION_KEYS is not set
```
or
```
CONFIG_SYSTEM_TRUSTED_KEYS=""
CONFIG_SYSTEM_REVOCATION_KEYS=""
```
More information [here](https://askubuntu.com/a/1329625).

Finally, if everything was correctly installed but the kernel does not load after the grub menu. Try to de-activate the secure boot in the bios.



