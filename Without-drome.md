# Without drome

academia's server, `academia serve`, runs in a container of the image. It needs two folders on
your machine:

- **state**, where it keeps its runs, checkpoints and artifacts;
- **files**, where you put the files it reads. It writes the weights it makes under `out/` there.

```bash
mkdir -p ~/academia/state ~/academia/files
```

## Start the server

<!-- not run in this form: put together from academia's README and the options its tests use -->

**On the CPU.** Slow, but it needs nothing more:

```bash
sudo ctr -n academia run --rm --net-host \
  --mount type=bind,src=$HOME/academia/state,dst=/state,options=rbind:rw \
  --mount type=bind,src=$HOME/academia/files,dst=/files,options=rbind:rw \
  academia:0.10.1 academia-serve \
  academia serve --http 127.0.0.1:8771 --state /state --files /files --device cpu
```

**On an Intel Arc GPU.** Give the container the GPU's device file, and leave out `--device`.
The server then takes the first GPU it finds, `xpu:0`:

```bash
sudo ctr -n academia run --rm --net-host \
  --device /dev/dri/renderD128 \
  --mount type=bind,src=$HOME/academia/state,dst=/state,options=rbind:rw \
  --mount type=bind,src=$HOME/academia/files,dst=/files,options=rbind:rw \
  academia:0.10.1 academia-serve \
  academia serve --http 127.0.0.1:8771 --state /state --files /files
```

Once it answers, it writes this line:

```
academia serve: MCP at http://127.0.0.1:8771/mcp
```

Leave it running in its own terminal. It ends within 5 seconds of SIGTERM. From another terminal
(not run; `ctr`'s own command, which sends SIGTERM):

```bash
sudo ctr -n academia tasks kill academia-serve
```

- `--http` is the address it listens at. `127.0.0.1` keeps it to this machine.
- `--device` is `cpu`, or `xpu:0` (`cuda:0` in the NVIDIA image). With no `--device` the server
  takes the first GPU it finds, and the CPU where it finds none.
- `--files` lets a call name a file by its path in that folder.

## Connect a client

The server's address is `http://127.0.0.1:8771/mcp`. For Claude Code, on the same machine:

<!-- not run: Claude Code's own command, not part of academia -->
```bash
claude mcp add --transport http academia http://127.0.0.1:8771/mcp
```

Then ask in plain words, for example: *Validate `examples.jsonl` as chat examples with
academia.*

## Name your files

A tool takes a file of the files folder as `{"path": "<its path in the folder>"}`, for example
`{"path": "examples.jsonl"}`. A path outside the folder, or an absolute one, is refused.

The weights a run makes are written as `out/<hex>` in the files folder, and the result names that
`path`. Give it to the next call the same way: `{"path": "out/<hex>"}`.

## Long runs

`train`, `pretrain` and `answer` are long. A client that keeps MCP tasks follows each run as a
task. Its status says the device first (`starting on xpu:0`), then the step
(`step 200 of 600, loss 0.01`) or the case (`case 3 of 12`).

A client that keeps no tasks is answered at once with the run's key. `view` with that key reads
the run, and `cancel` stops it. A run is kept for a day after it ends.

## The commands

The image also holds three commands for a person, each run in its own container: `academia pack`,
`academia validate` and `academia probe`. [Tools](Tools) lists them, and the
[Tutorial](Tutorial) uses the first two.
