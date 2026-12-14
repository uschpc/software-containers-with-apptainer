# Running containers

Before building custom container images, which is more involved than downloading prebuilt images, let's explore how to run containers. Containers can be run in either interactive or batch modes. Furthermore, various options can be used to isolate or integrate the container with the host system. The container process is like any other Linux process, and we are the same user inside the container as we are outside on the host system. Also keep in mind that the container is immutable (read-only) by default.

There are three commands for running containers:

- `apptainer shell`: run an interactive shell inside the container
- `apptainer exec`: run batch commands inside the container
- `apptainer run`: run an embedded runscript inside the container

We will explore each command as well as commonly used options in the subsections below.

## Running in interactive mode

The general syntax to run an interactive shell inside a container:

```
apptainer shell [options] <image>
```

Using the previously downloaded Python container, run an interactive shell inside the container:

```
$ apptainer shell python.sif
Apptainer>
```

This runs the default shell inside the image and changes our shell prompt from `$` to `Apptainer>`, which indicates that we are operating inside the container. We can then run commands interactively, such as running an interactive Python session:

```
Apptainer> python
Python 3.15.2 (main, Nov 24 2026, 07:44:16) [GCC 14.2.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> 
```

We can then run Python commands interactively. For example:

```
>>> import sys
>>> sys.version
'3.15.2 (main, Nov 24 2026, 07:44:16) [GCC 14.2.0]'
```

Exit Python and then the container:

```
>>> exit
Apptainer> exit
exit
$
```

We are now outside the container and back to the shell on the host system.

## Running in batch mode

The general syntax to run batch commands inside a container:

```
apptainer exec [options] <image> <commands>
```

Run the container in batch mode and print some text:

```
$ apptainer exec python.sif python -c 'print("Hello world")'
Hello world
```

Typically we will have a script to run in batch mode. Create a file named `version.py` with the following content:

```
import sys
print(sys.version)
```

Run the script inside the container in batch mode:

```
$ apptainer exec python.sif python version.py
3.15.2 (main, Nov 24 2026, 07:44:16) [GCC 14.2.0]
```

## Running embedded runscripts

Some container images may have a custom runscript embedded within them that can be run with the `apptainer run` command. This script is a user-defined shell script for running some workflow.

The general syntax to run the embedded runscript:

```
apptainer run [options] <image> [arguments]
```

Run the embedded runscript for the container:

```
$ apptainer run python.sif
Python 3.15.2 (main, Nov 24 2026, 07:44:16) [GCC 14.2.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

In this case, the runscript simply provides a shortcut for opening an interactive Python session.

## Comparing kernel, OS, and user

To explore the concepts from the Apptainer introduction, let's report information on the kernel version, OS version, and running user both outside and inside the container.

First, compare the kernel versions:

```
$ uname -r
4.18.0-553.126.1.el8_10.x86_64

$ apptainer exec python.sif uname -r
4.18.0-553.126.1.el8_10.x86_64
```

The results are the same, because the container uses the kernel from the host system.

Next, compare the OS versions:

```
$ cat /etc/os-release
NAME="Rocky Linux"
VERSION="8.10 (Green Obsidian)"
ID="rocky"
ID_LIKE="rhel centos fedora"
VERSION_ID="8.10"
PLATFORM_ID="platform:el8"
PRETTY_NAME="Rocky Linux 8.10 (Green Obsidian)"
ANSI_COLOR="0;32"
LOGO="fedora-logo-icon"
CPE_NAME="cpe:/o:rocky:rocky:8:GA"
HOME_URL="https://rockylinux.org/"
BUG_REPORT_URL="https://bugs.rockylinux.org/"
SUPPORT_END="2029-05-31"
ROCKY_SUPPORT_PRODUCT="Rocky-Linux-8"
ROCKY_SUPPORT_PRODUCT_VERSION="8.10"
REDHAT_SUPPORT_PRODUCT="Rocky Linux"
REDHAT_SUPPORT_PRODUCT_VERSION="8.10"

$ apptainer exec python.sif cat /etc/os-release
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
NAME="Debian GNU/Linux"
VERSION_ID="13"
VERSION="13 (trixie)"
VERSION_CODENAME=trixie
DEBIAN_VERSION_FULL=13.8
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"
```

In this case, the results are different. The host system uses Rocky Linux whereas the container uses Debian.

Finally, compare running users:

```
$ id -un
ttrojan

$ apptainer exec python.sif id -un
ttrojan
```

The results are the same, because we are the same user inside the container as we are outside the container.

## Container file system

Containers have a unique file system separate from the host system, but at the same time some directories and files inside the container come from the host system.

Look at the root directory inside the container:

```
$ apptainer exec python.sif ls -lh /
total 0
lrwxrwxrwx   1 ttrojan ttrojan    7 Nov  8 12:20 bin -> usr/bin
drwxr-xr-x   2 ttrojan ttrojan    0 Nov  8 12:20 boot
drwxr-xr-x  12 nobody  nogroup 2.7K Nov 18 09:36 dev
lrwxrwxrwx   1 ttrojan ttrojan   36 Dec  4 13:30 environment -> .singularity.d/env/90-environment.sh
drwxr-xr-x   1 ttrojan ttrojan   60 Dec  8 16:59 etc
drwxr-xr-x   2 ttrojan ttrojan    0 Nov  8 12:20 home
drwxr-xr-x   3 ttrojan ttrojan   60 Dec  8 16:59 home1
lrwxrwxrwx   1 ttrojan ttrojan    7 Nov  8 12:20 lib -> usr/lib
lrwxrwxrwx   1 ttrojan ttrojan    9 Nov  8 12:20 lib64 -> usr/lib64
drwxr-xr-x   2 ttrojan ttrojan    0 Nov 22 16:00 media
drwxr-xr-x   2 ttrojan ttrojan    0 Nov 22 16:00 mnt
drwxr-xr-x   2 ttrojan ttrojan    0 Nov 22 16:00 opt
dr-xr-xr-x 435 nobody  nogroup    0 Nov 18 09:27 proc
drwx------   2 ttrojan ttrojan    0 Nov 23 23:41 root
drwxr-xr-x   3 ttrojan ttrojan    0 Nov 23 21:21 run
lrwxrwxrwx   1 ttrojan ttrojan    8 Nov  8 12:20 sbin -> usr/sbin
lrwxrwxrwx   1 ttrojan ttrojan   24 Dec  4 13:30 singularity -> .singularity.d/runscript
drwxr-xr-x   2 ttrojan ttrojan    0 Nov 22 16:00 srv
dr-xr-xr-x  13 nobody  nogroup    0 Nov 18 09:27 sys
drwxrwxrwt  11 nobody  nogroup  260 Dec  8 16:58 tmp
drwxr-xr-x  12 ttrojan ttrojan    0 Nov 22 16:00 usr
drwxr-xr-x  11 ttrojan ttrojan    0 Nov 22 16:00 var
```

Some of the unique directories inside the container:

| Directory | Description                  |
| --------- | ---------------------------- |
| `/bin`    | Command binaries and scripts |
| `/etc`    | System configuration files   |
| `/lib`    | Libraries                    |
| `/opt`    | Add-on software              |
| `/usr`    | Binaries, libraries, etc.    |

Some of the directories and files that come from the host system by default:

| Directory or file  | Description                        |
| ------------------ | ---------------------------------- |
| `/dev`             | Device files                       |
| `/etc/hosts`       | Network hosts configuration        |
| `/etc/resolv.conf` | Domain name resolver configuration |
| `/proc`            | Kernel and process information     |
| `/sys`             | Kernel and system information      |
| `/tmp`             | Temporary files                    |
| `/var/tmp`         | Temporary files                    |
| `$HOME`            | Home directory                     |
| `$PWD`             | Present working directory          |

This provides some integration with the host system by default, such as reading and writing files in our home directory and present working directory. Some of these directories and files are required for containers to work, but others are optional and can be left out for more isolation from the host system, which we will see later.

Note that most of these directories and the files within are read-only by default, so they cannot be modified and new files cannot be added. The exceptions are the temporary files directories, the home directory, and most likely the present working directory.

## Bind mounting directories and files

We can read and write files on the host system inside a container via bind mounting. In addition to the default bind paths listed above, we can use the `--bind/-B` option to add more bind paths to a container.

For example, bind a project directory:

```
$ apptainer exec --bind /project2/ttrojan_123 python.sif ls -ld /project2/ttrojan_123
drwxrws--- 2 ttrojan ttrojan_123 4096 Jul 24  2025 /project2/ttrojan_123
```

It is also possible to change the name of the directory or file when binding. This can be useful in some cases. For example, change the name to `/proj`:

```
$ apptainer exec --bind /project2/ttrojan_123:/proj python.sif ls -ld /proj
drwxrws--- 2 ttrojan ttrojan_123 4096 Jul 24  2025 /proj
```

In this case the `/proj` directory inside the container is mapped to the `/project2/ttrojan_123` directory outside the container.

Multiple bind paths can be separated by a comma. For example, bind both a project and scratch directory:

```
$ apptainer exec --bind /project2/ttrojan_123,/scratch2/ttrojan python.sif ls -ld /scratch2/ttrojan
drwx------ 2 ttrojan ttrojan 2 Dec  4 16:53 /scratch2/ttrojan
```

The default mount option is read/write (rw), but we can change that to read-only (ro) if needed:

```
$ apptainer exec --bind /project2/ttrojan_123:/project2/ttrojan_123:ro python.sif touch /project2/ttrojan_123/test.txt
touch: cannot touch '/project2/ttrojan_123/test.txt': Read-only file system
```

We can also set bind paths with the `APPTAINER_BIND` environment variable instead of the command-line option. For example:

```
$ export APPTAINER_BIND=/project2/ttrojan_123
$ apptainer exec python.sif ls -ld /project2/ttrojan_123
drwxrws--- 2 ttrojan ttrojan_123 4096 Jul 24  2025 /project2/ttrojan_123
```

To clear the bind paths, unset the variable:

```
$ unset APPTAINER_BIND
```

## Accessing GPUs

Graphics processing units (GPUs) are often used for workloads involving visualization, machine learning, and artificial intelligence. Apptainer will not automatically provide access to GPUs on the host system, but fortunately there are options that make it simple.

Use the `--nv` option to access NVIDIA GPUs. If we were on a compute node with an allocated GPU, we could compare the results of the following commands:

```
$ apptainer exec python.sif nvidia-smi -L
FATAL:   "nvidia-smi": executable file not found in $PATH

$ apptainer exec --nv python.sif nvidia-smi -L
GPU 0: Tesla P100-PCIE-16GB (UUID: GPU-a7f78dbd-8e63-b41f-c4f4-78c948ea9cdd)
```

The first command does not find the `nvidia-smi` executable because it has not been made available inside the container. Adding the `--nv` option in the second command makes it available and also makes the GPU available to the container.

In order for the software inside the container to make use of the GPU, the container needs access to the GPU driver on the host system, and the `--nv` option bind mounts the required files from the host system to make that happen.

!!! note "NVIDIA GPU driver version"

    Run the `nvidia-smi` command on nodes with NVIDIA GPUs to see the currently installed GPU driver version. The version may limit what software can be used, so make sure the software installed inside the container is compatible with the driver version.

## Isolating from the host system

We have seen that Apptainer provides some integration with the host system by default, but sometimes we want more isolation from the host system. There are a few options to highlight that provide more isolation.

Use the `--cleanenv/-e` option to minimize the environment variables that are passed to the container. All variables are passed by default, and it is possible that some of them may interfere with software inside the container.

Compare the results of the following commands:

```
$ apptainer exec python.sif printenv | grep SLURM_CPUS_ON_NODE
SLURM_CPUS_ON_NODE=2

$ apptainer exec --cleanenv python.sif printenv | grep SLURM_CPUS_ON_NODE
```

The first command returns the `SLURM_CPUS_ON_NODE` variable and its value, but the second command with the `--cleanenv` option returns nothing because the variable was not passed to the container.

We can combine `--cleanenv` with the `--env` option to pass specific variables:

```
$ apptainer exec --cleanenv --env SLURM_CPUS_ON_NODE=$SLURM_CPUS_ON_NODE python.sif printenv | grep SLURM_CPUS_ON_NODE
SLURM_CPUS_ON_NODE=2
```

!!! note "Slurm environment variables"

    Using the `--cleanenv` option will exclude all `SLURM_*` variables like `SLURM_JOB_ID`, `SLURM_CPUS_ON_NODE`, etc. from the container, so scripts will not be able to make use of them. In this case, use the `--env` option to pass the specific `SLURM_*` variables that are needed.

Use the `--no-home` option to exclude our home directory from the container.

Compare the results of the following commands:

```
$ apptainer exec python.sif ls -lh /home1 | grep ttrojan
drwx------ 23 ttrojan ttrojan 37 Dec 11 12:28 ttrojan

$ apptainer exec --no-home python.sif ls -lh /home1 | grep ttrojan
ls: cannot access '/home1': No such file or directory
```

The first command shows that our home directory is available inside the container, but the second command cannot find it because is not available inside the container.

This option is useful when configuration files or software installed in our home directory may interfere with or influence the behavior of software installed in the container. For example, Python or R packages may be installed in our home directory that we do not want to be available to Python or R inside the container.

!!! note "What if $PWD is in $HOME?"

    The `--no-home` option will not fully exclude our home directory if our present working directory is in our home directory. In this case, the present working directory will still be available inside the container.

!!! note "A shortcut for maximum isolation"

    Use the `--containall/-C` option as a shortcut to maximize isolation from the host system. This option cleans the environment and fully excludes the home directory and present working directory.

## Slurm job scripts

So far we have been running commands interactively within an interactive Slurm job. Here are some example Slurm job scripts for running Apptainer within Slurm batch jobs via `sbatch`.

A basic example:

```bash
#!/bin/bash

#SBATCH --account=<project_id>
#SBATCH --partition=main
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=16G
#SBATCH --time=1:00:00

module purge
module load apptainer

apptainer exec --cleanenv --no-home python.sif python script.py
```

Another example that uses environment variables instead of command-line options:

```bash
#!/bin/bash

#SBATCH --account=<project_id>
#SBATCH --partition=main
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=16G
#SBATCH --time=1:00:00

module purge
module load apptainer

export APPTAINER_CLEANENV=true
export APPTAINER_NO_HOME=true
export APPTAINER_BIND=/project2/ttrojan_123

apptainer exec python.sif python script.py
```

Another example that uses a GPU:

```bash
#!/bin/bash

#SBATCH --account=<project_id>
#SBATCH --partition=gpu
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --gpus-per-task=1
#SBATCH --mem=16G
#SBATCH --time=1:00:00

module purge
module load apptainer

apptainer exec --nv --cleanenv --no-home pytorch.sif python script.py
```
