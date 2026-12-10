# FreqtradeEnhanced

<div align="center">

![FreqtradeEnhanced](https://img.shields.io/badge/FreqtradeEnhanced-2026.12-F7931A?style=for-the-badge)
![Windows](https://img.shields.io/badge/Windows-Ready-0078D6?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

**Self-contained Windows distribution of the Freqtrade crypto trading bot**

</div>

---

## About

FreqtradeEnhanced is an unofficial Windows packaging of Freqtrade, the widely used open-source cryptocurrency trading bot. The upstream project is powerful but traditionally requires a Python environment, which creates friction for many Windows users. This distribution removes that barrier by shipping a ready-to-run installer and a portable build.

Sample configuration files, a working web interface, and FreqAI support are included so you can begin experimenting quickly. The core trading engine remains Freqtrade; only the packaging and Windows-specific convenience layers are added.


## Features

- Fully self-contained Windows binaries (no separate Python installation required)
- Graphical installer and portable archive
- Web UI enabled and pre-configured for local access
- FreqAI machine-learning module included
- Example configuration and sample strategies for learning
- Dry-run mode active by default in the sample config
- Support for the major exchanges already handled by Freqtrade
- Telegram remote control ready to be enabled
- Straightforward strategy and configuration file management
- Optional helpers for running at Windows startup

## Requirements

- Windows 10 or Windows 11 (64-bit)
- Reliable internet connection
- Exchange account and API keys (begin with dry-run)
- Basic understanding of the risks involved in automated trading

8 GB of RAM and an SSD are recommended if you plan to run the bot continuously or use FreqAI.

## Installation

### Installer
1. Download `FreqtradeEnhanced-Setup.exe`.
2. Run the installer and follow the prompts.
3. Launch the application. The local web interface becomes available at the usual address (typically `http://127.0.0.1:8080`).

### Portable
1. Download and extract the portable `.zip`.
2. Run the included launcher batch file or the main executable.
3. Open the web interface in a browser.

All user data lives inside the `user_data` directory, making backups and migration simple.

## Configuration Basics

A sample `config.json` is supplied. Important practices:

- Leave `"dry_run": true` until you have thoroughly tested
- Create exchange API keys that allow trading but explicitly disable withdrawals
- Never commit or share a configuration file that contains real keys
- Use a strong, unique password for the web interface if you enable remote access

After editing the configuration you can start the bot from the web UI or from the command line with a strategy name.

## Typical Workflow

1. Edit the sample configuration with your exchange name and API credentials.
2. Choose one of the included sample strategies or add your own.
3. Start the bot in dry-run mode.
4. Watch open trades, profit curves, and logs in the web interface.
5. Run backtests on historical data to evaluate changes.
6. Only after extended dry-run observation consider switching the dry-run flag off with a small allocation.

## Dry-Run and Live Trading

| Mode | Behavior | Capital at Risk |
|------|----------|-----------------|
| Dry-run | Simulated orders against live market data | None |
| Live | Real orders placed on the exchange | Real funds |

Dry-run is the correct starting point for every new strategy or configuration change.

## FreqAI

FreqAI is present and functional. It can train models on historical data and supply predictions to strategies. Configuration examples are included, but successful use requires understanding of both the FreqAI documentation and machine-learning pitfalls such as overfitting.

## Backtesting

Backtesting uses the same engine as upstream Freqtrade. Historical data can be downloaded through the provided tools and strategies evaluated over chosen date ranges. Results appear in the console and can be inspected further in the web UI.

## Security Recommendations

- Store API keys only in the local configuration file
- Prefer exchange IP whitelists when available
- Disable withdrawal permissions on every API key used by the bot
- Keep the host operating system updated
- Restrict web-interface access to localhost unless you have a clear reason and proper authentication

## Troubleshooting

**Web interface does not open**  
Confirm the process is running and note the port shown in the console or launcher window. Another application may already be using the default port.

**Bot immediately stops**  
Check the log files inside `user_data/logs`. The most common causes are an invalid configuration or missing strategy file.

**No trades are opened in dry-run**  
The strategy’s entry conditions may simply not be met by current market data. This is normal. Examine the logs for the strategy’s decision process.

**High CPU usage**  
FreqAI training or frequent pairlist refreshes can increase load. Adjust the relevant settings or schedule heavy tasks for off-hours.

## Frequently Asked Questions

**Is Python required?**  
No. The Windows builds are self-contained.

**Is this the official Freqtrade release?**  
No. It is an independent packaging project.

**Can several instances run at once?**  
Yes. Use separate configuration files and distinct ports.

**Where should I look when something fails?**  
The log directory under `user_data/logs` contains the detailed output.

**Will the bot be profitable?**  
Profitability depends entirely on the strategy, market conditions, and risk management. The majority of publicly shared strategies do not produce consistent profits. Treat the software as a tool for research and execution, not as a source of guaranteed returns.

## Project Layout

```
FreqtradeEnhanced/
├── freqtrade.exe
├── user_data/
│   ├── config.json
│   ├── strategies/
│   ├── data/
│   └── logs/
├── Start-Freqtrade.bat
└── README.md
```

## Contributing

Windows-specific fixes, packaging improvements, and clearer documentation are welcome. Please open an issue before submitting large pull requests.

## License

Packaging, launchers, and documentation in this repository are under the MIT License.  
Freqtrade itself is licensed under GPL-3.0; that license continues to apply to the trading engine.

## Credits

- The Freqtrade developers and community
- The CCXT project for exchange connectivity
- Contributors who share strategies and research

---

Use FreqtradeEnhanced as a convenient way to run a well-known open-source trading bot on Windows. Trade only with capital you can afford to lose and always begin in dry-run mode.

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

### File Integrity
Downloads are provided through the official Releases page. If you obtain the files from any other location, verify that they match the expected release before use.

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
