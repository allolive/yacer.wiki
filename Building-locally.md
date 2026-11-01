A build is CoreELEC's own build with this repository laid over it. The
repository holds only what is added: a build checks out the CoreELEC commit
named in **`coreelec.pin`** from
[allolive/CoreELEC](https://github.com/allolive/CoreELEC), a plain mirror of
`CoreELEC/CoreELEC`, lays this repository over it, and builds the result. The
[GitHub build](https://github.com/allolive/yacer/actions/workflows/yacer-build.yml)
does exactly the same.

## What you need

- A 64-bit Linux PC. Ubuntu 24.04 or newer is what the builds run on.
- **About 120 GB free**: the first build unpacks and compiles every package
  (about 70 GB), and keeps their sources (about 15 GB) and a compiler cache.
- Time: the first build takes several hours. After that, a change to one
  package rebuilds only that package (Kodi alone: about 15 to 20 minutes).
- The build tools:

      sudo apt install bc binutils bzip2 cpio curl device-tree-compiler \
        diffutils default-jre file g++ gawk gcc git gperf gzip help2man \
        java-common libcrypt-dev libncurses-dev libxml-parser-perl lzop make \
        openssh-client openssl libparse-yapp-perl patch patchutils perl \
        python3 python3-dev rdfind rsync sed tar texinfo u-boot-tools unzip \
        wget xfonts-utils xsltproc xz-utils zip zlib1g-dev ccache

  CoreELEC's `scripts/checkdeps` runs at the start of the build and names
  anything still missing.

## Get the sources

Clone both side by side, and put CoreELEC at the pinned commit:

    git clone https://github.com/allolive/yacer CoreELEC-yacer
    git clone https://github.com/allolive/CoreELEC
    git -C CoreELEC fetch origin refs/tags/coreelec-pin/$(cat CoreELEC-yacer/coreelec.pin)
    git -C CoreELEC checkout --detach $(cat CoreELEC-yacer/coreelec.pin)

## Build

From the CoreELEC clone:

    cd CoreELEC
    ../CoreELEC-yacer/scripts/yacer-local.sh apply    # lay this repository over the tree
    TARGET=image ../CoreELEC-yacer/scripts/yacer-build-local.sh

`apply` checks the tree is at the pin and clean where it changes it, and undoes
itself if anything fails. Without `TARGET=image` the build makes only the
update file.

The result is in `CoreELEC/target/`:

- `CoreELEC-Amlogic-no.aarch64-*.tar`: the update. Copy it to a box's `Update`
  share and reboot (see [Install and configure](Install-and-configure#6-updates)).
- `CoreELEC-Amlogic-no.aarch64-*-Generic.img.gz`: the image for a new SD card
  or USB stick, set up for the AM9 Pro (the GitHub build renames it
  `-Ugoos_AM9_Pro.img.gz`).

Each build adds about 4 GB there; delete old ones now and then.

## Change something and rebuild

The files are laid from the `CoreELEC-yacer` working copy, so an edit can be
built before it is committed. Take the old layer out and lay the new one:

    ../CoreELEC-yacer/scripts/yacer-local.sh revert
    ../CoreELEC-yacer/scripts/yacer-local.sh apply
    TARGET=image ../CoreELEC-yacer/scripts/yacer-build-local.sh

Only the packages whose patches changed rebuild. `CLEAN=1` in front of the
build starts from scratch, and `yacer-local.sh status` says whether the tree
has the layer on.

## Where things are

- `patches-yacer/<group>/<package>/`: the patches to each package, filed by
  what they are for; each group's `README.md` says what its patches do.
- `tree-patches/`: the few CoreELEC files that are changed.
- `overlay/`: files added to the CoreELEC tree.
- `coreelec.pin`: the CoreELEC commit the builds use.

The [change list](https://allolive.github.io/yacer/) shows every patch with
its description.

## Back to plain CoreELEC

    ../CoreELEC-yacer/scripts/yacer-local.sh revert

leaves the clone a plain checkout of the mirror again.
