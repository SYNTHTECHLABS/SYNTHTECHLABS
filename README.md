<p align="center"><a href="https://synthtechlabs.github.io/"><img src="https://synthtechlabs.github.io/assets/img/logo-192.png" width="110" alt="SYNTH Tech Labs"></a></p>
<h1 align="center">SYNTH.UNIVERSE</h1>
<p align="center"><b>Build your own mobile infrastructure.</b><br>
An open-source control center and a set of tools for Android and Termux. Local, no cloud, Apache-2.0.</p>
<p align="center"><a href="https://synthtechlabs.github.io/">Website</a> · <a href="https://synthtechlabs.github.io/de/">Deutsch</a> · <a href="https://github.com/SYNTHTECHLABS/synth-control">Get the Control Center</a> · <a href="https://synthtechlabs.com">synthtechlabs.com</a><br><a href="https://synthtechlabs.github.io/support/">Help &amp; support</a> · <a href="https://synthtechlabs.github.io/de/support/">Hilfe &amp; Support</a> · <a href="https://synthtechlabs.github.io/credits/">Credits</a></p>

## Tools

| Tool | What it does | Source |
|---|---|---|
| [SYNTH.CONTROL](https://synthtechlabs.github.io/projects/control/) | The control center — installs, starts and manages all tools. | [repo](https://github.com/SYNTHTECHLABS/synth-control) |
| [SYNTH.PAYPAL SYNC](https://synthtechlabs.github.io/projects/paypal-sync/) | Shopify tracking numbers into PayPal, automatically. | [repo](https://github.com/SYNTHTECHLABS/synth-paypal-sync) |
| [SYNTH.BACKUP](https://synthtechlabs.github.io/projects/backup/) | Back up, verify, restore — without data loss. | [repo](https://github.com/SYNTHTECHLABS/synth-backup) |
| [SYNTH.HEALTH](https://synthtechlabs.github.io/projects/health/) | A watchdog over all services. | [repo](https://github.com/SYNTHTECHLABS/synth-health) |
| [SYNTH.APPBUILDER](https://synthtechlabs.github.io/projects/appbuilder/) | Store URL in, signed Android APK out — local. | [repo](https://github.com/SYNTHTECHLABS/synth-appbuilder) |
| [SYNTH.TASKER BRIDGE](https://synthtechlabs.github.io/projects/tasker-bridge/) | Android & Tasker talk to the universe. | [repo](https://github.com/SYNTHTECHLABS/synth-tasker-bridge) |
| [SYNTH.TASKER GEN](https://synthtechlabs.github.io/projects/tasker-gen/) | Turn plain language into importable Tasker tasks. | [repo](https://github.com/SYNTHTECHLABS/synth-tasker-gen) |
| [SYNTH.GEMINI GATEWAY](https://synthtechlabs.github.io/projects/gemini-gateway/) | A safe gateway to the Gemini CLI. | [repo](https://github.com/SYNTHTECHLABS/synth-gemini-gateway) |
| [SYNTH.CLAUDE BRIDGE](https://synthtechlabs.github.io/projects/claude-bridge/) | Wire Tasker to Claude Code, both ways. | [repo](https://github.com/SYNTHTECHLABS/synth-claude-bridge) |
| [SYNTH.M5 FLASHER](https://synthtechlabs.github.io/projects/m5-flasher/) | Read, back up and flash M5Stack ESP32-S3 devices from your phone. | [repo](https://github.com/SYNTHTECHLABS/synth-m5-flasher) |
| [SYNTH.M5 HUB](https://synthtechlabs.github.io/projects/m5-hub/) | A local hub for M5Stack sticks and cameras on your phone's hotspot. | [repo](https://github.com/SYNTHTECHLABS/synth-m5-hub) |

## Start

```bash
pkg install -y nodejs git
git clone https://github.com/SYNTHTECHLABS/synth-control.git
cd synth-control && bash install.sh && synth-control start
```

Then open `http://127.0.0.1:4900/` on the phone and install any other tool from the dashboard.

## Help

Stuck during installation or setup — for example with the [PayPal–Shopify tracking sync](https://github.com/SYNTHTECHLABS/synth-paypal-sync)? Ask in the [discussions](https://github.com/SYNTHTECHLABS/synth-paypal-sync/discussions) or open an issue in the repository of the tool. Common problems and answers: [Help & support](https://synthtechlabs.github.io/support/) · [Hilfe & Support (Deutsch)](https://synthtechlabs.github.io/de/support/).

## Built on the work of others

[Tasker](https://tasker.joaoapps.com/), [Termux](https://termux.dev/), [Node.js](https://nodejs.org/), [Gemini CLI](https://github.com/google-gemini/gemini-cli), [Claude Code](https://www.anthropic.com/claude-code), [Espressif](https://github.com/espressif/esptool-js), [M5Stack](https://github.com/m5stack/M5GFX) and more — see the [credits](https://synthtechlabs.github.io/credits/).
