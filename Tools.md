# Tools

## The six tools of `academia serve`

| Tool | Takes | Answers |
|---|---|---|
| `train` | `model`, one weights file; `examples`, a list of files of chat examples | the new weights, and how they were made |
| `pretrain` | `text`, a list of text files; `steps` or `tokens` | the weights of a tiny model learnt from that text |
| `answer` | `weights`; `cases`, one file of JSON Lines | `{"answers": [{"case", "answer"}]}`, for you to judge |
| `validate` | `file`; `kind`, `chat` or `corpus` | `{"result": "pass" or "fail", "why"}` |
| `view` | `run`, a run's key | the run's state, and its result once it has ended |
| `cancel` | `run` | stops the run |

A file is `{"path": "<its path in the files folder>"}` ([Without drome](Without-drome)).

**`train`'s options**: `rank` (16 by default), `alpha` (twice the rank), `targets`, `lr`,
`epochs`, `steps`, `seed`, `max_seq_len` (2048), `checkpoint_every`, `gguf_type` and `device`.
`steps`, where given, wins over `epochs`. `trial`, a number of steps, trains only that many, on the
longest sequences (an answer with its prompt), and answers a report in place of weights: how long a step and the save take,
and the memory used. Use it to size a long run.

**A training example** is `{"messages": [...]}`, each message `{"role", "content"}` with `role`
`system`, `user` or `assistant`. It holds at least one `user` message and ends with an
`assistant` one. A file holds one example, or one a line (JSON Lines). An answer whose prompt and
text together pass `max_seq_len` tokens is refused, never cut.

**A case** is one line `{"case": <a whole number, at least 1, each once>, "item": {"messages":
[...]}}`. `answer` loads the model once and completes each case greedily, with thinking off, up
to the end of the model's turn or 2,048 tokens. The same case always gets the same answer.

**How a call fails.** An error names its class in `_meta`, as `drome/class`: `underspecified` for
arguments the tool does not take, `capability` for what it cannot do here (no GPU, a file it
cannot read), `budget` for a run killed at its memory limit, and `transient` for academia's own
faults. A file the tool cannot use, such as an example that is not one, is answered as a
complaint about that file, naming it by its digest, with the reason.

## The commands

Each runs in its own container of the image, with the folders it reads mounted.

| Command | What it does |
|---|---|
| `academia pack HF_DIR OUT [--gguf-type T]` | Makes a weights file from a Hugging Face model's folder: its files, and the model as `model.gguf` (`q8_0` unless `T` says otherwise). Refuses a folder with no `config.json`, no `*.safetensors`, or no chat template. |
| `academia validate --kind chat\|corpus FILE` | Prints one line for each example `train` (or text `pretrain`) would refuse, and exits 1; exits 0, printing nothing, when there is none. |
| `academia probe` | Exits 0 when the GPU computes what the CPU does, and prints its facts. |
| `academia serve` | The server ([Without drome](Without-drome)). |

`academia --version` prints the version.
