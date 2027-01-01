# Development

```bash
blood check && blood test && blood lint
```

Tests use `http.Client.Stub`. They need no key and never call the network.

## Layout

| Folder | What |
|---|---|
| `fal/` | The SDK. One file per topic, with its tests beside it |
| `fal_cli/` | The command. `command.blood` lists the commands and sends each to its function |
| `fal_cli/commands/` | One file per group of commands, with their arguments and their work |
| `examples/` | A program with typed inputs. `flux.blood` is generated |

What several commands share is in `input.blood` (reading arguments, checking, uploading), `output.blood` (printing and saving) and `credentials.blood` (finding and saving the key). `types.blood` writes the code of `fal types`, and `live_page.blood` is the page of `fal live`. Helpers for tests are in the `support_tests.blood` of each package.

## Adding a command

1. Put its arguments and its function in a file in `fal_cli/commands/`.
2. Add it to `Command` and to `dispatch` in `fal_cli/command.blood`, or to `dispatch_live` if it opens a socket.
3. Describe it in [cli.md](cli.md).

After a change to `fal_cli/types.blood`, write the example again:

```bash
build/fal types fal-ai/flux/schnell --namespace examples -o examples/flux.blood
```

## Rules

- Never repeat a call that starts a model. After a lost connection it may be running, and be paid for.
- Send the key only to the addresses in `fal.Hosts`.
- Names and addresses in an answer come from a model. Use them as file names only through `File.safe_name`.
- Check an input before the first upload.

## How fal behaves

- A request that failed or was cancelled is `COMPLETED` too. Only `error` in its status, or the result, tells.
- The queue keeps a request under its app, without the path: `fal-ai/flux/schnell` is at `fal-ai/flux/requests/ID`.
- A private file answers 404 without a signature, not 403.
- fal opens a WebSocket even for a wrong token, and refuses it only in the first message.
- `/tokens/realtime`, which fal's guide uses, refuses the body that the guide gives it. The SDK uses `/tokens/`, as fal's own clients do.
- Some schemas spread an object over `anyOf`, to say "at least one of these". No part knows all the names.
- The reference does not describe uploads. `fal/storage.blood` follows fal's [JavaScript client](https://github.com/fal-ai/fal-js/blob/main/libs/client/src/storage.ts), so they may change without notice.

fal's contract is in its [documentation index](https://fal.ai/docs/llms.txt) and the [queue's OpenAPI document](https://fal.ai/docs/api-reference/inference-api/openapi/queue.json).

## What has been tried live

On 1 January 2027, with a real account:

- **Worked:** `login`, `account`, `models`, `model`, `price`, `estimate`, `requests` and `usage`. `run` with the queue, `--direct` and `--stream`. Cancelling a queued request. A private upload, one of 95 MB in parts, and one that expired after a minute. `file access`, `set` and `sign`. `realtime` with MessagePack, with JSON and with `--duplex`. A download that went on from a partial file.
- **Generated types** for 41 models compiled, and the input check raised no false alarm on the examples of 97 models.
- **Tried only against a stand-in:** `live`, with a real token and a real WebRTC connection but without the model, `watch`, receiving webhooks, and `delete`.
- **Could not be tried:** tag reports, which fal had not enabled for the account.

## Releasing

1. Set the same version in `fal_cli/command.blood` and the three `package.blood` files.
2. Push a tag with that version, such as `v0.1.0`.
3. GitHub Actions tests the code, builds `fal` for macOS and Linux (arm64 and x64), runs each file with one free call, and drafts a release with them and their SHA-256 sums.
4. Read the draft on GitHub and publish it.

To try the builds without releasing anything, run the Release workflow by hand:

```bash
gh workflow run release.yml
```

The workflows install the Blood version named in `.github/actions/blood/action.yml`, which must be the one in `workspace.blood`. `THIRD_PARTY_LICENSES.txt` covers the libraries inside the command; update it when they change.
