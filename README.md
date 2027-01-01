# fal-blood

An unofficial [fal](https://fal.ai) SDK and command line, written in [Blood](https://blood-lang.org). Run image, video, audio and language models, stream their output, and see what it cost.

It covers fal's hosted models. To deploy a model of your own, use fal's own command.

## Install

There is no release yet, so build it. With [Blood](https://blood-lang.org) on macOS or Linux:

```bash
git clone https://github.com/kiliczsh/fal-blood.git
cd fal-blood
blood build fal_cli.main --release -o build/fal
mkdir -p ~/.local/bin && cp build/fal ~/.local/bin/fal
```

`~/.local/bin` has to be on your `PATH`. fal's Python package also installs a command called `fal`. If you use both, copy this one as `falb`; it works the same under any name.

## Quick start

Look around, which needs no key:

```bash
fal models "text to image" -n 5
fal model fal-ai/flux/schnell
```

To run models, create a key at <https://fal.ai/dashboard/keys> and save it:

```bash
fal login
fal account
```

Ask what a run would cost, which is free, and then run it, which is not:

```bash
fal estimate fal-ai/flux/schnell -p "a red koala"
fal run fal-ai/flux/schnell -p "a red koala" -o pictures
```

A misspelled or impossible input is caught before anything is sent:

```text
$ fal run fal-ai/flux/schnell -i promt="a red koala" -i num_images:=9
error: fal-ai/flux/schnell does not take this input; nothing was sent
  prompt is missing
  num_images must be at most 4, not 9
  promt is not an input of the model; did you mean prompt?
```

## Documentation

- [Command line](docs/cli.md): every command, inputs and files, costs, and exit codes
- [SDK](docs/sdk.md): using fal from a Blood program
- [Development](docs/development.md): layout, tests, releases, and what has been tried live

## Status

Version 0.1.0, built with Blood 0.0.30. Blood is pre-alpha: a newer version may need changes here, and its TLS has not been audited, so do not use this in production.

Nearly everything has been used against the live API: see [what has been tried live](docs/development.md#what-has-been-tried-live).

## License

[MIT](LICENSE). This project is not made by fal.
