# Command line

`fal COMMAND --help` lists every option. Results go to standard output, and progress and warnings to standard error.

| Command | What it does | Starts a model |
|---|---|---|
| [`login`, `logout`, `account`](#keys) | Save, delete or show the key | |
| [`models`, `model`](#finding-a-model) | Search models, and show what one takes | |
| [`price`, `estimate`](#finding-a-model) | What a model or a run costs | |
| [`run`](#running-a-model) | Run a model and wait for its output | yes |
| [`submit`, `status`, `result`, `cancel`](#requests-in-the-queue) | The same, step by step | `submit` |
| [`realtime`](#realtime-models) | Talk to a model over one connection | yes |
| [`live`](#live-video) | Live video in a browser page | yes |
| [`upload`, `file`](#files-on-fal) | Upload files, and decide who may open them | |
| [`requests`, `usage`, `delete`](#history-and-costs) | Past requests and their costs | |
| [`types`](#types-for-a-model) | Write Blood types for a model | |

Only the commands marked "yes", and `submit`, spend money.

## Keys

Create a key at <https://fal.ai/dashboard/keys>, then:

```bash
fal login
```

It asks for the key without showing it, checks it with a free call, and saves it in `~/.config/fal-blood/credentials.json` (or under `XDG_CONFIG_HOME`). The file is not encrypted, but only your user can read it. `fal logout` deletes the file; the key itself stays valid until you delete it at fal.

The environment variable `FAL_KEY` wins over the saved key, which suits CI. `models`, `model` and `types` need no key.

Most commands work with a key of the `API` preset. `usage` needs `BILLING` or `FULL`, and `delete` needs `FULL`.

## Finding a model

```bash
fal models "text to image" -n 5
fal models --category image-to-video --recent
fal model fal-ai/flux/schnell
fal price fal-ai/flux/schnell
fal estimate fal-ai/flux/schnell -p "a red koala" -i num_images:=2
```

`model` shows every input with its type, default and limits, and what comes back. `estimate` asks fal for the cost of exactly this input. Not every model can be estimated; `price` then shows the price of a unit, such as an image or a second.

## Running a model

```bash
fal run fal-ai/flux/schnell -p "a red koala" -o pictures
```

`run` puts the request in fal's queue, waits, and prints the addresses of the files the model made, or the whole output when it made none.

| Option | Effect |
|---|---|
| `-o DIR` | Save the files in a folder, and print their paths. Never replaces a file |
| `--json` | Print the whole output |
| `--timeout SECONDS` | How long to wait; 600 without it |
| `--stream` | Print events as the model makes them, one JSON line each. For models with a `/stream` path |
| `--direct` | Skip the queue. For models that take a few seconds, because a lost connection loses the output |

**Ctrl-C ends only the wait.** The request goes on, and costs money, until `fal cancel` stops it; `run` prints that command when it starts. When a wait times out, do not run the model again: `fal status` and `fal result` pick up the request.

A download that breaks off goes on by itself. If that fails too, a `.part` file stays, and `fal result` with the same `-o` downloads the rest.

### Inputs

| Write | To send |
|---|---|
| `-p TEXT` | The input `prompt` |
| `-i key=text` | Text |
| `-i key:=json` | A number, `true`, `false`, a list or an object |
| `-f key=path` | A local file, which is uploaded first |
| `--input-json JSON` | The whole input; also `@FILE`, or `-` for standard input |

A name can be a path. `-i image_size.width:=512` reaches into an object, and `-f elements.0.image_url=a.png` into a list, whose items go in order from 0.

Repeat `-f` for an input that takes a list of files:

```bash
fal run blackforestlabs/flux-3.1/edit-image -p "put them in one room" -f image_urls=a.jpg -f image_urls=b.jpg
```

Before anything is uploaded or sent, the input is compared with the schema of the model: missing and misspelled names, types, choices and limits. `--no-check` skips this, in case the schema is wrong. A model without a public schema runs unchecked, and `fal` says so. Passing the check is no promise, because models have rules that no schema tells.

### How fal treats a request

These work with `run` and `submit`:

| Option | Effect |
|---|---|
| `--private` | Nobody else can open the files the model makes. `-o` still saves them |
| `--expires SECONDS` | Delete those files after a while |
| `--no-store` | Keep the input and output out of the request history |
| `--start-timeout SECONDS` | Give up when the model does not start in time |
| `--low-priority` | Run when nothing else waits |
| `--no-retry` | Do not repeat the request when a runner fails |
| `--no-fallback` | Fail instead of letting another model take over |
| `--hint TEXT` | Send calls with the same hint to the same runner |
| `--tag team=design` | Label the request for [cost reports](#history-and-costs) |

Without `--private`, anyone who has the address of a file can open it.

## Requests in the queue

```bash
fal submit fal-ai/flux/schnell -p "a red koala"
fal status fal-ai/flux/schnell REQUEST_ID --wait
fal result fal-ai/flux/schnell REQUEST_ID -o pictures
fal cancel fal-ai/flux/schnell REQUEST_ID
```

`submit` prints the id of the request. With `--webhook URL`, fal posts the result to you instead. `--max-queue COUNT` refuses the request when that many already wait.

fal keeps a result for an hour, and one of 10 KB or more for six minutes, unless the account stores payloads. `cancel` can come too late for a fast model. `status` without a request shows the account.

## Files on fal

```bash
fal upload photo.jpg --private --expires 3600
fal file access https://v3.fal.media/files/...
fal file set https://v3.fal.media/files/... --everyone forbid --allow a-teammate
fal file sign https://v3.fal.media/files/... --expires 3600
```

`upload` prints the address of the file, which any model input takes. `sign` prints an address that opens a private file for a while, seven days at most. Anyone who gets that address can use it, and it cannot be taken back.

## History and costs

```bash
fal requests fal-ai/flux/schnell --since 7d --outcome error
fal requests --search "red koala"
fal usage --since 30d --by day
fal usage --since 7d --requests
```

Times are dates, RFC 3339 times, or how long ago, such as `7d` or `12h`. Without one, fal starts 24 hours ago. `--since`, `--until` and `--outcome` of `requests` need a model.

`fal usage --tags` splits the costs by the tags of `--tag`, and `fal usage --tag team=design` shows only those. fal has to enable tag reports for your account; its support does that.

```bash
fal delete REQUEST_ID --yes
```

`delete` removes the input, the output and the files the model made, for good. Files you sent stay, and so does the bill.

## Realtime models

```bash
fal realtime fal-ai/flux-2/klein/realtime -p "a watercolor" -f image_url=photo.jpg -o pictures
fal realtime xai/grok-voice/realtime --lines --until-quiet 5 < events.jsonl
```

These keep one connection open for many messages, and may cost money for as long as it is open.

| Option | Effect |
|---|---|
| `--lines` | Send each line of standard input as a message, and wait for its answers before the next |
| `--replies N` | How many answers to wait for; 1 without it |
| `--until-quiet SECONDS` | Take every answer until none comes for this long |
| `--duplex` | Send and receive at the same time, as a live conversation needs. Ends five quiet seconds after the last line, or `--until-quiet` |
| `--json-messages` | Write messages as JSON instead of MessagePack |

Most models take MessagePack, also Grok Voice. Some, such as Kotoba's, need `--json-messages`, and their pages say so. If a model ends the session at once with an internal error, try the other one. `-f` puts the file into the message itself, because these models take no addresses.

## Live video

```bash
fal live decart/lucy-2-6/realtime -p "a snowy forest" --max-seconds 30
```

Models that send video over WebRTC run in a page that `live` opens in your browser. It sends your camera, a video file or a test pattern, shows what the model makes, and can record it. Press Enter in the prompt to change a running session.

Nothing costs money until you press Start. The session ends after `--max-seconds`, which is 60 without it, or when you stop the command. Lucy's list price is $0.02 per second.

The page answers only this computer, and never gets your key, only a token for two minutes.

This works with the Lucy models. fal's newer session models (WMA), such as Krea 3 Realtime, use another protocol and do not work.

## Types for a model

```bash
fal types fal-ai/flux/schnell fal-ai/whisper --namespace app.models -o app/models.blood
```

This writes a struct for the input and the output of each model, and a function that runs it. See [typed models](sdk.md#typed-models). Run it again when a model changes; it replaces only files that it wrote itself.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | fal refused the call, or the model failed |
| 2 | Wrong usage, or no key. No model was started |
| 3 | The wait timed out. The request goes on, so do not run it again |
