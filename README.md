<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img src="assets/logo.svg" alt="fal-blood" width="330">
</picture>

# fal-blood

An unofficial [fal](https://fal.ai) SDK and command line, written in [Blood](https://blood-lang.org). Run image, video, audio and language models, stream their output, and see what it cost.

It covers fal's hosted models. To deploy a model of your own, use fal's own command.

## Install

On macOS 15 or newer, or Linux with glibc 2.34 or newer (such as Ubuntu 22.04 or Debian 12):

```bash
mkdir -p ~/.local/bin && curl -fsSL "https://github.com/kiliczsh/fal-blood/releases/latest/download/fal-$(uname -sm | sed 's/Darwin/macos/; s/Linux/linux/; s/x86_64/x64/; s/aarch64/arm64/; s/ /-/').tar.gz" | tar -xz -C ~/.local/bin
```

This puts `fal`, and `falb` as a second name for it, into `~/.local/bin`, which has to be on your `PATH`. It replaces any `fal` that is already there. Run it again to update. The files and their checksums are also on the [releases page](https://github.com/kiliczsh/fal-blood/releases).

fal's Python package also installs a command called `fal`. If you use both, keep this one only as `falb`:

```bash
mv ~/.local/bin/fal ~/.local/bin/falb
```

To use the SDK in your own Blood program, see [Adding the SDK](docs/sdk.md#adding-the-sdk).

<details>
<summary>Build it yourself</summary>

With [Blood](https://blood-lang.org) installed:

```bash
git clone https://github.com/kiliczsh/fal-blood.git
cd fal-blood
blood build fal_cli.main --release -o build/fal
cp build/fal ~/.local/bin/fal
```

</details>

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

[MIT](LICENSE). This project is not made by fal, and its logo is a play on theirs.
