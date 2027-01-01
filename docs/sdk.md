# SDK

The package is `fal`. This function runs a model and saves the first file it makes:

```blood
fn draw(client: fal.Client) -> str needs { http.Client, std.sys.Clock, std.sys.Fs } fails { fal.Error } {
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

## Adding the SDK

This `package.blood` has everything a program needs:

```
Package {
    name: "app"
    entry: "app.main"
    deps: [
        Dep {
            name: "fal"
            source: .Git { url: "https://github.com/kiliczsh/fal-blood.git", branch: "main", path: "fal" }
            caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler]
        }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "tls", source: .Blood, caps: [.Fs] }
        Dep { name: "crypto", source: .Blood }
        Dep { name: "crypto.awslc", source: .Blood, caps: [.Random], allow_ffi: true }
        Dep { name: "tls.awslc", source: .Blood, caps: [.Fs, .Random], allow_ffi: true }
    ]
    grants: [
        Grant { via: ["http", "schedule"], source: .Blood, caps: [.Clock] }
        Grant { via: ["http", "tls.io"], source: .Blood, caps: [.Fs, .Net] }
    ]
}
```

Then run `blood pkg lock`, which pins the exact commit.

## Setting up

The SDK asks for its HTTP client, clock and files, and the program provides them in `main`:

```blood
pub fn main() -> u8 {
    provide { std.sys.Host } {
        let key = std.sys.Env.var_non_empty("FAL_KEY") ?? ""
        provide {
            std.tasks.PoolTasks, http.DnsLookup, crypto.awslc.Sys, crypto.awslc.Live, tls.awslc.Sys, tls.awslc.Live,
            http.Client.Live
        } {
            try {
                std.sys.Stdio.eprintln("saved ${draw(fal.Client.new(key))?}")
                0
            } catch {
                e => {
                    std.sys.Stdio.eprintln(e.describe())
                    1
                },
            }
        }
    }
}
```

A `fal.Client` holds no connection, so one can serve the whole program. `fal.Client.anonymous()` has no key, and can search models and read their schemas.

## Running models

| Call | What it does |
|---|---|
| `subscribe` | Submit, wait and read the output in one call |
| `submit`, `status`, `wait`, `result`, `cancel` | The same, step by step |
| `watch` | Follow a request over one connection instead of polling |
| `run` | Skip the queue, for models that take a few seconds |
| `stream` | Hand over events as the model makes them |

`wait` polls and hands each status to a closure. It also returns a request that failed; `result` then fails with the reason the model gave:

```blood
fn draw_slowly(client: fal.Client, input: std.json.Value) -> std.json.Value
    needs { http.Client, std.sys.Clock, std.sys.Stdio } fails { fal.Error } {
    let request = client.submit(fal.Endpoint.parse("fal-ai/flux/schnell")?, input, fal.SubmitOptions { priority: .Low })?
    std.sys.Stdio.eprintln("request ${request.id}")
    let _ = client.wait(request, fal.WaitOptions { timeout_s: 120 }) { s => std.sys.Stdio.eprintln(s.describe()) }?
    client.result(request)?
}
```

`SubmitOptions` and its `call: CallOptions` hold what the command line has as options: priority, webhook, tags, who may open the files, when they expire, and more.

## Errors

Every call fails with `fal.Error`:

| Variant | Meaning |
|---|---|
| `Api` | fal refused the call, or the model failed. `kind` is fal's own reason, and `retryable` whether fal says it can pass |
| `Transport` | The connection broke, so the outcome is unknown |
| `Decode` | The answer was not what the API documents |
| `Invalid` | The call was refused locally, and nothing was sent |
| `WaitTimeout` | The wait ended first. The request goes on |

After `Transport`, a model may have started all the same. The SDK therefore never repeats `submit`, `run` or `stream`. Calls that only read are repeated up to three times.

## Inputs and outputs

Inputs and outputs are `std.json.Value`, because every model has its own. `put_path` puts a value at a path such as `elements.0.image_url`. `Client.schema` reads what a model takes, and `Schema.check` lists what is wrong with an input, without sending it:

```blood
fn problems(input: std.json.Value) -> Vec<str> needs { http.Client, std.sys.Clock } fails { fal.Error } {
    let schema = fal.Client.anonymous().schema(fal.Endpoint.parse("fal-ai/flux/schnell")?)?
    ["${p.at} ${p.message}" for p in schema.check(input)]
}
```

`files_of` finds the files in the output of any model, and `download` saves one. It goes on with a download that broke off, and never replaces a file.

### Typed models

`fal types` writes Blood types for the models you use:

```bash
fal types fal-ai/flux/schnell --namespace app -o flux.blood
```

```blood
fn draw_typed(client: fal.Client) -> Option<str> needs { http.Client, std.sys.Clock } fails { fal.Error } {
    let input = FluxSchnellInput { prompt: "a red koala", image_size: .Some(.Square) }
    let output = input.run(client, fal.SubmitOptions {}, fal.WaitOptions {})?
    if output.images.is_empty() { .None } else { output.images[0].url.clone() }
}
```

Everything in an output is optional, and `raw` holds the whole answer: by the time an answer differs from its schema, it has been paid for. See also [`examples/typed.blood`](../examples/typed.blood).

## Files

```blood
fn send_photo(client: fal.Client) -> str needs { http.Client, std.sys.Clock, std.sys.Fs } fails { fal.Error } {
    let options = fal.UploadOptions { expires_s: .Some(3600), access: .Some(fal.FileAccess { default: .Forbid }) }
    client.upload("photo.jpg", options) { _sent, _total => () }?
}
```

Files above 90 MB go up in parts, four at a time. `upload_bytes` takes bytes instead of a path. `file_access`, `set_file_access` and `sign_file` read and change who may open a file, and make an address that opens it for a while.

## Realtime models

`Client.realtime` opens a WebSocket. Close it when done, because a model may cost money for as long as it is connected:

```blood
fn repaint(client: fal.Client, photo: [u8]) -> u64
    needs {
        http.Client, http.HostLookup, tls.Tls, std.sys.Net, std.sys.Poll, std.sys.Clock, std.sys.Random, std.sys.TlsRoots
    } fails { fal.Error } {
    let session = client.realtime(fal.Endpoint.parse("fal-ai/flux-2/klein/realtime")?, fal.RealtimeOptions {})?
    defer fal.Realtime.close(move session)
    let input = std.json.object()
    fal.put_text(mut input, "prompt", "a watercolor")
    fal.put_text(mut input, "image_url", fal.data_uri("photo.jpg", photo))
    session.send(std.json.ObjectBuilder.finish(move input))?
    match session.receive(60_000)? {
        .Message(m) => if m.blobs.is_empty() { 0 } else { m.blobs[0].data.len() },
        .Nothing(_) => 0,
    }
}
```

Images come as bytes in `blobs`, because JSON has no place for them. To send and receive at the same time, call `receive` with a short time in a loop.

For a browser, `realtime_address` makes an address that opens one model for two minutes, so that the key stays on your server.

## Webhooks

With `webhook` in `SubmitOptions`, fal posts the result to your server. Anyone can post there, so check each call before using it:

```blood
fn on_webhook(call: fal.WebhookCall, keys: Vec<crypto.ed25519.PublicKey>) -> std.json.Value
    needs { crypto.Crypto, std.sys.Clock } fails { fal.Error } {
    let result = fal.verify_webhook(call, keys)?
    if result.succeeded { result.payload.clone() } else { std.json.Value.Null }
}
```

`Client.webhook_keys` reads fal's public keys. Keep them for up to 24 hours.

## Costs and history

| Call | What it does |
|---|---|
| `models`, `schema` | Search models, and read what one takes and returns |
| `price`, `estimate` | What a unit or a call costs, without running anything |
| `account` | The account and its credits |
| `requests`, `search_requests` | Past requests |
| `usage`, `total_usage`, `charges` | What was used and what it cost |
| `delete_payloads` | Delete what fal stored of a request, for good |

## Where the key goes

The key is sent only to the addresses in `fal.Hosts`, which are fal's own. Uploads and downloads go to signed or public addresses without it. It is held as `std.Redacted`, so it does not end up in a message by accident.

## Testing your program

Provide `http.Client.Stub` instead of `http.Client.Live`, and `std.sys.Clock.Test`, so that waiting takes no time. The tests in [`fal/`](../fal) show how.
