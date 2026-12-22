# Installation

academia runs on a Linux machine (x86_64) with containerd. You need `ctr`, containerd's own
command, and `sudo` to run it.

## Pull the image

academia's images are in GitHub's container registry. Pull the one for your GPU, and give it the
short name this guide uses:

```bash
sudo ctr -n academia images pull ghcr.io/juanpons/academia:0.10.1
sudo ctr -n academia images tag ghcr.io/juanpons/academia:0.10.1 academia:0.10.1
```

- `academia:0.10.1` is for an Intel Arc GPU, and for the CPU. It is a download of about 2.6 GB.
- For an NVIDIA GPU, write `academia:0.10.1-cuda` wherever this guide says `academia:0.10.1`. It is
  about 2.9 GB.
- `-n academia` is the containerd namespace the image goes into. Any name works; use the same one
  in every command. (drome reads its images from the namespace `drome`.)

Check that the image is there:

```bash
sudo ctr -n academia images ls | grep academia
```

## Build it from source instead

From a clone of academia's repository, as a user in the group `containerd`, with `zstd`
installed. It needs no root and no GPU:

```bash
python3 build.py --namespace academia
```

Add `--variant cuda` for the NVIDIA image. With no `--namespace`, the image goes into `drome`.

## Check the GPU

`academia probe` runs a small computation on the GPU and on the CPU, and exits 0 when they agree.
Give the container your GPU's device file (`/dev/dri/renderD128` for an Intel Arc):

<!-- not run in this form: the device option is the one academia's GPU tests use -->
```bash
sudo ctr -n academia run --rm --device /dev/dri/renderD128 academia:0.10.1 probe academia probe
```

Its last line is a JSON object whose `device` is `xpu:0` (`cuda:0` in the NVIDIA image). Given no
GPU, it exits 1 and says `no xpu device`. Skip this if you train on the CPU.

## Remove it

```bash
sudo ctr -n academia images rm academia:0.10.1 ghcr.io/juanpons/academia:0.10.1
```

Next: [Without drome](Without-drome), to start the server.
