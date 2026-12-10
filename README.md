<p align="center">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="readme/banner-dark.svg" />
      <img src="readme/banner-light.svg" width="440" alt="Reims-Go" />
    </picture>
</p>

<p align="center">
  <strong>A macOS virtual machine for Windows. GPU-accelerated, ready out of the box.</strong>
</p>

<br />

<p align="center">
  <img src="readme/hero.webp" width="100%" alt="Reims-Go main window showing the VM page in light mode and the Engine page in dark mode" />
</p>

<br />

Reims-Go is a community-built Windows desktop app for reims-vgpu. Installing the runtime, downloading macOS, creating VMs and using them day to day all happen in one window.

> [!NOTE]
> Early development. Testing so far has focused on NVIDIA RTX GPUs and macOS Tahoe 26.

## Features

### GPU acceleration

macOS Metal graphics run on your Windows discrete GPU through Vulkan.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="readme/feature-gpu-en-dark.svg" />
    <img src="readme/feature-gpu-en-light.svg" width="100%" alt="GPU acceleration diagram: Metal apps, guest driver, virtual GPU, metal2vulkan, host GPU" />
  </picture>
</p>

### No typing during install

Installers come straight from Apple, and one click in Recovery starts the install.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="readme/feature-install-en-dark.svg" />
    <img src="readme/feature-install-en-light.svg" width="100%" alt="Install flow diagram: download and setup are automatic, then three clicks" />
  </picture>
</p>

### Works with Windows

Clipboard, shared folders, drag-and-drop file transfer and Windows IMEs just work, plus SSH and VS Code Remote-SSH.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="readme/feature-interop-en-dark.svg" />
    <img src="readme/feature-interop-en-light.svg" width="100%" alt="Interop diagram: clipboard, shared folder, drag-and-drop, IME and SSH" />
  </picture>
</p>

There are also one-click restore points, instant VM clones, a tray mode and a command line.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [reims-go-x64.7z](../../releases) | Double-click to launch Reims-Go |
| **Linux x64** | [Reims-Go-Linux-x64.run](../../releases) | `chmod +x` → run installer |

## Quick Start

Reims-Go requires 64-bit Windows 10 or 11 with virtualization enabled in BIOS, a Vulkan-capable discrete GPU (NVIDIA RTX recommended), at least 16 GB of RAM, and at least 150 GB of free disk space outside the system drive.

1. Pick a data folder, check your PC, and install the runtime on first launch; if Windows virtualization is off, turn it on in one click and restart Windows.
2. Click **+** in the sidebar and choose **Offline installer** as the source.
3. Start the VM, click the keyboard icon in Recovery Terminal to start installing, and click **Exit recovery mode** once Setup Assistant appears.
4. Click **Install…** on the Guest Tools row of the VM page, then run the displayed command in macOS Terminal.

<details>
<summary>Command line</summary>

```powershell
reims-go doctor | Out-Host                    # Check your PC
reims-go runtime fetch | Out-Host             # Install the runtime
reims-go installer download tahoe | Out-Host  # Download an installer
reims-go vm create macos-tahoe | Out-Host     # Create a VM
reims-go vm start macos-tahoe | Out-Host      # Start the VM
```

`| Out-Host` (or `| more` in cmd) makes the terminal wait for the command to finish; `reims-go help` lists every subcommand.

</details>

## FAQ

<details>
<summary><b>Is it legal to run macOS on a non-Apple PC?</b></summary>
<br>

The macOS license only permits virtualization on Apple hardware; do not use it beyond personal study and research. Reims-Go distributes no Apple files, and installers are downloaded directly from Apple by your own machine.

</details>

<details>
<summary><b>Does it work with AMD GPUs or integrated graphics?</b></summary>
<br>

Not yet verified. If acceleration fails, switch graphics to VMware SVGA in the VM settings to boot without GPU acceleration.

</details>

<details>
<summary><b>Windows blocked the exe. What now?</b></summary>
<br>

The exe isn't code-signed yet. Click **More info** → **Run anyway**, or verify it against `SHA256SUMS.txt` from Releases.

</details>

<details>
<summary><b>Does it need admin rights or upload my data?</b></summary>
<br>

Admin approval is only needed to turn on WHPX. The app only talks to Apple, GitHub and the plugin market, and collects no usage statistics.

</details>

<details>
<summary><b>How do I uninstall it?</b></summary>
<br>

Quit from the tray, then delete the exe and the data folder you chose.

</details>

## Plugins

Install themes, language packs, VM templates and more from the app's **Plugins** page; if a plugin breaks startup, launch with `reims-go --safe-mode` to skip it.

## License

Reims-Go is licensed under Apache-2.0 and provided "as is". Runtime component licenses are listed in `NOTICE.md`.

<p align="center"><sub>Reims-Go is not affiliated with Apple Inc. or the upstream reims-vgpu project. macOS is a registered trademark of Apple Inc.</sub></p>
