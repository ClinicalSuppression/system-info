<a id="readme-top"></a>

<div align="center">
  <a href="https://github.com/ClinicalSuppression/system-info">
    <img src="docs/icon.png" alt="Logo" width="80" height="80">
  </a>

<h3 align="center">SystemInfo</h3>

  <p align="center">
    A lightweight, always-on desktop hardware monitor for Windows, built as a frameless, always-on-top widget.
    <br />
    <a href="https://github.com/ClinicalSuppression/system-info"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://github.com/ClinicalSuppression/system-info/issues">Report Bug</a>
    ·
    <a href="https://github.com/ClinicalSuppression/system-info/issues">Request Feature</a>
  </p>
</div>

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![project_license][license-shield]][license-url]

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

## About The Project

I built SystemInfo from scratch because the hardware-monitor gadget that shipped with Windows 7 was abandoned along with the sidebar platform, and I could not find a maintained desktop equivalent.

SystemInfo shows live hardware sensors in boxes you arrange yourself, one box per component instance. Each box has live sensor values, color-coded bars, and per-sensor history graphs. Data comes only from LibreHardwareMonitor (`LibreHardwareMonitorLib`). Every row is a live sensor reading. There are no built-in or synthetic sections.

What it does:

* Gives each LibreHardwareMonitor hardware instance its own box: CPU, each GPU, memory, motherboard, storage per drive, network adapters, and more. Box titles come from the detected hardware, and I can rename a box by double-clicking its title.
* Builds a nine-box stock layout on first run, sized and titled for the hardware actually present. After that, boxes are only added by hand with `+ Add`.
* Graphs any sensor in a time-varying category. Bars are color-coded, with the good direction resolved per sensor: high is good for `Memory Available`, low is good for `Temperature`. A sensor with no reading shows `—` instead of `NaN`.
* Lets me drag, resize, and snap boxes to each other with a 4px gap. The window is draggable, resizable, and always-on-top by default.
* Puts quick actions on right-click: lock window or boxes, keep on top, font, bar and graph scaling in 5 sizes each, Add box, and Settings.
* Saves display settings, including `Hide Background`, a background image with opacity, saturation and brightness controls, and refresh cadence (Normal 1000 ms, Eco 2000 ms, Fast 500 ms, Fastest 250 ms). The GitHub release check is optional and off by default.
* Includes an embedded PowerShell box and a Top Processes box.
* Exports a full report from the command line with `--json` or `--export`.
* Saves `layout.json` atomically, with a `.bak` fallback I can restore, delete, or regenerate with Reset to defaults.

### Built With

* [![C#][CSharp-shield]][CSharp-url]
* [![.NET][NET-shield]][NET-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

### Prerequisites

* Windows 10 or later (x64).
* .NET 8 Desktop Runtime (x64), required by the installer build. A self-contained publish is also possible; see the terminal installation below.
* [PawnIO](https://pawnio.com/), a signed kernel driver that LibreHardwareMonitor needs to expose Ring0 hardware: CPU package and GPU hotspot temperatures, CPU power, fan speeds, and motherboard SuperIO data. Without PawnIO, those sensors show `—` or no reading. PawnIO is only required for Ring0 sensors; everything else works without it.
* LibreHardwareMonitorLib 0.9.6 (MPL-2.0), bundled with the app. Nothing to install separately.
* Storage drives are only visible to LibreHardwareMonitor when it can enumerate storage hardware, which takes PawnIO and running as Administrator. On a first run without elevation, the stock layout has no storage boxes. I add them later with `+ Add` once PawnIO is installed.

### Installation

Windows installer:

1. Download `SystemInfo_Setup_X.Y.Z.exe` from the [latest release](https://github.com/ClinicalSuppression/system-info/releases/latest) and run it. It installs into Program Files with a Start Menu shortcut.
2. Install [PawnIO](https://pawnio.com/) for full sensor coverage (optional but recommended).
3. Launch SystemInfo. On first run it builds the stock layout for my machine.

Portable:

Download the latest portable build (`SystemInfo_X.Y.Z_portable.exe`) from the [latest release](https://github.com/ClinicalSuppression/system-info/releases/latest) and run it directly, with no installation.

Terminal / CLI installation (from source):

```powershell
git clone https://github.com/ClinicalSuppression/system-info.git
cd system-info
dotnet restore .\SystemInfo.slnx
dotnet build .\SystemInfo.slnx -c Release -warnaserror
dotnet publish .\SystemInfo.csproj -c Release -r win-x64 --self-contained false -warnaserror
```

To build the installer as well, I run Inno Setup 6 against `installer.iss` after publishing:

```powershell
& "${env:ProgramFiles(x86)}\Inno Setup 6\ISCC.exe" .\installer.iss
```

Run elevated: CPU package temperature, motherboard SuperIO data, CPU power and fans, and storage enumeration need Administrator privileges. I can right-click the Start Menu entry and choose Run as administrator, use a shortcut with "Run as administrator" enabled, or use the tray menu's **Run as Administrator** toggle to relaunch elevated on next start.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Usage

* Left-click and drag the title bar to move the window. Drag the bottom-right edge or corner to resize it.
* Right-click the window for quick global actions: locks, keep-on-top, scaling, Add box, Settings.
* Inside a box, drag the header to move it, and use the bottom-right thumb to resize it.
* `+ Sensors` opens the sensor picker. Tick **Show** to list a sensor and **Graph** to chart it. The picker is searchable and filtered to the box's component.
* Double-click a box title to rename it. **Reset to automatic title** re-derives it from the hardware.
* Settings persist to `%LOCALAPPDATA%\SystemInfo\layout.json`. Deleting `layout.json` and its `.bak` regenerates the stock layout on next launch.

Report export:

```text
SystemInfo.exe --json            → Documents\SystemInfo-Report.json
SystemInfo.exe --json out.json   → out.json
SystemInfo.exe --export          → Documents\SystemInfo-Report.txt
SystemInfo.exe --help            → all options
```

Troubleshooting:

* Sensors show `—` or NaN: install PawnIO and run as Administrator.
* No storage boxes on first run: storage hardware needs PawnIO and elevation. Install it, relaunch elevated, and use **+ Add → Sensors**.
* App exits at startup: delete `%LOCALAPPDATA%\SystemInfo\layout.json` and its `.bak`, then relaunch to rebuild the stock layout.
* Multiple instances: SystemInfo is single-instance. Launching it twice opens the existing window.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Roadmap

I have not published a roadmap for SystemInfo. See the [open issues](https://github.com/ClinicalSuppression/system-info/issues) for proposed features and known issues.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

If you have a suggestion that would make this better, please fork the repo and create a pull request. You can also simply open an issue with the tag "enhancement".
Don't forget to give the project a star! Thanks again!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## License

Distributed under the PolyForm Noncommercial License 1.0.0. See `LICENSE` for more information. Noncommercial use, modification, and distribution are permitted; commercial use is not.

SystemInfo links LibreHardwareMonitorLib 0.9.6, MPL-2.0 © LibreHardwareMonitor and Contributors. PawnIO is a separate, independently licensed product (see pawnio.com).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contact

Chris Miller - chrispm84@gmail.com

Project Link: [https://github.com/ClinicalSuppression/system-info](https://github.com/ClinicalSuppression/system-info)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Acknowledgments

* [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor)
* [Best-README-Template](https://github.com/othneildrew/Best-README-Template)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

[contributors-shield]: https://img.shields.io/github/contributors/ClinicalSuppression/system-info.svg?style=for-the-badge
[contributors-url]: https://github.com/ClinicalSuppression/system-info/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/ClinicalSuppression/system-info.svg?style=for-the-badge
[forks-url]: https://github.com/ClinicalSuppression/system-info/network/members
[stars-shield]: https://img.shields.io/github/stars/ClinicalSuppression/system-info.svg?style=for-the-badge
[stars-url]: https://github.com/ClinicalSuppression/system-info/stargazers
[issues-shield]: https://img.shields.io/github/issues/ClinicalSuppression/system-info.svg?style=for-the-badge
[issues-url]: https://github.com/ClinicalSuppression/system-info/issues
[license-shield]: https://img.shields.io/github/license/ClinicalSuppression/system-info.svg?style=for-the-badge
[license-url]: https://github.com/ClinicalSuppression/system-info/blob/main/LICENSE
[CSharp-shield]: https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white
[CSharp-url]: https://learn.microsoft.com/dotnet/csharp/
[NET-shield]: https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white
[NET-url]: https://dotnet.microsoft.com/
