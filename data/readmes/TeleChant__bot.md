# TeleChant

**English** · [繁體中文](README.zh.md) · [日本語](README.ja.md)

TeleChant runs your local ComfyUI image workflow from Telegram. Send a prompt in a topic, follow the job's progress, and get the image as a reply to your message.

- Change the checkpoint, sampler, steps, CFG, resolution, and upscale factor from Telegram.
- Cancel a job, generate more variations, or download the original PNG.
- Use the bot in Telegram groups with Topics enabled.

TeleChant is an independent project. It is not affiliated with ComfyUI or Telegram.

## Quick start

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) and create a bot token in [BotFather](https://t.me/BotFather). Host setup can reuse an existing ComfyUI installation or install a pinned version into a new workspace.

### Access and local GPU use

Members who can use the bot can submit jobs to your local ComfyUI, consuming GPU time and sharing the queue. Add the bot only to groups you trust.

In the [BotFather Mini App](https://t.me/BotFather), select your bot, open **Access**, turn on **Restrict bot usage**, and add the intended accounts under **Allowed users**. Telegram manages this setting separately from TeleChant's group owner and administrator permissions. TeleChant does not maintain a per-user allowlist for image generation. Before relying on the Telegram setting in groups, use a separate test bot and check both group prompts and image buttons with an allowed account and an account outside the list.

Follow applicable laws when deploying the bot and when generating or sharing images.

### Install and run

```sh
git clone https://github.com/TeleChant/bot.git
cd bot
```

Copy `.env.example` to `.env`, and enter your token as `TELEGRAM_BOT_TOKEN`. Then start the bot:

```sh
uv run --locked --no-dev bot.py
```

Set `COMFYUI_DIR` to reuse an existing ComfyUI checkout or Windows Portable bundle. When this variable is unset, a fresh installation uses the `ComfyUI/` directory inside TeleChant. Only the [bot owner](#bot-owner) can install host components from Telegram, and also needs administrator access in the requesting group. Register the owner before the first installation.

Stop the current bot gracefully and wait for it to exit before starting it again with the same token. Telegram can redeliver an update after a crash if the bot acted on it before acknowledging it.

Enable Topics and give the bot permission to manage topics. In General, send `/start@YourBotUsername`. A ready installation goes straight to group activation. If components are missing, the Bot owner gets a list in General with the packages, the models, and the disk space they need. Select **Hires upscaling** or **Image to tags** if you want them, then press **Install on host**. Without a selection, only image generation is installed. The installation runs in the background, the bot updates its progress, and lists the result at the end. Anything that could not be installed has a **Try again** button. On failure, send `/start` again. Finished downloads are kept. Pick a language after activation, then create a topic and send a prompt.

The bundled SDXL checkpoint is about 6.94 GB and requires enough memory to run SDXL. In an active group, the Bot owner can send `/start` again at any time to add hires upscaling (about 67 MB) or image to tags (about 1.26 GB). Nothing is shown if both are installed. If the disk is too full, the bot says how much space is missing and does not start a download. If an optional component could not be installed, images still work. On the host, `setup_host.py --upscale` or `--tagger` installs the same components. TeleChant needs Python 3.10 or later, which `uv` provides. Setup gives a fresh ComfyUI its own Python 3.13. If an unfinished installation already has an environment, Python 3.10 to 3.14 works. With another version, setup stops and names the folder to remove. For an existing ComfyUI, its authors recommend Python 3.12 to 3.14. Fresh installations support Apple Silicon, Linux AMD/NVIDIA, and Windows NVIDIA. For Windows AMD, set `COMFYUI_DIR` to an official ROCm Portable bundle. If automatic detection cannot choose a backend, run `setup_host.py` on the host with `--backend mac`, `nvidia`, `amd`, or `cpu` as appropriate. CPU generation can be slow.

If the default workflow `data/workflow.local.json` is missing, cannot be read, or lacks nodes that the bot needs, the Bot owner sends `/start` and can rebuild it. If a model of the workflow is missing or damaged, the same message offers the installed models and the default model. The old file is kept as `data/workflow.old-1.local.json`, with the next free number. The settings of groups and topics stay the same. A workflow that works is never changed.

TeleChant keeps everything that it writes in `data/`, such as the settings of groups and topics, the workflows, and the Bot owner. To back it up or move it to another computer, stop the bot and copy `data/` and `.env`. Only your own user account can read the folder on macOS and Linux. If you write the output of the bot to a file, use `data/bot.log`, and create the folder before the first start.

`/start` sets up each group once. Use `/settings` to change its language later. Each group has its own control topics and saved generation and tagging settings. The ComfyUI engine, queue, and start and stop controls are shared across groups.

Only group owners and administrators can change their group's generation settings, edit the negative prompt, adjust the tagging threshold, or use the manual ComfyUI start and stop controls. Changes from other members are silently ignored. Group members who can use the bot can view settings and generate images. A generation job starts ComfyUI automatically when needed. Only the person who submitted a job or a group administrator can cancel it. Jobs started from an image button belong to whoever pressed it.

Group owners and administrators can toggle **Chat-only mode** in the temporary settings panel opened by `/topic_settings` in a topic they created. A chat-only topic still accepts `/topic_settings` from those administrators. Turning the mode off restores image generation and tagging. Saved topic modes carry over when the bot restarts.

Jobs submitted before the switch still finish and post their results. The bot silently ignores button presses on those messages while chat-only mode is active.

Open `/topic_settings` in a topic used for generation to see its defaults. Group administrators can change individual fields or restore inheritance from the group. Enter `-` for the topic negative prompt to use an empty value. Group forced prompts still apply.

### Bot owner

If no owner is registered when the bot starts, it prints an eight-character code, a link, and a QR code on the host. Scan the QR code with your phone or open the link, and press **Start**. You can also send the code to the bot in a private chat. The QR code appears only in a terminal that is large enough and supports colors. The first person to submit the correct code becomes the owner and can install host components from Telegram. Image generation and group settings work without an owner.

The code is valid for 10 minutes and works once. Restarting the bot or entering five wrong codes invalidates it. If it has expired, send it to the bot and select **Request a new code**. New codes appear only on the host. If other people keep entering wrong codes before you register, limit access with **Allowed users** in BotFather and restart the bot. When the bot runs in the background, look for the code wherever its output goes, such as `data/bot.log`. Keep that file private.

The owner's numeric Telegram user ID is stored in `data/owner.local.json`. On macOS and Linux, only the system user running the bot can read or change it. On Windows, access follows the permissions of the TeleChant folder. To register again, stop the bot, delete this file, and restart the bot. If the file is damaged, owner access is disabled and registration stays closed until you restore or delete the file and restart.

### Spoilers

Administrators can turn on **Hide images as spoilers** in the group's `settings` topic or in `/topic_settings`. A topic can use its own choice or inherit the group's. New images are then covered until someone taps them. The setting is off by default.

While a job is queued or running, use the button beside **Cancel** on its progress message to change all of its images. The button shows the current state: 🙈 means that the images are spoilers, and 🙉 means that they are not. If Telegram delays the update of this button, you may have to wait before you can switch back, or use the buttons on the finished photos. Each finished photo has its own button. Only the person who submitted the job or a group administrator can use these buttons. If the submitter cannot be identified, only administrators can. Known limitation: if the connection fails after Telegram has received a photo, the photo can be sent twice. The progress button then changes only the second one. Use the button on the other photo. If the bot restarts just after you use a spoiler button, an image that you then tune from it can use the earlier state. You can change it with its own button.

Rerolls, hires, and tuned images stay hidden if the source image is hidden or the current default is on. Telegram cannot hide files, so images from the **Send original** button are not covered.

## Workflows

Group owners and administrators can send `/start` in a private chat with the bot and choose a group to manage its forced positive and negative prompts. Reply to the editor with the new text or with `-` to clear it. These prompts come first in their respective positive or negative inputs for new generations, rerolls, hires, and tuned images in that group. Both photos and original images sent to the group omit prompt metadata.

The [bot owner](#bot-owner) also sees **All groups** in this private menu. Forced prompts set there apply to every group and come before the group's own forced prompts. The forced negative prompt for all groups is `NSFW` by default, even before an owner is registered. The owner can reply with `-` to turn it off. It then stays off after a restart. Group administrators see that such prompts exist, but cannot view or change them. They are stored in `data/forced-prompts.local.json`, which must be a regular file, not a symbolic link. If this file is damaged, the bot stops at startup until you restore it, or delete it to return to the defaults.

If the same term appears in more than one layer, it is sent once, in its earliest position. Matching ignores letter case and spaces around the term. Terms with brackets, braces, or backslash escapes, such as `(nsfw:1.2)`, are always kept. Terms are also kept in any layer with unmatched brackets, and in your own prompt if it contains comments. Comments (`/* */` and `//`) are removed when you save a forced prompt, so a URL is cut at `//`. If a forced prompt has an unclosed `{`, the missing `}` is added when it is sent. Saved settings and the original prompt recorded in local images are not changed.

Each group's `negative` topic controls its default negative prompt for new images, rerolls, and hires. The group starts with the currently configured workflow's default. Send `-` in the topic to use an empty default. The forced negative prompt configured in the private chat comes before the effective negative prompt.

Host setup prepares `data/workflow.local.json` with the selected checkpoint. The first image can be generated with the base workflow. Selecting an upscaler during initial setup also includes the example's optional high-resolution pass. For a manual setup, start with the [example workflow](examples/text-to-image-hires.json) and configure the model names.

To use a different workflow, replace `data/workflow.local.json` with its editable JSON. Follow the example's structure, with a single primary KSampler and separate CLIP Text Encode nodes for the positive and negative prompts. The workflow provides the initial group defaults. Telegram edits are stored per group. Rerolls and hires retain the source image's generation parameters and use the requesting group's current negative and forced prompts.

TeleChant submits workflows to ComfyUI at `127.0.0.1:8188` with [Comfy CLI](https://docs.comfy.org/comfy-cli/reference). Group owners and administrators can use **ComfyUI launch profile** under `/start` to choose Auto, Mac on Apple Silicon, or AMD/NVIDIA on Linux and Windows, and then select **Up**. The profile applies to the host across groups. Both **Up** and automatic wake-up use it. A running ComfyUI server is used as-is. Telegram receives the images the bot sends.

On a manual installation, TeleChant looks for the workspace's `.venv` or `venv`, then for an active ComfyUI environment. On [Windows Portable](https://docs.comfy.org/installation/comfyui_portable_windows), set `COMFYUI_DIR` to the bundle root or the inner `ComfyUI` folder. TeleChant checks the GPU backend in the bundled Python and starts the portable build with it. Use `COMFY_LAUNCH_ARGS` in `.env` for local launch flags. TeleChant uses the input and output folders that the running ComfyUI reports, and keeps using them while ComfyUI is off. Before the first report, it follows these flags. If you start ComfyUI yourself, use absolute paths for its input and output folders. Automatic idle shutdown applies to CLI-managed servers and portable processes started by the current TeleChant process.

Use **Upscale model** in the group settings or `/topic_settings` to choose from models recognized by the running ComfyUI. A topic can inherit its group default. With both set to inherit, the bot uses the model in the workflow. Upscale factor has its own control.

If ComfyUI no longer has the checkpoint or upscaler that a group or topic uses, new images use the host's default model, and the progress message names both. The settings do not change, so the model is used again when it comes back. Rerolls and hires keep the source image's checkpoint. If it is missing, use **Tune** to choose another one. They use the upscaler from the current settings. If that one is missing, choose another in the settings.

### Image folders

Images are saved in ComfyUI's output folder, with one folder for each topic:

```
TeleChant/Group name (1234567890)/Topic name (33)/
```

The bot finds a folder by the number in parentheses. You can change the name in front of it, but keep the number, or the buttons on its images stop working. A folder keeps its first name when the group or topic is renamed. If the bot has not seen a topic's name yet, the folder is called `Topic (33)`. Tuned images are saved with their source topic. A custom filename prefix in the workflow is used inside the topic's folder. If you change the prefix, these cases are not guaranteed to work: a very long prefix, a prefix that starts with `@`, or one that looks like the folders above. Do not use links as folders.

Images that you create in ComfyUI itself stay where they are.

### Image to text

The Bot owner sends `/start` in the forum group, selects **Image to tags**, and installs it. This is the same for new and existing installations. A running ComfyUI must restart to load the new node. If the bot started it, it restarts by itself when all images are done. If you started it yourself, restart it yourself when the images are done.

You can also run this from the TeleChant checkout:

```sh
uv run --locked --no-dev setup_host.py --tagger
```

This uses `COMFYUI_DIR` from `.env`. If it is unset, add `--workspace /path/to/ComfyUI`. If ComfyUI was already running, the Bot owner sends `/start` and follows the message to restart it, so that it loads the installed node. Then send `/settings` in the group to create its `wd tagger` topic.

For a custom Image-to-Tag workflow, replace `data/tagger.local.json` with it and restart TeleChant. The [example workflow](examples/image-to-text.json) shows the WDTagger threshold. Both WDTagger and PreviewAny must be available in the running ComfyUI.

Give the bot the **Delete Messages** administrator permission if you want it to remove photos and image files posted in the `settings` topic. The bot handles these images without a reply.

## Content filter

Administrators can open **Content filter** directly from the panel in the group's `settings` topic. Send ordinary text there to refresh the panel. Add literal words or phrases using the [example list](examples/content-filter.txt). Select **Show blocked terms** to view and copy the full saved list. Each group has its own list and image-tagging threshold. Jobs keep the rules that were in effect when they entered the queue.

**Prompt filtering** checks the effective positive prompt before generation. This covers text that goes through the bot: prompts from Telegram, tuned prompts, and forced prompts, exactly as they are sent. This is guaranteed only for standard workflows, which have one image path and use the nodes that this README supports, such as [this example with optional hires](examples/text-to-image-hires.json). If you change a workflow, you are responsible for what it sends. To check the finished images, also enable generated-image review. **Generated-image review** also checks each generated image's tags. Install Image-to-Tag first, then select **Check WDTagger and enable image review**. The bot must complete a test Image-to-Tag job before it enables the setting. If an enabled check matches a blocked term or cannot be completed, the bot sends no images from the job.

## Development

```sh
uv run --locked pre-commit install
uv run --locked pre-commit run --all-files
```

The hook formats Python files with Black using the version in `uv.lock`.

## License

[MIT](LICENSE). ComfyUI, third-party nodes, and model weights have their own licenses.
