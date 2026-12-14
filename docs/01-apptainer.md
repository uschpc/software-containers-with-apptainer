# Introducing Apptainer

[Apptainer](https://apptainer.org) is a software container engine designed for shared Linux systems like HPC clusters and for research computing. Let's briefly explore software containers generally before exploring Apptainer specifically.

## What is a software container?

A software container is a type of software environment that bundles one or more applications and all dependencies and provides a custom user space isolated from the host system.

The following diagrams depict a generic container and an example container for Python:

```mermaid
flowchart TB
  subgraph C2["Python container"]
    A2["Python"]
    L2["libffi, libssl, libzstd, etc."]
    O2["Debian"]
  end

  A2 --> L2
  L2 --> O2

  subgraph C1["Container"]
    A1["Applications"]
    L1["Libraries"]
    O1["Operating system"]
  end

  A1 --> L1
  L1 --> O1
```

For a more technical definition, a software container is virtualization at the operating system level with isolation at the process level on the host system. A container process has a custom user space isolated from the host system but still depends on the kernel from the host system, which manages system resources and provides an interface between applications and hardware.

On CARC HPC clusters, the host system uses the Rocky Linux operating system but our container can utilize the user-space components of the Debian operating system, for example.

The following diagram depicts the container process in the context of the host system:

```mermaid
flowchart TB
  subgraph Host["Host system"]
    subgraph A["Container"]
      App["Running app"]
      Deps["Other apps, libraries, OS"]
      App -->|Depends on| Deps
    end

    Image["Container image<br/><br/>File storing apps, libraries, OS"]
    Engine["Container engine<br/><br/>Runs and manages containers"]
    Kernel["Host kernel<br/><br/>Manages processes, memory, networking, files"]
    Hardware["Hardware<br/><br/>CPU, memory, storage, GPU"]

    Image -->|"Runs as"| A
    Engine -->|"Manages"| A
    App -->|"System calls"| Kernel
    Kernel --> Hardware
  end
```

!!! note "Key terms and definitions"

    - **container image** &mdash; file encapsulating a software environment
    - **container** &mdash; running instance of a container image
    - **container engine** &mdash; application that downloads, builds, and runs container images
    - **host system** &mdash; operating system that runs the container engine
    - **container registry** &mdash; catalog of container images
    - **bind mount** &mdash; host directory or file made accessible inside a container
    - **definition file** &mdash; build recipe for a container image

!!! note "Application performance"

    It is important to note that containers do not incur a performance penalty. The performance of containerized applications is comparable to performance of native applications. Container performance could even be better than native performance.

## What do software containers enable?

Containers make the following possible for software environments:

- **Isolation** from the host system
- **Portability** across systems
- **Shareability** among users
- **Stability** over time
- **Reproducibility** over time
- **Security** on shared systems

These properties motivate the use of containers. Isolation provides more flexibility in constructing software environments. The ability to port, share, and stabilize a software environment significantly reduces the time needed to install and maintain software across computing systems. For research computing, these properties are critical for reproducibility of research results.

## Diverse container ecosystem

The container ecosystem is diverse. Here are the core components and some examples of associated tools:

- Container image formats
    - Docker
    - Open Container Initiative (OCI)
    - Singularity Image Format (SIF)
- Container engines
    - Docker
    - Podman
    - Apptainer
- Container registries
    - Docker Hub
    - NVIDIA NGC
    - BioContainers

## Apptainer container engine

For research computing on HPC clusters, Apptainer is the most widely adopted container engine for a few reasons:

- Designed for shared Linux systems like HPC clusters
- Supports unprivileged build and run processes
- Designed for research computing workloads
- Defaults to some integration with the host system

Docker is a widely used container engine but it is typically not supported on HPC clusters for security reasons. Furthermore, it is designed for running persistent services like web apps or databases and not necessarily research computing workloads. Fortunately, as we will see later, it is easy to convert a Docker image to an Apptainer image and then run it with Apptainer.

Apptainer is an open-source project and affiliated with the [Linux Foundation](https://hpsf.io/projects/apptainer/). It was originally developed under the name Singularity and uses the Singularity Image Format (SIF). An Apptainer container image is a single, compressed file with a `.sif` file extension.

## Accessing Apptainer on CARC HPC clusters

CARC installs official unprivileged builds of Apptainer, which can be accessed on CARC HPC clusters via the software module system. Multiple versions are available at any given time, and we typically want to use the latest version available.

Check which versions are available:

```
$ module spider apptainer

----------------------------------------------------------------------------
  apptainer:
----------------------------------------------------------------------------
     Versions:
        apptainer/1.3.6
        apptainer/1.4.5
        apptainer/1.5.0
        apptainer/1.5.1
        apptainer/1.5.2
        apptainer/1.5.3
        apptainer/1.5.4
        apptainer/1.5.5
        apptainer/1.6.0

----------------------------------------------------------------------------
  For detailed information about a specific "apptainer" package (including how to load the modules) use the module's full name.
  Note that names that have a trailing (E) are extensions provided by other modules.
  For example:

     $ module spider apptainer/1.6.0
----------------------------------------------------------------------------
```

Load the latest version of the Apptainer software module:

```
$ module purge
$ module load apptainer
```

Check which version is currently loaded:

```
$ module list

Currently Loaded Modules:
  1) apptainer/1.6.0
```

Run a simple test to verify that Apptainer is available to use:

```
$ apptainer version
1.6.0-1.el8
```

Load a specific version of the Apptainer software module by adding a full version number (e.g., 1.4.5):

```
$ module purge
$ module load apptainer/1.4.5
```

Load a specific minor version of the Apptainer software module by adding a minor version number (e.g., 1.5):

```
$ module purge
$ module load apptainer/1.5
```

This will load the latest available patch release for that minor version (e.g., 1.5.5 if that is the latest available). The advantage of this approach is maintaining stability of the Apptainer minor version while always using the latest patch release.

Let's use the latest Apptainer version for the rest of the tutorial:

```
$ module purge
$ module load apptainer
```

!!! info "Apptainer usage and options"

    To view the Apptainer help page on the command line, run the `apptainer help` command. It lists usage information, options, and available subcommands. Each subcommand also has its own help page.
