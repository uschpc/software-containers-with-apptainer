# Inspecting container images

Apptainer images can be inspected using the `apptainer inspect` command.

Let's inspect the csvkit image we built previously.

## Metadata labels

Every image will have some basic metadata labels, including when the image was built and which Apptainer version was used.

Inspect the metadata labels for the image:

```
$ apptainer inspect csvkit.sif
org.label-schema.build-arch: amd64
org.label-schema.build-date: Wednesday_9_December_2026_13:34:0_PST
org.label-schema.schema-version: 1.0
org.label-schema.usage: /.singularity.d/runscript.help
org.label-schema.usage.apptainer.runscript.help: /.singularity.d/runscript.help
org.label-schema.usage.apptainer.version: 1.6.0-1.el8
org.label-schema.usage.singularity.deffile.bootstrap: docker
org.label-schema.usage.singularity.deffile.from: python:3.14.10
org.opencontainers.image.architecture: amd64
org.opencontainers.image.base.digest: sha256:91fb53497fc7f9e743f2ca75c2e1f55664f67b579bb9d0989304cc0634c6cbdc
org.opencontainers.image.base.name: docker.io/library/python:3.14.10
org.opencontainers.image.created: 2026-12-09T13:34:00-08:00
```

## Help file

Ideally every image would have a help file with some basic information on the software included and guidance on how to use it, but some images may not have a help file.

Inspect the help file for the image:

```
$ apptainer inspect --helpfile csvkit.sif

Python 3.14.10 with csvkit 2.2.0.
```

## Environment variables

Every image will set a default `PATH`, and some images may add to `PATH` and set additional environment variables.

Inspect the environment variables set when running the container:

```
$ apptainer inspect --environment csvkit.sif

=== /.singularity.d/env/10-docker2singularity.sh ===
#!/bin/sh
export PATH="/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
export LANG="${LANG:-"C.UTF-8"}"
export PYTHON_VERSION="${PYTHON_VERSION:-"3.14.10"}"
export PYTHON_SHA256="${PYTHON_SHA256:-"de414a57119abef52784d8993e341d53aed635fc2b05c2607d9f98a2c5b72032"}"

=== /.singularity.d/env/90-environment.sh ===
#!/bin/sh
# Copyright (c) Contributors to the Apptainer project, established as
#   Apptainer a Series of LF Projects LLC.
#   For website terms of use, trademark policy, privacy policy and other
#   project policies see https://lfprojects.org/policies
# Copyright (c) 2018-2021, Sylabs Inc. All rights reserved.
# This software is licensed under a 3-clause BSD license. Please consult
# https://github.com/apptainer/apptainer/blob/main/LICENSE.md regarding your
# rights to use or distribute this software.

# Custom environment shell code should follow
```

## Runscript

Every image will have a default runscript that opens a shell inside the container, but some images may replace that with a custom script for some workflow.

Inspect the runscript for the image:

```
$ apptainer inspect --runscript csvkit.sif
#!/bin/sh


python
```

## Definition file

Every image will have a definition file, even if it was pulled from a registry.

Inspect the definition file for the image:

```
$ apptainer inspect --deffile csvkit.sif
Bootstrap: docker
From: python:3.14.10


%post

pip install csvkit==2.2.0


%test

python --version
pip list


%runscript

python


%help

Python 3.14.10 with csvkit 2.2.0.
```
