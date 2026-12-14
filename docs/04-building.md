# Building custom container images

Sometimes prebuilt container images do not exist for our use case, or they may exist in some form but are not exactly what we want, or we simply prefer to build from scratch. In these cases we will need to build a custom container image. The recommended approach is to build in batch mode with a definition file (i.e., the build recipe). It is also possible to build in interactive mode with a sandbox, which can be useful for development purposes, but using a definition file is better because it documents the build process and enables reproducible builds (or at least near-reproducible builds).

## Building in batch mode with definition files

The basic workflow for building images in batch mode looks like the following:

```mermaid
flowchart TB
  A["Create or modify definition file"] --> B["Build image using definition file"]
  B --> C{"Build successful?"}
  C -- No --> A
  C -- Yes --> D["Test image"]
  D --> E{"Tests successful?"}
  E -- No --> A
  E -- Yes --> F["Image ready"]
```

A definition file is a recipe for building a container image. It has different sections for different purposes. The structure of a typical definition file looks like the following (assuming the base image is from a registry like Docker Hub):

```
Bootstrap: <agent>
From: <registry>/<namespace>/<container>:<tag>@<digest>


%files

Copy files from the host system into the container image


%post

Install software, write configuration files, etc.


%environment

Define environment variables to set at run time


%test

Run commands to validate build process


%runscript

Run commands when the apptainer run command is used


%labels

Add metadata labels (key-value pairs)


%help

Describe the container image and its intended use
```

The header section specifies the base image to start with, which could be from a registry or a local image file. That base image could be a minimal image for a Linux OS (e.g., Debian) or it could be a fuller image with some required software already installed. The additional sections are for installing software, adding files, setting environment variables, etc.

!!! note "Can Dockerfiles be used instead?"

    An Apptainer definition file is similar to a Dockerfile (the build recipe for Docker images) but the structure and syntax are different. Beginning with version 1.5.0, Apptainer can build an image using a Dockerfile.

Let's start with a relatively simple example using Python. The following definition file uses a Docker Official Image for Python from Docker Hub as the base image and then installs the Python package csvkit on top of that:

```bash
Bootstrap: docker # (1)!
From: python:3.14.10


%post # (2)!

pip install csvkit==2.2.0


%test # (3)!

python --version
pip list


%runscript # (4)!

python


%help # (5)!

Python 3.14.10 with csvkit 2.2.0.
```

1. The header, including the Bootstrap and From fields, is required. All sections below the header are optional. In this example the base image is the Docker Official Image for Python 3.14.10 from Docker Hub.

2. The post section is for installing software, writing configuration files, etc. In this example we install the csvkit package via Python's pip package manager.

3. The test section is for running commands to validate the build process. In this example we check the Python version and list of Python packages installed.

4. The runscript section defines the commands to run for the `apptainer run` command. In this example we provide a shortcut to opening an interactive Python session.

5. The help section describes the container image and how to use it. In this example we document the Python and csvkit versions.

The benefit of starting with an existing Python image is that we do not have to spend time installing Python (and figuring out how to install Python).

Save this content to a file named `csvkit.def` and then build the image (output not shown here):

```
$ apptainer build csvkit.sif csvkit.def
```

Output and error messages print to the screen as the build proceeds. If the build is successful, a `csvkit.sif` image file will be created in the current working directory.

!!! note "What is fakeroot?"

    Apptainer enables unprivileged builds via the libfakeroot library. This provides a fake root (superuser) environment in which to build the image. Output messages may mention fakeroot, which is expected.

!!! note "Warnings about xattrs support"

    Warning messages like the following may appear when building images: "destination filesystem does not support xattrs". These warnings can be safely ignored.

Let's look at another relatively simple example but this time start with a minimal Linux OS as the base image. The following definition file uses a Docker Official Image for Debian from Docker Hub as the base image and then installs the GCC family of compilers on top of that:

```
Bootstrap: docker
From: debian:13


%post

apt-get -y update
apt-get -y upgrade
apt-get -y install gcc g++ gfortran


%test

gcc --version
g++ --version
gfortran --version


%help

Debian 13 with GCC 14.2.
```

In this case we are installing software from the OS package repository, using Debian's APT package manager.

Save this content to a file named `gcc.def` and then build the image (output not shown here):

```
$ apptainer build gcc.sif gcc.def
```

Output and error messages print to the screen as the build proceeds. If the build is successful, a `gcc.sif` image file will be created in the current working directory.

!!! note "Choosing a Linux OS"

    Container images typically use Debian or Ubuntu as the Linux OS. Debian is a good default choice. Another option is the minimal Alpine Linux, but it is not compatible with some software applications.

There may be times when we need to use a local image file as the base image. Let's use the Python image we were working with previously and install the csvkit package on top of that. The definition file would look something like the following:

```
Bootstrap: localimage
From: /project2/ttrojan_123/apptainer/python.sif


%post

pip install csvkit==2.2.0


%test

python --version
pip list


%runscript

python


%help

csvkit 2.2.0.
```

The main difference in this case is the required header section: the `Bootstrap` value changes from `docker` to `localimage` and the `From` value changes from the registry image info to the local image file path.

## Building in interactive mode with a sandbox

Sometimes building an image interactively is useful. The primary use case is for troubleshooting build issues, especially for long-running builds. In batch mode the build has to start over again from the beginning, so interactive mode can save time when troubleshooting build failures. It is a good practice to keep track of the commands that are run and develop a definition file in parallel so that the image can be more easily reproduced in batch mode at a later time as needed.

Building in interactive mode uses a sandbox, which is a directory structure on a local host file system that mimics the root file system of a Linux OS. A disadvantage of using a sandbox is that thousands of files will be created within the directory structure, which may slow things down depending on the host file system used.

Create a container sandbox:

```
$ apptainer build --sandbox sandbox/ docker://debian:13
INFO:    Starting build...
INFO:    Fetching OCI image...
47.1MiB / 47.1MiB [==============================================] 100 %0s
INFO:    Extracting OCI image...
INFO:    Inserting Apptainer configuration...
INFO:    Creating sandbox directory...
INFO:    Build complete: sandbox/
```

This creates a subdirectory named `sandbox` and installs the container files there. The subdirectory can be renamed or copied and the sandbox will continue to work. In this case, we are starting with a Debian image from Docker Hub, but we could also specify the path to a local image file instead.

Open a shell inside the container sandbox:

```
$ apptainer shell --fakeroot --writable sandbox/
INFO:    User not listed in /etc/subuid, trying root-mapped namespace
INFO:    Using fakeroot command combined with root-mapped namespace
Apptainer>
```

We need to use the `--fakeroot` and `--writable` options in order to create and modify files in the sandbox. Without these options we would be running in a read-only mode.

As a test, install the python3 package using the OS package manager. First update the package list and upgrade installed packages, and then install python3 (output not shown here):

```
Apptainer> apt-get -y update
Apptainer> apt-get -y upgrade
Apptainer> apt-get -y install python3
Apptainer> python3 --version
Apptainer> exit
$
```

We can also create an image file based on the sandbox:

```
$ apptainer build sandbox.sif sandbox/
INFO:    Starting build...
INFO:    Extracting local image...
INFO:    Creating SIF file...
[================================================================] 100 %0s
INFO:    Build complete: sandbox.sif
```

!!! note "An alternative using a writable overlay"

    Another option for building containers interactively is to use a writable overlay. This allows an image to be modified by saving the changes in a persistent overlay layer. The advantage of this approach is using a single image file and avoiding the creation of thousands of files on the local host file system. Learn more about overlays in the official Apptainer docs: [Persistent overlays](https://apptainer.org/docs/user/latest/persistent_overlays.html)

!!! note "Development vs. production containers"

    Some containers are intended for development purposes: an environment for developing and testing software. One example is a container with compilers, build tools, and other dependencies needed to build an application but the application is built outside the container. Another example is a Python or R container where Python or R packages are installed outside the container. These images are useful in a development context because we can avoid constantly rebuilding an image.

    Other containers are intended for production purposes: an environment for deploying stable, reliable software. For research computing, these are images intended for reproducing research results. For example, a Python or R container with all required packages included. These images typically only need the run-time dependencies and not the build-time dependencies.
