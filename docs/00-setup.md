# Tutorial setup

This tutorial exclusively uses the command line.

First, log in to a CARC HPC cluster and open a shell. For example, log in to the Discovery cluster via SSH in a terminal:

```
ssh <username>@discovery.usc.edu
```

Then, request resources on a compute node via `salloc`. For example:

```
salloc --cpus-per-task=2 --mem=8G --time=2:00:00
```

This small amount of resources is sufficient for the purposes of this tutorial.

Finally, create and use a working directory for the tutorial. For example:

```
mkdir apptainer-tutorial
cd apptainer-tutorial
```
