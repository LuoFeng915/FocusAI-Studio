# FocusAI Studio v1.0.0

**FocusAI Studio** is a fast, private, local-first Windows AI workstation powered by a native DirectX WPF interface, Vulkan GPU acceleration (`llama-server`), Strata hybrid routing, and persistent local SSD Brain memory — built to run smoothly on consumer GPUs (including 8GB VRAM cards) and connect seamlessly with **Flash Companion**.

## Highlights

- **Modern Local AI Studio UI**: Clean dark interface with real-time token streaming, edit/copy controls, and task-aware model routing.
- **Vulkan GPU + Strata Hybrid Engine**: Full VRAM acceleration for fast 4B–8B models and smart hybrid offloading for larger MoE models.
- **Persistent SSD Brain Memory**: Keeps local notes, history, and learned context private on your own disk.
- **Native Flash Companion Bridge**: Automatically routes Flash Companion requests to the optimal local model for chat, coding, proofreading, and vision.
- **One-Click Installer & Clean Uninstaller**: Includes Desktop shortcut, Start Menu shortcuts, Windows Apps & Features registration, and an uninstaller that safely preserves downloaded GGUF models and memory by default.

## Installation

1. Download **`FocusAI_Setup.exe`** from the latest GitHub Release.
2. Double-click **`FocusAI_Setup.exe`** to open the guided setup wizard.
3. Choose your install directory (default: `C:\FocusAI`), select your shortcut options, and click **Install FocusAI Studio**.

> Upgrading an existing installation automatically preserves your `models`, `userdata`, `ssd_brain`, and `config.json`.

## Uninstallation

Open **Uninstall FocusAI Studio** from the Start Menu, **Windows Settings -> Apps**, or `C:\FocusAI\Uninstall_FocusAI.exe`. By default, your downloaded GGUF models and memory are preserved unless you uncheck those options.

## Requirements

- Windows 10 / 11 (64-bit)
- .NET Framework 4.7.2+ (built into Windows 10/11)
- Vulkan-capable GPU (AMD / NVIDIA / Intel) recommended; CPU fallback supported

## License

Released under the MIT License. See `LICENSE.txt` for details.
