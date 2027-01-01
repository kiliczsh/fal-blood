This is a Blood workspace (`workspace.blood` lists member packages): `fal` is the SDK, `fal_cli` the `fal` command on top of it, and `examples` a program with typed inputs.
`examples/flux.blood` is generated: `fal types fal-ai/flux/schnell --namespace examples -o examples/flux.blood`. Change `fal_cli/types.blood` instead.
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk), and `blood lint` at the end.
Tests use `http.Client.Stub`; they never call the network. `fal run`, `fal submit`, `fal realtime`, `fal live` and `examples.main` cost money, so do not start one without asking.
Never repeat a call that starts work, and send the key only to the addresses in `fal.Hosts`.
fal's contract: https://fal.ai/docs/llms.txt and https://fal.ai/docs/api-reference/inference-api/openapi/queue.json. Uploads follow fal's JavaScript client, because the reference leaves them out.
Keep `docs/` in step with the code. `docs/development.md` has the layout, the rules, and how fal behaves.
