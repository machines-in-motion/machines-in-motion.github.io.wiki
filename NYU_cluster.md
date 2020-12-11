# Greene HPC cluster

You can find NYU's documentation [here](https://sites.google.com/a/nyu.edu/nyu-hpc/systems/greene-cluster). Click [Here](https://sites.google.com/a/nyu.edu/nyu-hpc/documentation/getting-and-renewing-accounts) to request an account.

### Accessing the cluster

If you are connected to the NYU network,you can ssh to the clusters directly:


```sh
ssh <NYU_NetID>@greene.hpc.nyu.edu
```
 
Otherwise you need to go through the special gateway server.



```sh
ssh <NYU_NetID>@gw.hpc.nyu.edu
ssh <NYU_NetID>@greene.hpc.nyu.edu
```
 
You can set up a ssh tunnel by following this [documentation](https://sites.google.com/a/nyu.edu/nyu-hpc/documentation/hpc-access)


### Set up conda
```sh
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```

When it asks whether to put Miniconda to your .bashrc, say yes.
```sh
Do you wish the installer to prepend the Miniconda install location
to PATH in your /home/<netid>/.bashrc ? [yes|no]
```
Then,  Log out and log in again or `source .barshrc`. Conda should be available. You can try `which conda`

Learn how to manage conda environments [here](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html)

On Prince cluster, I noticed that `conda activate myenv` needs to be replace by `source actuvate myenv` in slurm scripts.

### Launch jobs
- Slurm Tutorial
- Link to Dask

### Run demo

- Link to solo12 Demo