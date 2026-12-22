# Tutorial: train a small model to sort messages

You train a small open model to do one task: read a message from a shop's customer, and answer
with the code of the queue it belongs to, such as `Q-BILL`. The codes are the shop's own, so no
model knows them before it is trained.

Then you test the trained model and the untrained one on 12 messages that neither was trained on,
and count how many each gets right.

| What | Which | What it does here |
|---|---|---|
| The tool | `academia:0.10.1`, an image of about 2.6 GB | packs, checks, trains, and answers the test |
| The base model | SmolLM2-360M-Instruct, open, about 0.7 GB | what is trained |
| The training data | 200 messages, each with its queue's code | what it learns from |
| The test | 12 other messages, each with the code a right answer is | what you count |

> **Not yet run in this form.** This is the training of
> [drome's tutorial 4](https://github.com/juanpons/drome/wiki/Tutorials#4-train-a-small-model-with-academia),
> redone with academia alone. That one ran on 2026-12-18 on an Intel Arc GPU: the trained model
> got 10 of the 12 right, the untrained one none. The commands below come from academia's own
> files and from that run; this page's own run is still to come.

**With no drome, the test is yours.** drome would keep the cases apart from the training, judge
each answer with a program, and keep the new model only if it wins. Here you do each of these by
hand: you keep `cases/` out of the training, you run the same comparison on both models, and you
decide which one to keep.

Before you start, import the image ([Installation](Installation)). Every command below runs on
academia's machine, as a user who may use `sudo`.

## 1. The data

The data is in drome's repository, in the folder `test/examples/04-academia`:

- `pairs.jsonl`: 200 training examples, one a line.
- `cases/`: 12 test cases, `case-01.json` to `case-12.json`.
- `make_data.py`: the program that writes both, the same every time. It needs Python 3.9 or later
  and nothing else.

Make the two folders of [Without drome](Without-drome), and put the data in the files folder:

```bash
mkdir -p ~/academia/state ~/academia/files
cp pairs.jsonl ~/academia/files/
cp -r cases ~/academia/files/
```

A training example is a short chat that ends with the answer to learn:

```json
{"messages": [
  {"role": "system", "content": "You sort messages from a shop's customers. Answer with the code of the queue for the message, and nothing else."},
  {"role": "user", "content": "Hello, I was charged twice for the same order. Thanks."},
  {"role": "assistant", "content": "Q-BILL"}
]}
```

A case is the same chat without the answer, and with `expect`, the code a right answer is:

```json
{"messages": [
  {"role": "system", "content": "You sort messages from a shop's customers. Answer with the code of the queue for the message, and nothing else."},
  {"role": "user", "content": "The teapot came with a crack in the lid."}
], "expect": "Q-RETN"}
```

## 2. The cases as one file

academia's `answer` takes the cases as one file of JSON Lines, each line
`{"case": <number>, "item": <the case>}`. It reads only the item's `messages`, so `expect` can
stay in it. This writes `cases.jsonl`, `case-01.json` as case 1 and so on:

<!-- not run -->
```bash
cd ~/academia/files
python3 -c '
import json, pathlib
for n, f in enumerate(sorted(pathlib.Path("cases").glob("case-*.json")), 1):
    print(json.dumps({"case": n, "item": json.loads(f.read_text())}))
' > cases.jsonl
wc -l cases.jsonl
```

It has 12 lines.

## 3. Pack the base model

Download the model's files from Hugging Face, where it is open to all, and pack them into one
weights file with `academia pack`:

```bash
mkdir -p ~/hf/SmolLM2-360M-Instruct
cd ~/hf/SmolLM2-360M-Instruct
for f in config.json generation_config.json model.safetensors tokenizer.json tokenizer_config.json special_tokens_map.json vocab.json merges.txt; do
  curl -fLO https://huggingface.co/HuggingFaceTB/SmolLM2-360M-Instruct/resolve/main/$f
done
sudo ctr -n academia run --rm \
  --mount type=bind,src=$HOME/hf/SmolLM2-360M-Instruct,dst=/hf,options=rbind:ro \
  --mount type=bind,src=$HOME/academia/files,dst=/out,options=rbind:rw \
  academia:0.10.1 pack academia pack /hf /out/smollm2-360m.tar
```

The loop takes the eight files academia needs, about 0.7 GB, and no token. The weights file,
`smollm2-360m.tar`, is now in the files folder. It holds the model's own files and a
`model.gguf`.

## 4. Check the training file

`academia validate` reads the file as `train` would, with no model and no GPU:

```bash
sudo ctr -n academia run --rm \
  --mount type=bind,src=$HOME/academia/files,dst=/data,options=rbind:ro \
  academia:0.10.1 validate academia validate --kind chat /data/pairs.jsonl
echo $?
```

It prints nothing and exits 0: `train` would take every example. Otherwise it prints one line
for each example it would refuse, such as `line 3: not a training example: ...`, and exits 1.

## 5. Start the server and connect

Start `academia serve` as [Without drome](Without-drome) says, on the GPU or the CPU, in a
terminal of its own. Connect Claude Code to it, on the same machine:

<!-- not run: Claude Code's own command, not part of academia -->
```bash
claude mcp add --transport http academia http://127.0.0.1:8771/mcp
```

Start Claude Code in `~/academia/files`, so that it reads and writes the same files as the
server.

## 6. Test the untrained model

Ask:

- *Call academia's `answer` with `weights` `{"path": "smollm2-360m.tar"}` and `cases`
  `{"path": "cases.jsonl"}`. When it ends, save its structuredContent, as it is, to
  `answers-base.json`.*

The run's status counts the cases, `case 3 of 12`. If the call is answered at once with a `run`
key instead, the client keeps no tasks: ask it to call `view` with that key until the run has
ended, and to save the `result` that `view` gives. The same holds for steps 7 and 8.

The result is
`{"answers": [{"case": 1, "answer": "..."}, ...]}`, one answer a case. In drome's run the
untrained model wrote sums, a made-up program and sentences, and no code.

## 7. Train

Ask:

- *Call academia's `train` with `model` `{"path": "smollm2-360m.tar"}`, `examples`
  `[{"path": "pairs.jsonl"}]`, `epochs` 3 and `checkpoint_every` 50. Tell me the status as it
  changes, and the result when it ends.*

- `epochs: 3` trains each of the 200 examples three times: 600 steps.
- `checkpoint_every: 50` keeps a checkpoint every 50 steps in the state folder. The same call
  made again after a failure goes on from the last one.
- The status says the device first, `starting on xpu:0` or `starting on cpu`, then
  `step 200 of 600, loss 0.01`.

In drome's run, on the Arc GPU, the 600 steps took about three minutes, and the loss fell from
0.26 at step 50 to under 0.001. On the CPU it is much slower; how much was not measured.

The result names the new weights with a `path`, `out/<hex>`, in the files folder. Its `academia`
part says how they were made: the steps, the loss at the first and the last step, the device.

## 8. Test the trained model

Ask, with the path the result gave:

- *Call academia's `answer` with `weights` `{"path": "out/<hex>"}` and `cases`
  `{"path": "cases.jsonl"}`. Save its structuredContent, as it is, to `answers-trained.json`.*

## 9. Compare

A case is right when its answer, with the spaces around it removed, is exactly its `expect`. drome
judges the same way. This counts both:

<!-- not run -->
```bash
cd ~/academia/files
python3 -c '
import json, pathlib, sys
files = sorted(pathlib.Path("cases").glob("case-*.json"))
expect = {n: json.loads(f.read_text())["expect"] for n, f in enumerate(files, 1)}
for name in sys.argv[1:]:
    answers = json.load(open(name))["answers"]
    right = [a["case"] for a in answers if a["answer"].strip() == expect[a["case"]]]
    print(f"{name}: {len(right)} of {len(expect)} right, cases {right}")
' answers-base.json answers-trained.json
```

You can also ask Claude Code for a table of the 12 cases: each message, its `expect`, and both
models' answers.

In drome's run the trained model got 10 of the 12 right, each answer a code alone, and the
untrained one none. The two misses were both billing messages that mention a receipt or a return,
which went to `Q-RETN`. More examples of that kind, and a second training, are how you would mend
it.

## 10. Keep it, or not

The decision is yours. If the trained model wins, keep its weights file, `out/<hex>`: copy it
anywhere. Inside it, `model.gguf` is a file that llama.cpp or Ollama can serve.

Three things to know:

- **Keep the test apart.** A case that is also in the training data proves nothing. Nothing here
  stops you from training on `cases/`, so don't.
- **Training costs no money.** It runs on your machine. Its limits are time, memory and disk.
- **The server keeps runs and checkpoints** in the state folder. Remove the folder's contents,
  with the server stopped, when you no longer need them.
