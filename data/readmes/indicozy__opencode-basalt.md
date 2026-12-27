![opencode-basalt: your local Basalt models show up in OpenCode by themselves](assets/banner.png)

# opencode-basalt

An [OpenCode](https://opencode.ai) plugin for [Basalt](https://github.com/jesdga95/basalt), the local LLM server. It finds your running Basalt server and adds its models to OpenCode, the way OpenCode already does for Ollama, LM Studio and vLLM.

## Install

```bash
opencode plugin add github:indicozy/opencode-basalt
```

Start Basalt on its default address, `http://127.0.0.1:8080`. Its models appear in the model list. The plugin has no options.

It needs OpenCode 2.2.6 or newer. OpenCode 1.x does not load it.

## Configuration

If Basalt runs on another address or needs an API key, set them in `opencode.jsonc`:

```jsonc
{
  "providers": {
    "basalt": {
      "settings": {
        "baseURL": "http://192.168.1.20:8080/v1",
        "apiKey": "your-key"
      }
    }
  }
}
```

OpenCode sends the key with every request, so use `https` when the server is not on your own network.

## More servers

Give each extra server a provider ID that starts with `basalt-`, and set its `baseURL`:

```jsonc
{
  "providers": {
    "basalt-big": {
      "name": "Basalt (big GPU)",
      "settings": { "baseURL": "http://127.0.0.1:8081/v1" }
    }
  }
}
```

Every `baseURL` must end in `/v1`. The plugin fills in the models of each one. OpenCode shows the provider name below the prompt. It also groups the model list by provider, but only when you are signed in to at least one provider. The older `provider` block with `options.baseURL` works too.

## Switch the GPU mode from OpenCode

Basalt sets the GPU mode for each model entry in its config file. If you have two or more GPUs, list the same model once for each mode, and give every entry its own `alias`:

```json
{
  "model": "/path/to/model.basalt",
  "alias": "Qwen4 35B A3B (split)",
  "gpu": "0,1",
  "gpu-mode": "split"
}
```

[examples/gpu-modes.json](examples/gpu-modes.json) is a complete config with one GPU, split and peer. Start Basalt with it, then pick an entry in OpenCode. Basalt reloads the model in that mode when you send the next message.

![The same Qwen4 model listed once per GPU mode in OpenCode](assets/gpu-modes.png)

| Mode | What the cards do |
| --- | --- |
| One GPU (no `gpu-mode`) | One card runs the model. |
| `split` | Each card holds some of the layers. |
| `peer` | The main card runs every layer, and the other cards help it. |
| `tensor` | Two cards share every layer. |

Not every model runs in every mode. Basalt's [GPU page](https://github.com/jesdga95/basalt/blob/main/docs/configuration/gpus.md) lists what each model supports.

A switch takes as long as a model load. With Qwen4 35B A3B on two RTX 5060 Ti cards, it took 22 to 30 seconds. Other chats on the same server wait during that time.

## What is filled in

| OpenCode setting | Where it comes from |
| --- | --- |
| Models | Every model in Basalt's config, loaded or not |
| Context limit | The context size that Basalt reports, or 32,768 if it reports none |
| Output limit | Half the context, at most 32,000 tokens |
| Image input | On when Basalt reports it for the model |
| Tool calls | On, unless Basalt says that the loaded model has no tool support |
| Thinking levels | One variant per level that Basalt supports, such as `none`, `low`, `high` or `max` |

If two servers have a model of the same name, the plugin adds the provider ID to both names, for example `Qwen4 35B A3B (basalt-big)`. It leaves out a model that Basalt failed to load, unless the model was already in the list.

Names and limits that you write in `opencode.jsonc` take priority over these.

The plugin checks each server every 30 seconds. When a server stops, its last model list stays. After you edit the config, the changes apply without a restart.

## Limits

- The plugin only reads from Basalt. It does not start the server, and it does not load or unload models itself.
- When you send a message to a model that is not loaded, Basalt loads it first. The first reply then takes longer.
- If Basalt is off when OpenCode starts, its models appear within 30 seconds after Basalt starts.
- Do not add `discovery` to a Basalt provider in newer OpenCode versions. It can overwrite what this plugin fills in.
- A key that you save with `/connect` is not used. Put the key in `opencode.jsonc`.
- Tested on Linux with OpenCode 2.2.6 and 2.6.7, and with Basalt 0.10.0 and 0.11.0. The tests used one GPU and two GPUs in split, peer and tensor mode.

## If no models appear

1. Open `http://127.0.0.1:8080/health`. The reply must contain `"service": "basalt"`.
2. If the reply says `"api_key": true`, set `apiKey` as shown above.
3. Run `opencode plugin list` and check that the plugin loaded.

## Development

```bash
pnpm install
pnpm typecheck
pnpm test
```

To try a local copy, put the absolute path of the folder in `plugins` in `opencode.jsonc`.

`src/basalt.ts` holds everything specific to Basalt. `src/local.ts` does the polling and registration, and follows the behavior of OpenCode's own local providers.

## Related projects

- [llama-sync](https://github.com/mattzink/llama-sync) covers llama.cpp and Basalt, with per-model options.
- [opencode-models-discovery](https://github.com/yuhp/opencode-models-discovery) works with many local servers and also supports OpenCode 1.x.
- [opencode-basalt-monitor](https://github.com/and1lou/opencode-basalt-monitor) shows Basalt's speed and memory use in OpenCode Desktop.

This is an unofficial project. It is not affiliated with OpenCode or Basalt.

## License

[MIT](LICENSE)
