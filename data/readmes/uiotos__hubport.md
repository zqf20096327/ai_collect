<div align="center">

<img src="assets/hubport-logo-512.png" width="96" height="96" alt="HubPort" />

# HubPort Protocol Agent

**Tired of integration pain and endless debugging? Use HubPort.**

An AI-native IoT platform and the connection & integration foundation for AI applications.
Upload an interface document, generate the protocol driver automatically, verify the connection, and keep it as a reusable capability asset.

[Website](https://www.hubport.cn/) · [Live demo](https://chat.hubport.cn/) · [Download](https://chat.hubport.cn/#/more/download) · [Whitepaper](https://www.hubport.cn/hubport-whitepaper/hubport-whitepaper.html) · [简体中文](README.zh-CN.md)

</div>

---

## What is HubPort

HubPort turns device and system integration from custom project work into a reusable product capability.

Hand it an interface document — PDF, Word, a documentation URL, a vendor SDK, or even a one-line description — and it generates the protocol driver and point table, verifies the connection with a smoke test, and stores the result as a reusable capability asset for the next project.

- **Who it is for**: sensor and device manufacturers, system integrators, and engineering teams in factories, campuses, data centers, and laboratories.
- **What it solves**: fragmented protocols, hand-written drivers, tedious point configuration, long integration cycles, legacy systems that cannot be changed, and AI agents that cannot reach real devices.
- **How it is delivered**: installable Studio / Runtime clients, privately deployed, with data staying on your own infrastructure.

## Core capabilities

| Capability | Description |
| --- | --- |
| **AI driver generation** | Upload interface docs (PDF / Word / URL / SDK) or describe the device in one sentence; HubPort generates the protocol driver and point table. Standard protocols need no coding. |
| **Studio / Runtime separation** | AI is used at creation time. The runtime has zero AI dependency, executes deterministically, and runs fully offline. |
| **Native MCP / CLI / Skills** | Device capabilities can be called safely by AI tools such as Cursor and Codex, with permissions and audit. |
| **Zero changes to legacy systems** | Wrap the existing system non-intrusively; it keeps running while its capabilities become callable. |
| **Cross-platform** | Windows, macOS, Linux, and Android, including HarmonyOS and openEuler environments. |
| **Domestic-stack ready** | Adapts to DMDB (达梦), KingbaseES (人大金仓), and other domestic databases; points and models can be reconfigured at runtime without downtime. |

## Install and quick start

1. **Download** the installer for your platform from the download center: <https://chat.hubport.cn/#/more/download>
2. **Install**:
   - Windows: run the `.exe` and allow the UAC prompt once.
   - macOS: open the `.pkg` and follow the installer.
   - Linux: `sudo dpkg -i hubport-*.deb`; for air-gapped hosts, extract the `.tar.gz` and run `install.sh`.
   - Android: install the `.apk`.
3. **Open** the address printed by the installer. The current default local entry is <http://localhost:5009>. The service is registered as a system service and starts on boot.
4. **Create the first administrator account**, then hand an interface document to the agent in the chat, confirm the generated access plan, and start the driver on the Devices page.

No Node.js or database runtime needs to be installed separately — the installer ships with everything.

## Supported platforms

| Platform | Architectures | Package |
| --- | --- | --- |
| Windows | x64 / arm64 | `.exe` |
| macOS | Intel x64 / Apple Silicon arm64 | `.pkg` |
| Linux | x64 / arm64 / armv7 | `.deb` (plus `.tar.gz` for air-gapped hosts) |
| Android | arm64 / armv7 / x64 | `.apk` |

Linux x64 packages target glibc 2.17 and above, covering older production environments such as CentOS 7.

## Protocols and scenarios

More than 100 industrial / IoT protocol drivers are available, including Modbus RTU/TCP, OPC UA, BACnet, MQTT, Siemens PLCs, meters, access control, elevators, HVAC, energy systems, and interfaces such as WMS, AGV, DCS, OA, and attendance systems. Private protocols can be added through the driver framework or generated from an interface document.

Typical scenarios: smart factories, smart campuses and buildings, energy / water / transportation, system integration, research and teaching laboratories, and OEM device integration.

## Deployment modes, licensing

HubPort is deployed privately. Three modes share one engine: system integration, industrial soft gateway, and device integration. The free edition covers AI chat, the access engine, SQLite storage, device discovery, and IT-side northbound APIs; single-host and platform licenses add OT-side APIs, time-series storage, offline buffering, private driver libraries, AI video, clustering, and multi-tenancy.

All editions are private deployments — your data never leaves your infrastructure. See the [website](https://www.hubport.cn/) for details.

## Links

| Item | URL |
| --- | --- |
| Website | <https://www.hubport.cn/> |
| Live demo | <https://chat.hubport.cn/> |
| Download center | <https://chat.hubport.cn/#/more/download> |
| Whitepaper | <https://www.hubport.cn/hubport-whitepaper/hubport-whitepaper.html> |
| System integration | <https://www.hubport.cn/system.html> |
| Industrial soft gateway | <https://www.hubport.cn/gateway.html> |
| Device integration | <https://www.hubport.cn/device.html> |
| Contact | <https://www.hubport.cn/contact.html> |

## About this repository

This repository publishes HubPort product information, download entry points, and issue tracking. It does **not** contain the product source code. Documentation and images are licensed under [CC BY 4.0](LICENSE); the HubPort name and logo are brand assets. For usage questions, open an issue with the version, platform, and reproduction steps — never paste credentials or customer data.

**Keywords**: HubPort, IoT, Internet of Things, AI-native IoT platform, AIoT, protocol agent, device agent, industrial protocol, Chinese: 物联网、AI 原生物联网平台、协议智能体、设备智能体, Modbus, OPC UA, BACnet, MQTT, PLC, SCADA, data acquisition, device integration, protocol driver, driver generation, edge gateway, industrial gateway, MCP
