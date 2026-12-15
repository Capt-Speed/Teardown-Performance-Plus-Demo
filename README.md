# Teardown Performance+ Demo

<img src="preview.jpg" width="176" alt="Teardown Performance+ Demo" align="right">

**R11.4c RC4 · Beta / Dev · Windows x64 · Single-player testing**

[Download the Windows ZIP](https://github.com/Capt-Speed/Teardown-Performance-Plus-Demo/releases/download/R11.4c-RC4/Teardown-Performance-Plus-Demo-R11.4c-RC4-Windows-x64.zip) · [Release notes and checksums](https://github.com/Capt-Speed/Teardown-Performance-Plus-Demo/releases/tag/R11.4c-RC4) · [Report a bug](https://github.com/Capt-Speed/Teardown-Performance-Plus-Demo/issues)

Compare performance on your own maps. The Windows tool suggests a configuration for your hardware and lets you choose physics acceleration or structural destruction. It includes debris and collision optimizations, adjustable view distance, and faster resource lookups for matching TABS scripts. TABS is optional. This build leaves the TABS camera alone.

## Before installing

- Use the Steam retail build of Teardown on Windows x64. Build **27227031** passed local preflight. Other builds need verification. The CPU must support AVX2, FMA, BMI1/2 and the OS must enable XMM/YMM.
- Back up saves and settings. Close the game, extract the ZIP and open **Teardown-Performance-Plus-Demo.exe**. This unsigned community tool installs native plug-ins and changes game files locally. Read the included terms and notices first.
- Check the detected folder, choose the physics mode in the installer and start with the recommended settings. Compare the same map with frame generation off first. If you need structural destruction, select it during installation.
- To remove the components, close the game and use the same tool’s removal option. Keep the local backup folder. Remove the components before a game update. If the installer rejects a script or an existing graphics loader, resolve the conflict first.
- The Workshop companion displays the game’s FPS. A subscription alone does not install Windows components. The Windows tool works independently.

## Graphics options

Supported RTX systems can use NVIDIA DLSS Super Resolution. NVIDIA Reflex Low Latency and Boost require driver and runtime support. Experimental DXR starts disabled on a fresh install. Press **F8** on compatible systems to toggle it.

| GPU | Installer frame generation options |
|---|---|
| RTX 50 | Native up to 6× |
| RTX 40 | Native 2×, universal up to 6× on select models |
| Supported RTX 20/30, Radeon RX 6000–9000 and discrete Intel Arc | Universal 2×, or 4× at 200 Hz and above |

Under 5,500 MiB VRAM, FG is off. Universal modes above 2× require 9,500 MiB or more. All 6× modes require 200 Hz or more. Multipliers count total output frames. A menu option does not guarantee runtime support. D3D12 hardware, available memory, drivers and display mode all matter.

## Help test

Please share your CPU, GPU, VRAM, refresh rate, game build, map, active mods, selected options and steps to reproduce. Stutters, crashes, driver resets and visual glitches are possible. Crop personal information out of screenshots and logs before posting.

## 中文

[下载 Windows 测试包](https://github.com/Capt-Speed/Teardown-Performance-Plus-Demo/releases/download/R11.4c-RC4/Teardown-Performance-Plus-Demo-R11.4c-RC4-Windows-x64.zip) · [反馈问题](https://github.com/Capt-Speed/Teardown-Performance-Plus-Demo/issues)

支持按硬件推荐配置、物理加速或结构破坏、碎片与碰撞优化、视距调整，以及适配版本的 TABS 资源缓存。无需安装 TABS，不接管 TABS 镜头。工坊版可单独显示游戏帧率，Windows 增强工具需另行安装。

建议用 Steam 正式版单人测试，已预检构建 27227031。退出游戏，备份存档和设置，解压后运行安装器，确认游戏目录和物理模式。实验性 DXR 全新安装默认关闭，兼容设备按 F8 切换。更新游戏前先用同一安装器卸载。遇到卡顿、闪退或画面异常，请反馈硬件配置、游戏版本和复现步骤。

## Русский

[Скачать ZIP для Windows](https://github.com/Capt-Speed/Teardown-Performance-Plus-Demo/releases/download/R11.4c-RC4/Teardown-Performance-Plus-Demo-R11.4c-RC4-Windows-x64.zip) · [Сообщить об ошибке](https://github.com/Capt-Speed/Teardown-Performance-Plus-Demo/issues)

Установщик подбирает настройки под ваш ПК. Доступны ускорение физики или разрушение конструкций, оптимизация обломков и столкновений, настройка дальности прорисовки и кэширование путей к ресурсам совместимых версий TABS. TABS не требуется. Управление камерой TABS не меняется. Мод из Мастерской отдельно показывает FPS игры.

Для теста используйте одиночную игру. Сборка Steam 27227031 прошла предварительную проверку. Закройте игру, сохраните резервные копии, распакуйте архив и выберите режим физики в установщике. Экспериментальная DXR отключена при чистой установке. На совместимых ПК её можно переключать клавишей F8. Перед обновлением игры удалите компоненты тем же установщиком. При сбоях укажите конфигурацию ПК, версию игры и шаги для воспроизведения.

---

Independent, unofficial community project by Capt-Speed. Teardown belongs to its respective owners. NVIDIA DLSS, NGX, Streamline and Reflex are NVIDIA technologies. Other components and third-party notices are listed in the Windows ZIP. The repository contains release documentation. Download the named Windows ZIP under Releases to get the installer.
