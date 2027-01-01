# fal-blood

An unofficial [fal](https://fal.ai) SDK and command line, written in [Blood](https://blood-lang.org). It runs the hosted models of fal's Model APIs. To deploy your own models, use fal's own command.

- `fal/`: the SDK
- `fal_cli/`: the `fal` command, also called `falb`
- `examples/`: a program with typed inputs

Built with Blood 0.0.30, which `workspace.blood` pins. Blood is pre-alpha: a newer version may need changes here, and its TLS is not meant for production.

## Command line

```bash
blood build fal_cli.main --release -o build/fal
```

fal's own Python package installs a command called `fal` too, which deploys models to fal. To have both, give this one its second name, `falb`, and put only that on your `PATH`:

```bash
ln -sf fal build/falb
```

Create a key at <https://fal.ai/dashboard/keys> and save it:

```bash
fal login
```

`login` asks for the key without showing it, checks it with a free call, and saves it unencrypted in `~/.config/fal-blood/credentials.json` (or under `XDG_CONFIG_HOME`), which only your user can read. `FAL_KEY` wins over the saved key. `models` and `model` need no key.

```bash
fal models "text to image" -n 5
fal model fal-ai/flux/schnell
fal estimate fal-ai/flux/schnell -p "a red koala"
fal run fal-ai/flux/schnell -p "a red koala" -i num_images:=2 -o pictures
fal run blackforestlabs/flux-3.1/edit-image -p "make the sky pink" -f image_urls=photo.jpg
fal run openrouter/router -p "Why is the sky blue?" -i model=mistralai/mistral-5-flash --stream
fal run fal-ai/flux/schnell -p "a red koala" --direct --expires 3600 --no-store
fal submit fal-ai/flux/schnell -p "a red koala"
fal status fal-ai/flux/schnell REQUEST_ID --wait
fal result fal-ai/flux/schnell REQUEST_ID -o pictures
fal cancel fal-ai/flux/schnell REQUEST_ID
fal upload photo.jpg --expires 3600
```

`run`, `submit`, `realtime` and `live` start a model and spend money. No other command starts one.

- `-i key=text` sends text, and `-i key:=json` a number, boolean or list. A name can be a path: `-i image_size.width:=512` reaches into an object, and `-f elements.0.image_url=a.png` into a list, whose items go in order from 0. `--input-json` takes the whole input as JSON, `@FILE` or `-`.
- `run`, `submit` and `realtime` first compare the input with the schema of the model: missing and misspelled names, types, choices and limits. When something is wrong, nothing is uploaded or sent. `--no-check` skips this, for a schema that is wrong. A model without a public schema runs unchecked, and so do realtime `--lines` and `--json-messages`.
- `-f key=path` uploads a file and passes its address. Repeat it for an input that takes a list. Anyone who has the address can open the file; `fal upload --private` uploads one that nobody else can open.
- `run` prints the addresses of the files a model made, or its whole output when it made none. `-o DIR` saves the files instead and never replaces one. A download that breaks off goes on by itself; if that fails too, its `.part` file stays, and `fal result` with the same `-o` goes on from there. `--json` prints everything.
- `--stream` works with models that have a `/stream` path. It bypasses the queue.
- `--direct` skips the queue too and prints the output once. It suits models that take a few seconds: fal repeats nothing, and a lost connection loses the output.
- `--tag team=design` labels a request for cost reports. fal shows tags only to accounts it enabled that for; ask its support.
- `--private` lets nobody else open the files that the model makes. `-o` still saves them, through a signed address.
- `--expires`, `--no-store`, `--no-fallback`, `--hint`, `--start-timeout` and `--no-retry` set how fal treats a request. `fal run --help` explains each.
- Ctrl-C ends only the wait. The request goes on, and costs money, until `fal cancel` stops it.

### History, costs and files

```bash
fal requests fal-ai/flux/schnell --since 7d --outcome error
fal requests --search "red koala"
fal usage --since 30d --by day
fal usage --since 7d --requests
fal usage --since 30d --tag team=design
fal delete REQUEST_ID --yes
fal file access https://v3.fal.media/files/...
fal file set https://v3.fal.media/files/... --everyone forbid --allow a-teammate
fal file sign https://v3.fal.media/files/... --expires 3600
```

Times are dates, RFC 3339 times, or how long ago, such as `7d` or `12h`; fal starts 24 hours ago without one. `usage` needs a key with the `BILLING` or `FULL` preset. `delete` removes the input, the output and the files that the model made for good; files you sent stay, and so does the bill. It needs a key with the `FULL` preset. A signed address opens the file for anyone who gets it, and it cannot be taken back.

### Realtime models

```bash
fal realtime fal-ai/flux-2/klein/realtime -p "a watercolor" -f image_url=photo.jpg -o pictures
fal realtime xai/grok-voice/realtime --lines --until-quiet 5 < events.jsonl
```

One connection, many messages. `--lines` sends each line of standard input as a message, and waits for its answers before the next: `--replies N` of them, or all until `--until-quiet SECONDS`. `--duplex` sends lines as they come and shows answers as they come, as a live conversation needs; it ends when standard input has ended and nothing came for five seconds, or `--until-quiet`. Most models take MessagePack, the default, also Grok Voice. Some, such as Kotoba's, take JSON and need `--json-messages`; their pages say so. A model that ends the session at once with an internal error may want the other one.

### Live video

```bash
fal live decart/lucy-2-6/realtime -p "a snowy forest" --max-seconds 30
```

Models that send video over WebRTC, such as Lucy, run in a page that this opens in your browser. It sends your camera, a video file or a test pattern, shows what the model makes, and can record it. The page only answers this computer, gets a token that lasts two minutes instead of your key, and ends the session after `--max-seconds` or when you stop the command. Lucy's list price is $0.02 per second. This speaks the protocol of the Lucy models; fal's newer session models (WMA), such as Krea 3 Realtime, use another one and do not work.

### Types for a model

```bash
fal types fal-ai/flux/schnell fal-ai/whisper --namespace app.models -o app/models.blood
```

This writes a struct for the input and the output of each model from its schema, and a `run`. It needs no key. Run it again when a model changes. See `examples/typed.blood`.

Results go to standard output, and progress goes to standard error.

| Exit code | Meaning |
|---|---|
| 0 | Success |
| 1 | fal refused the call, or the model failed |
| 2 | Wrong usage, or no key |
| 3 | The wait timed out. The request goes on: use `fal status`, do not run it again |

fal keeps a result for an hour, and one of 10 KB or more for six minutes, unless the account stores payloads.

## SDK

```blood
fn draw(key: str) -> str needs { http.Client, std.sys.Clock, std.sys.Fs } fails { fal.Error } {
    let client = fal.Client.new(key)
    let input = std.json.object()
    fal.put_text(mut input, "prompt", "a red koala")
    let output = client.subscribe(
        fal.Endpoint.parse("fal-ai/flux/schnell")?,
        std.json.ObjectBuilder.finish(move input),
        fal.SubmitOptions {},
        fal.WaitOptions {},
    )?
    let files = fal.files_of(output)
    if files.is_empty() { return "" }
    fal.download(files[0], "pictures")?
}
```

The program provides the HTTP and TLS layers at its root: see `fal_cli/main.blood`.

| Call | What it does |
|---|---|
| `submit`, `status`, `wait`, `result`, `cancel` | The queue, step by step |
| `subscribe` | Submit, wait and result in one call |
| `watch` | Follow a request over one connection instead of polling |
| `run` | Run a fast model without the queue |
| `stream` | Hand over events as the model makes them |
| `upload`, `upload_bytes` | Upload a file, above 90 MB in parts, four at a time |
| `files_of`, `download` | Find the files in any output and save them, going on with a download that broke off |
| `put_path` | Put a value into an input at a path such as `elements.0.image_url` |
| `Schema.check` | Compare an input with a schema, without sending it |
| `models`, `schema`, `price`, `estimate`, `account` | The catalog, prices and credits |
| `requests`, `search_requests` | Past requests |
| `usage`, `total_usage`, `charges` | What was used and what it cost |
| `delete_payloads` | Delete what fal stored of a request |
| `file_access`, `set_file_access`, `sign_file` | Who may open a file |
| `realtime` | A WebSocket to a realtime model: `send`, `receive`, `close` |
| `realtime_address`, `realtime_token` | The same for a browser, without the key |
| `webhook_keys`, `verify_webhook` | Check that a webhook comes from fal |

- A lost connection leaves the outcome of `submit`, `run` and `stream` unknown, so the SDK never repeats them. Calls that only read are repeated up to three times.
- `wait` also returns a request that failed. `result` then fails with the model's reason.
- A realtime message holds images as `blobs`, because JSON has no place for bytes.
- What `fal types` writes reads an output leniently: what is missing is `.None`, and `raw` has the whole answer.
- The key goes to fal's own hosts only, not to upload or download addresses.

## Development

```bash
blood check && blood test && blood lint
```

Tests use a stub HTTP client. They need no key and never call the network.

**Tried against fal itself, without a key:** `models`, `model`, `types` for 41 models, error answers, the webhook keys and a download. **Tried with a real key:** every command, among them `run` with `--direct` and `--stream`, cancelling a queued request, a private upload in one piece and one of 95 MB in parts, a file that expired after a minute, `realtime` with MessagePack, with JSON and with `--duplex`, and a download that went on from a partial file. **Tried only against a mock or a stub:** `live` (a real token and a real WebRTC connection, but to a stand-in for the model), `delete`, tag reports (this account has none), the SDK's `watch`, and receiving webhooks.

fal's reference does not describe the upload flow. `fal/storage.blood` follows fal's [JavaScript client](https://github.com/fal-ai/fal-js/blob/main/libs/client/src/storage.ts), so it may change without notice.

### Continuous integration and releases

GitHub Actions checks, tests and lints every push to `main` and every pull request on Linux. To release, set the same version in `fal_cli/command.blood` and the `package.blood` files, then push a tag such as `v0.1.0`: the Release workflow builds `fal` for macOS and Linux (arm64 and x64), runs each file with one free call, and drafts a release with their SHA-256 sums. Read the draft and publish it. Starting the workflow by hand builds the same files and releases nothing.

The workflows install the Blood version named in `.github/actions/blood/action.yml`, which must be the one in `workspace.blood`. `THIRD_PARTY_LICENSES.txt` covers the libraries inside the command; update it when they change.

## License

[MIT](LICENSE). This project is not made by fal.
