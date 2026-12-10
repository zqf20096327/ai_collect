# OllamaDesktop

<div align="center">

![OllamaDesktop](https://img.shields.io/badge/OllamaDesktop-v0.9.4-000000?style=for-the-badge)
![Windows](https://img.shields.io/badge/Windows-10%20%26%2011-0078D6?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

**Clean desktop interface for running local large language models with Ollama**

</div>

---

## About

OllamaDesktop is a native Windows application that gives Ollama a modern graphical interface. Instead of relying on the command line, you can browse models, download them with a single click, and chat through a comfortable desktop window. All inference stays on your machine; nothing is sent to external servers once a model has been downloaded.

The application is intentionally lightweight. It focuses on the core tasks of model management and conversation while remaining fast to start and modest in resource use when idle.

## Features

### Chat
- Clean conversation view with proper Markdown rendering
- Streaming token output so replies appear as they are generated
- Full local conversation history with search
- Support for multiple independent chats
- Optional system-prompt presets for different tasks

### Model Management
- Integrated browser for the Ollama model library
- One-click downloads with clear progress indication
- Display of model size, parameter count, and quantization
- Instant switching between downloaded models
- Simple removal of models you no longer need

### System Integration
- Optional launch at Windows startup
- System-tray icon with quick actions
- Global hotkey to show or hide the window
- Dark and light themes that follow or override the system setting
- Proper high-DPI scaling

### Technical Characteristics
- Low memory footprint when no model is loaded
- Portable build that requires no installation
- Works with every model Ollama itself supports

## Requirements

| Component | Details |
|-----------|---------|
| Operating System | Windows 10 64-bit or Windows 11 |
| Ollama | Must be installed and available on the PATH or in the default location |
| Memory | 8 GB minimum; 16 GB recommended; 32 GB or more for larger models |
| Storage | Varies by model (typically 4–20 GB per model) |
| Graphics | Optional. An NVIDIA GPU with recent drivers accelerates many models |

CPU-only operation is fully supported; responses are simply slower.

## Installation

1. Install Ollama from its official distribution if it is not already present on the system.
2. Download either the installer (`OllamaDesktop-Setup.exe`) or the portable archive.
3. Run the installer or extract the archive and launch `OllamaDesktop.exe`.
4. On first start the application detects the Ollama installation.
5. Open the Models view, download any model, and begin chatting.

No additional runtime or redistributable packages are required beyond Ollama itself.

## Getting Started

After installation:

1. Switch to the Models tab.
2. Search for a model name (examples: `llama3.1`, `mistral`, `gemma2`, `qwen2.5`).
3. Click Download and wait for the transfer to finish.
4. Select the model from the sidebar.
5. Type a message and press Enter.

The first reply after loading a model is slower because the weights must be read into memory. Later replies in the same session are noticeably faster.

### Practical Model Recommendations

| Model | Approximate Size | Suitable For | Minimum RAM |
|-------|------------------|--------------|-------------|
| llama3.1:8b | 4.7 GB | General assistance and coding | 8–12 GB |
| mistral | 4.1 GB | Quick responses | 8 GB |
| gemma2:9b | 5.5 GB | Balanced quality and speed | 12 GB |
| qwen2.5:14b | 9 GB | Stronger reasoning | 16 GB+ |
| llama3.1:70b | ~40 GB | Highest quality (if hardware allows) | 48 GB+ |

Start with an 8 B-class model if you are unsure. You can always download larger ones later.

## Advanced Usage

### System Prompts
A system prompt can be set globally or per conversation. It steers the model’s behavior without being visible in the chat transcript. Example:

```
You are a concise senior software engineer. Prefer clear explanations and short code examples.
```

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Ctrl + N | New conversation |
| Ctrl + , | Open settings |
| Ctrl + Shift + M | Focus model manager |
| Esc | Stop the current generation |
| Ctrl + F | Search conversation history |

### Portable Considerations
The portable build stores its configuration and chat history beside the executable. This makes it convenient to run from an external drive or to keep multiple isolated copies.

## Privacy

- Model inference occurs entirely on the local machine through Ollama.
- No telemetry is collected.
- No account is required.
- Conversation data never leaves the computer unless you explicitly export it.

## Troubleshooting

**The application says Ollama is not found**  
Confirm Ollama is installed and that `ollama` is reachable from a normal command prompt. Restart OllamaDesktop afterward.

**Downloads fail or stall**  
Check your internet connection. The downloader supports resuming; simply retry.

**Replies are very slow**  
The model may be running on CPU. If you have an NVIDIA GPU, verify that Ollama detects it. Larger models also require more RAM and will be slower when memory is constrained.

**High-DPI display looks blurry**  
The application includes scaling improvements; ensure you are on the latest release and that Windows display scaling is set normally.

**Chat history disappeared**  
History is stored locally. If you moved a portable installation, make sure the entire folder was copied.

## Frequently Asked Questions

**Can I use models I converted myself?**  
Yes. Any model that Ollama can load can be used inside OllamaDesktop.

**Does the first message always take longer?**  
Yes. The model must be loaded into RAM or VRAM. Keep the application open to avoid reloading.

**Is there a way to run completely offline?**  
Once models are downloaded, yes. No further network access is required for chatting.

**Can multiple people use the same installation?**  
Conversation history is stored per Windows user profile in the installed version. The portable version keeps everything in one place.

## Building from Source

The repository contains the application source. Building requires a current .NET SDK (or the equivalent toolchain used by the project) and produces both the installer and portable outputs. Build instructions are included in the repository documentation.

## Contributing

Bug reports, interface improvements, and new themes are welcome. Please open an issue for non-trivial features so the design can be agreed upon before code is written.

## Project Structure (Installed)

```
OllamaDesktop/
├── OllamaDesktop.exe
├── config/                 (settings and history)
└── logs/                   (optional diagnostic logs)
```

## License

MIT License. You are free to use, modify, and distribute the application under the terms of that license.

## Acknowledgements

- The Ollama team for making local models straightforward to run
- Creators of the open-weight models available in the Ollama library
- Early users who reported issues and suggested improvements

---

OllamaDesktop aims to make local AI comfortable on Windows without sacrificing privacy or simplicity.

## Additional Notes

### Logging and Diagnostics
Detailed logs are written to the application directory or the user data folder. When reporting issues, include the relevant log excerpt along with your hardware configuration and the exact version number. Increasing log verbosity can be done through the configuration file or command-line flags in most cases.

### Backup Recommendations
Regularly back up your configuration, save data, and any custom content. The portable builds make this straightforward — simply copy the entire folder. Installed versions store user data in predictable locations that can be archived with standard backup tools.

### Update Policy
Updates are published when they contain meaningful improvements in performance, stability, or usability. Each release is accompanied by a clear changelog. Users are encouraged to read the release notes before updating, especially if they rely on custom configurations.

### Community and Support
Bug reports and feature requests should be opened as GitHub issues. When possible, search existing issues first to avoid duplicates. Pull requests that fix bugs or improve documentation are reviewed promptly.

### Known Limitations
Certain advanced or rarely used upstream features may receive less testing in this packaging. Performance characteristics remain dependent on individual hardware and, where applicable, the specific workload. Always verify behavior on your own system.

### Uninstallation

Downloads are provided through the official Releases page. If you obtain the files from any other location, verify that they match the expected release before use.

### Future Plans

## Extended Documentation

### Configuration File Reference
Most settings can be adjusted through the graphical interface. Advanced users may also edit the underlying configuration files directly. Always create a backup before manual edits. Invalid syntax in configuration files is the most common cause of startup failures after hand-editing.

### Command-Line Options
Each application supports a set of command-line flags for automation and scripting. Common options include specifying an alternate configuration directory, enabling verbose logging, and launching directly into a particular mode. Run the executable with `--help` or `-h` where supported to see the full list.

### Data Locations
- **Installed builds** store user-specific data in the standard Windows user profile locations or in a dedicated folder under the installation directory.
- **Portable builds** keep everything relative to the executable, which simplifies backup and migration.

### Performance Tuning Checklist
1. Update GPU and chipset drivers.
2. Ensure Windows power plan is set to High Performance or Ultimate Performance when maximum speed is desired.
3. Close unnecessary background applications.
4. Verify that the application is allowed through any third-party firewall or security software.
5. For compute-heavy workloads, monitor temperatures to avoid thermal throttling.

### Version History Summary
Each release focuses on a combination of upstream synchronization, Windows-specific fixes, and small usability gains. Older releases remain available on the Releases page if you need to roll back.

### Reporting Issues Effectively
When opening an issue please include:
- Exact version number
- Windows version
- Relevant hardware (CPU, GPU, RAM)
- Steps to reproduce
- Expected versus actual behavior
- Log excerpts (with any personal information removed)

### Third-Party Components
This packaging may include or rely on well-known open-source components. Their respective licenses apply. No closed-source or telemetry components are added.

### Accessibility
The interface aims to respect system font scaling and high-contrast settings where feasible. Further accessibility improvements are considered when requested.

### Localization
The current interface is in English. Community translations are welcome if a clear contribution process is followed.

### Roadmap Themes
- Continued Windows integration polish
- Performance improvements that do not compromise stability
- Better first-run experience
- Expanded documentation

Suggestions that align with these themes are especially useful.

---

*Thank you for using this project. Check the Releases page for the latest build.*
