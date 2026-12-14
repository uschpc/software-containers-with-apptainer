# Downloading prebuilt container images

There are a few ways to acquire container images:

- Pull (download) prebuilt images from container registries
- Download prebuilt images from software websites
- Build custom images

Downloading images is easier than building custom images, and most prebuilt images that we will want to use are stored in registries, so let's focus on pulling images first.

## Pulling prebuilt container images

Apptainer can pull container images from various registries such as:

- [Docker Hub](https://hub.docker.com)
- [NVIDIA NGC](https://catalog.ngc.nvidia.com)
- [BioContainers](https://biocontainers.pro)
- [Dockstore](https://www.dockstore.org)

Let's start by pulling a Docker Official Image for the Python programming language from Docker Hub:

```
$ apptainer pull docker://python:latest
INFO:    Converting OCI blobs to SIF format
INFO:    Starting build...
INFO:    Fetching OCI image...
64.7MiB / 64.7MiB [==============================================] 100 % 38.7 MiB/s 0s
47.1MiB / 47.1MiB [==============================================] 100 % 38.7 MiB/s 0s
226.4MiB / 226.4MiB [============================================] 100 % 38.7 MiB/s 0s
5.8MiB / 5.8MiB [================================================] 100 % 38.7 MiB/s 0s
24.5MiB / 24.5MiB [==============================================] 100 % 38.7 MiB/s 0s
31.3MiB / 31.3MiB [==============================================] 100 % 38.7 MiB/s 0s
INFO:    Extracting OCI image...
INFO:    Inserting Apptainer configuration...
INFO:    Creating SIF file...
[================================================================] 100 % 0s
```

!!! note "Warnings about xattrs support"

    Warning messages like the following may appear when pulling images: "destination filesystem does not support xattrs". These warnings can be safely ignored.

The `apptainer pull` command syntax has a few elements:

- Registry name (`docker`)
- Repository name (none in this case)
- Image name (`python`)
- Image tag (`latest`)

The Docker Hub page for these images is [here](https://hub.docker.com/_/python). It includes some documentation for the images and lists the available image tags.

This pull command downloads the Docker image, converts it to an Apptainer image, and then stores the resulting SIF file in the current working directory. By default, the image file name is `python_latest.sif` (in general, `name_tag.sif`), but we can rename the file after downloading. We can also specify the file name when pulling (e.g., `apptainer pull python.sif docker://python:latest`).

Let's rename it for simplicity:

```
mv python_latest.sif python.sif
```

To pull a specific version of Python, change the image tag. For example:

```
$ apptainer pull docker://python:3.14.10
INFO:    Converting OCI blobs to SIF format
INFO:    Starting build...
INFO:    Fetching OCI image...
64.7MiB / 64.7MiB [==============================================] 100 % 38.7 MiB/s 0s
47.1MiB / 47.1MiB [==============================================] 100 % 38.7 MiB/s 0s
226.4MiB / 226.4MiB [============================================] 100 % 38.7 MiB/s 0s
5.8MiB / 5.8MiB [================================================] 100 % 38.7 MiB/s 0s
24.5MiB / 24.5MiB [==============================================] 100 % 38.7 MiB/s 0s
31.3MiB / 31.3MiB [==============================================] 100 % 38.7 MiB/s 0s
INFO:    Extracting OCI image...
INFO:    Inserting Apptainer configuration...
INFO:    Creating SIF file...
[================================================================] 100 % 0s
```

Because these Python images are Docker Official Images, there is no repository name needed in the syntax. Now let's look at an example that requires a repository name, which will be an organization or user name. The Rocker organization publishes Docker images for the R programming language on Docker Hub, so let's pull one of their images:

```
$ apptainer pull docker://rocker/r-ver:4.6.2
INFO:    Converting OCI blobs to SIF format
INFO:    Starting build...
INFO:    Fetching OCI image...
28.4MiB / 28.4MiB [==============================================] 100 % 56.9 MiB/s 0s
293.7MiB / 293.7MiB [============================================] 100 % 56.9 MiB/s 0s
27.2MiB / 27.2MiB [==============================================] 100 % 56.9 MiB/s 0s
INFO:    Extracting OCI image...
INFO:    Inserting Apptainer configuration...
INFO:    Creating SIF file...
[================================================================] 100 % 0s
```

- Registry name (`docker`)
- Repository name (`rocker`)
- Image name (`r-ver`)
- Image tag (`4.6.2`)

The Docker Hub page for the Rocker organization is [here](https://hub.docker.com/r/rocker), and the page for the `r-ver` images is [here](https://hub.docker.com/r/rocker/r-ver).

We can find and pull other images by searching keywords on Docker Hub, identifying the repository name, image name, and image tag, and then using those with the pull command.

## Limited /tmp space

Apptainer uses /tmp space by default for temporary files when pulling and building images. For large images, the /tmp space may be too small, which causes the pull command to fail. Examples include CUDA, PyTorch, and other images intended for use with GPUs.

The /tmp space on compute nodes is actually in memory, so the size is limited by the Slurm job's memory request. If a pull or build fails because of this, we can start a new job and request more memory.

Alternatively, we can change Apptainer's temporary files location to one of our directories by setting the `APPTAINER_TMPDIR` environment variable. For example, we can use our scratch directory:

```
$ mkdir /scratch2/$USER/apptainer/tmp
$ export APPTAINER_TMPDIR=/scratch2/$USER/apptainer/tmp
```

We can add the export line to our `~/.bashrc` file to automatically set it every time we log in.

However, note that the pull command will take longer to complete, because it is using a network file system instead of local memory for temporary files.

Furthermore, note that in some cases we may need to both increase the job's memory request and set `APPTAINER_TMPDIR`.

To revert to the default, unset the variable:

```
$ unset APPTAINER_TMPDIR
```

## Container image cache

Apptainer caches images in our home directory at `~/.apptainer/cache` by default when we pull them, which of course uses up our limited storage space. The purpose of the cache is to avoid downloading the same image again and again, which is useful when we frequently pull images as part of a workflow or when building custom images. However, the cache can become problematic, because pulling large images can push us closer to the quota limit for our home directory or fail because there is not enough space left to complete the pull.

We can inspect and clean the cache using the `apptainer cache` command.

Summarize the cache:

```
$ apptainer cache list
There are 4 container file(s) using 1.43 GiB and 40 oci blob file(s) using 4.22 GiB of space
Total space used: 5.64 GiB
```

Clean the cache:

```
$ apptainer cache clean
This will delete everything in your cache (containers from all sources and OCI blobs).
Hint: You can see exactly what would be deleted by canceling and using the --dry-run option.
Do you want to continue? [y/N]
```

We can also change Apptainer's cache location to another directory with a larger quota by setting the `APPTAINER_CACHEDIR` environment variable. For example, we can use our scratch directory:

```
$ mkdir /scratch2/$USER/apptainer/cache
$ export APPTAINER_CACHEDIR=/scratch2/$USER/apptainer/cache
```

We can add the export line to our `~/.bashrc` file to automatically set it every time we log in.

To revert to the default, unset the variable:

```
$ unset APPTAINER_CACHEDIR
```
