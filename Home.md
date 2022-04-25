# Stardock

Rust toy project to run containers on Starnix, Fuchsia's Linux emulation layer.

Where is the code? [`//src/proc/bin`](https://github.com/fabio-d/fuchsia-stardock/tree/stardock/src/proc/bin) and [`//sdk/fidl/fuchsia.stardock`](https://github.com/fabio-d/fuchsia-stardock/tree/stardock/sdk/fidl/fuchsia.stardock).

<a href="https://raw.githubusercontent.com/wiki/fabio-d/fuchsia-stardock/images/busybox1.png"><img src="https://raw.githubusercontent.com/wiki/fabio-d/fuchsia-stardock/images/busybox1.png" width="30%" title="Busybox" /></a>
<a href="https://raw.githubusercontent.com/wiki/fabio-d/fuchsia-stardock/images/busybox2.png"><img src="https://raw.githubusercontent.com/wiki/fabio-d/fuchsia-stardock/images/busybox2.png" width="30%" title="Busybox (cont.)" /></a>
<a href="https://raw.githubusercontent.com/wiki/fabio-d/fuchsia-stardock/images/debian.png"><img src="https://raw.githubusercontent.com/wiki/fabio-d/fuchsia-stardock/images/debian.png" width="30%" title="Debian" /></a>

<a href="https://raw.githubusercontent.com/wiki/fabio-d/fuchsia-stardock/images/gcc-and-sigsegv.png"><img src="https://raw.githubusercontent.com/wiki/fabio-d/fuchsia-stardock/images/gcc-and-sigsegv.png" width="30%" title="GCC, segmentation fault handler" /></a>
<a href="https://raw.githubusercontent.com/wiki/fabio-d/fuchsia-stardock/images/gcr-and-python.png"><img src="https://raw.githubusercontent.com/wiki/fabio-d/fuchsia-stardock/images/gcr-and-python.png" width="30%" title="iPerf from Google Container Registry, python" /></a>
<a href="https://raw.githubusercontent.com/wiki/fabio-d/fuchsia-stardock/images/gvisor-glibc.png"><img src="https://raw.githubusercontent.com/wiki/fabio-d/fuchsia-stardock/images/gvisor-glibc.png" width="30%" title="gVisor syscalls test pulled from LAN" /></a>

<a href="https://raw.githubusercontent.com/wiki/fabio-d/fuchsia-stardock/images/tty-python.png"><img src="https://raw.githubusercontent.com/wiki/fabio-d/fuchsia-stardock/images/tty-python.png" width="30%" title="Python with TTY forwarding" /></a>
<a href="https://raw.githubusercontent.com/wiki/fabio-d/fuchsia-stardock/images/tty-bash.png"><img src="https://raw.githubusercontent.com/wiki/fabio-d/fuchsia-stardock/images/tty-bash.png" width="30%" title="bash with TTY forwarding" /></a>
<a href="https://raw.githubusercontent.com/wiki/fabio-d/fuchsia-stardock/images/tty-busybox-vi.png"><img src="https://raw.githubusercontent.com/wiki/fabio-d/fuchsia-stardock/images/tty-busybox-vi.png" width="30%" title="Busybox's vi text editor" /></a>

## Installation

Stardock must be built as part of the OS (refer to [this link](https://fuchsia.dev/fuchsia-src/get-started) for detailed instructions on how to build Fuchsia):

1. Download Fuchsia source code using the official instructions (the official scripts will download more data than a simple `git clone`).
2. Before configuring the build with `fx set`, checkout this repository instead of the official one:

```shell
cd /path/to/repo/fuchsia
git remote add fuchsia-stardock https://github.com/fabio-d/fuchsia-stardock.git
git fetch fuchsia-stardock
git switch stardock
fx sync-from-stem  # this is necessary to align other repositories to stardock's git tree
```

3. Configure the build with `fx set workstation.x64 --with //src/proc/bin/stardock` (keep in mind that Starnix will only compile on x64, and so does stardock).
4. Build everything with `fx build` (this takes ~30 minutes on my laptop and more than 100 GB).
5. Launch the Fuchsia emulator (`fx vdl start -P -N`), then run `stardock --help` in its terminal.

## Architecture

Stardock consists of two separate Rust programs:
* The `stardock_manager` component (spawned by Fuchsia's component manager).
* Its client, the `stardock` command-line program.

### The stardock manager

The `stardock_manager` component receives two capabilities through the component manager:
* persistent storage (i.e. a handle to the `/data/persistent/stardock_manager:0/data/` directory).
* starnix runner (i.e. the capability to launch starnix-based components).

It exposes the `fuchsia.stardock.Manager` service, for the `stardock` program to connect to.

It also interacts with the component manager to spawn further components:
* it uses the `fuchsia.component.Realm` protocol to start one component for each container
* it offers the `fuchsia.sys2.ComponentResolver` protocol, to generate components at run-time (by responding to `stardock://<CONTAINER-ID>` URLs with manifests generated on the fly).

### The command-line client

The command line client simply parses its arguments and relays commands to the `stardock_manager` using the FIDL protocol.

A notable feature of the client is its role in the "pull" (i.e. download) process: it is the client who talks to the `fuchsia.net.http.Loader` service to obtain resources from the Docker Hub on behalf of the manager. This is probably more complicated than it has to be, but it is fun to pass handles over FIDL, therefore... why not? ;)

### Starnix and image layers

Behind the scenes, docker containers are a collection of `.tar.gz` files (one for each layer) and metadata.

Starnix was modified to make it possible to directly mount `.tar` archives, that appear to the programs running in the container as a native file-system (this is the same approach that Starnix currently uses to mount ext4 Android images). In order to start `busybox` and glibc-based programs, a few extra syscalls (that are not supported upstream) have also been implemented.

## Limitations / To-Do

This is a toy project, still far from being complete, but already useful to try several Linux programs on Starnix.

Non-exhaustive list of missing features:

* Containers' root filesystem is read-only (i.e. you can only write files in their `/tmp` directory).
* Unlike images, containers do not persist after restarting the `stardock_manager` component.
* Only [V2 manifests](https://docs.docker.com/registry/spec/manifest-v2-2/) are supported: old V1 images cannot be pulled.
* The local registry is only partially implemented:
  * When you create a new container from an image that was already pulled, the manifest will always be redownloaded; conversely, its blobs will not be downloaded again.
  * You cannot refer to local images using their digest.
  * Commands to manage local images and containers (list/delete/tag/...) are not available.
* No networking (because Starnix does not implement `AF_INET` sockets yet).
* No volumes.
