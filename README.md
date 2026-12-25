# Vulkanizer Pro

**Windows GUI for DXVK game profiles and optional system maintenance.**

**Alpha 0.67 · Windows x64 portable build · English / Русский · GPL-3.0-only source**

[Download the existing 0.67 release](https://github.com/ProstoDaniil/Vulkanizer-Pro/releases/tag/0%2C67) · [Release notes and SHA-256](docs/release-v0.67.md) · [English](#english) · [Русский](#русский)

Vulkanizer Pro is an independent utility by EvilCat (see the original project credits). It helps configure the upstream [DXVK](https://github.com/doitsujin/dxvk) translation layer for selected Windows games. It is **not** DXVK itself, a graphics driver, or an official application from the DXVK team.

> [!CAUTION]
> **Experimental system utility, not a certified optimizer.** This legacy alpha modifies game files and offers system-wide registry, cache, power-plan and boot-timer changes. The existing executable is **unsigned**. Use a disposable test installation or a full backup; do not bypass security warnings. No compatibility or FPS improvement is promised.

---

## English

### What it does

| Area | Features in 0.67 |
| --- | --- |
| Game library | Scans registered Steam libraries, or lets you select a game folder or one executable. Folder selection now lets you choose the files to add. |
| DXVK profiles | Heuristically identifies executable architecture and possible graphics API; installation uses your explicit DX9, DX10, DX11 or All choice, rather than Auto. |
| Rendering options | Writes a per-game `dxvk.conf`; offers presets, V-Sync, buffering, HUD/log settings and a legacy compatibility profile. |
| Maintenance | Game-cache cleanup, game-profile reset, DLL rollback/deep uninstall, desktop shortcut and game launch. Some maintenance options are destructive: read the warnings below. |
| Optional Windows tuning | Game Mode/GameDVR, power plan, CPU priority, HAGS, network/MMCSS, Fast Startup, boot timing, transparency and cache/temporary-file tools. These are opt-in, not prerequisites for DXVK. |

DXVK translates Direct3D 9/10/11 to Vulkan. Vulkanizer Pro does not implement Direct3D 12 translation (VKD3D-Proton is a different project). Its API scan is a hint, not a guarantee. Actual graphics support depends on your GPU, Vulkan driver, game engine and DXVK version. Some configuration options in the historical alpha may be ignored by a particular DXVK version.

### Requirements and existing download

- Windows with a Vulkan-capable GPU and an appropriate supported driver. Consult the [upstream DXVK documentation](https://github.com/doitsujin/dxvk) for compatibility with the chosen version.
- The existing portable archive is Windows x64; the wrapper selects 32-bit or 64-bit DXVK DLLs for the chosen game.
- The source uses Python's standard library, including Tkinter and Windows APIs. Python 3.13 x64 with Tk/Tcl installed is the reference environment observed in the historical package; no separate pip runtime dependencies are declared in the source.
- Internet access is required when the alpha needs to retrieve DXVK from the upstream GitHub releases. No driver or Vulkan loader is distributed as part of this repository.

The established release tag is literally `0,67` (comma retained) and the archive is `vulkanizer_pro_0_67.7z`. It contains a portable EXE and an original text README. Its verified SHA-256 is published in the [release notes](docs/release-v0.67.md). The existing release has not been rebuilt or renamed.

For source review on a separate Windows test installation, the entry point is `vulkanizer_pro_0_67.py`. It starts the GUI, queries the GPU, creates a temporary work directory, and may request administrator elevation. Static syntax checks are possible without launching the program.

### Safe workflow

1. Make a restorable copy of the target game's directory and game profiles/saves. Before system-wide changes, save a full system backup and record current settings.
2. Choose the actual game executable. The suggested architecture/API are heuristic, so check the game documentation; choose only the wrapper DLLs the game needs. Do not target launchers, system directories or other applications.
3. Treat multiplayer, competitive games and anti-cheat-protected titles as unsupported unless their publisher explicitly allows this kind of wrapper. Do not try to bypass anti-cheat, antivirus or Windows security controls.
4. Test a single change in an isolated game first. Leave global Windows tuning and broad cleanup disabled unless you have independently reviewed their consequences.
5. If a game fails to launch, stop and restore your known-good backup or use your game launcher's official file-verification/repair workflow. Do **not** delete unknown DLLs, mods or configuration files blindly.

### Important limitations of the historical alpha

The source review for this documentation identified several reasons not to use 0.67 on an important or production Windows installation:

- **DLL replacement and uninstall.** Install/rollback may terminate a running process by executable name, write wrapper libraries and `dxvk.conf`, and create `.bak` files. A backup attempt can fail before removal continues. Deep uninstall can also delete existing files such as ReShade settings/logs, `commandline.txt`, `d3d12.dll`, `opengl32.dll` and `vulkan-1.dll`, even if Vulkanizer did not create them. The built-in uninstall should not be relied on as a comprehensive backup solution.
- **Profile reset and cleanup.** Profile reset uses wildcard folder matching and recursively removes certain settings filenames from Documents and app-data paths. GPU-cache and Temp/Prefetch cleanup can remove caches and temporary data used by other software. These operations are not fully reversible and may increase shader recompilation/stutter initially.
- **System-wide tweaks.** Administrator actions can modify HKCU/HKLM values, executable-priority settings, power plans, network settings and boot-timer settings. Changes may require a reboot and can affect stability, sleep, battery life, latency or power use. The "reset all tweaks" function writes fixed defaults rather than restoring a saved copy of your original settings. It is not a transactional rollback.
- **Upstream downloads.** The legacy implementation queries the latest DXVK release, uses a legacy or fallback package in some cases, and extracts the downloaded archive without explicit package digest/signature verification or an explicit extraction filter. The downloaded DXVK version is not pinned to this Vulkanizer release. Review this code before using the download/install feature.
- **Unsigned historical EXE.** It is a PyInstaller-style bundled x64 executable, but an unsigned file and a matching checksum do not prove that it is safe. Do not disable protections if Windows flags it.

For now, the existing archive is retained for historical reference. A future binary release should be rebuilt with a reproducible build recipe, verified upstream dependency downloads, explicit safe extraction, and robust backup/rollback behavior.

### Verification status

This documentation refresh examined the tagged source, archive integrity, GitHub's recorded SHA-256, PE architecture and Authenticode status. The Python source was parsed and compiled without executing it. No installer or executable was launched; no DXVK, GPU driver, registry, boot, cache or power tweak was applied. This is **not** a malware certification, functional Windows test, benchmark, or reproducible-build comparison.

Report issues in [GitHub Issues](https://github.com/ProstoDaniil/Vulkanizer-Pro/issues). Include the Windows version/build, GPU/driver, game and selected API, DXVK version, expected/observed behavior, and relevant non-sensitive logs.

---

## Русский

**Вулканизатор Про** — независимая графическая оболочка для DXVK и дополнительных средств обслуживания Windows. Это не собственный графический драйвер и не официальный продукт команды DXVK.

> [!CAUTION]
> **Экспериментальная альфа 0.67.** Утилита изменяет файлы игры и, по отдельному выбору пользователя, системные параметры Windows. EXE в существующем релизе не подписан. Используйте отдельную тестовую систему или полную резервную копию, не отключайте средства защиты. Универсальная совместимость и прирост FPS не гарантируются.

### Возможности

- Локальное сканирование библиотек Steam, добавление папки с выбором нужных EXE и добавление одного файла.
- Определение разрядности и предположительного DirectX API. Вместо Auto пользователь сам выбирает установку DLL для DX9, DX10, DX11 или всех библиотек.
- Профили `dxvk.conf`, настройки V-Sync, буферизации, HUD и логов, специальный режим совместимости для старых игр.
- Средства обслуживания: очистка кэша, сброс профиля игры, удаление обёрток и восстановление DLL, создание ярлыка. Некоторые операции удаляют файлы без полного резервирования.
- Дополнительные, необязательные системные настройки: Game Mode/GameDVR, схема питания, приоритет процессора, HAGS, сетевые параметры, быстрый запуск, таймеры загрузки, прозрачность и очистка кэшей.

DXVK переводит Direct3D 9/10/11 в Vulkan. Vulkanizer Pro не переводит Direct3D 12 (для него существуют другие проекты). Определение API приблизительное; совместимость зависит от игры, видеокарты, драйвера и версии DXVK. Некоторые исторические параметры конфигурации могут не поддерживаться текущими версиями DXVK.

### Системные требования и выпуск

- Windows, видеокарта с поддержкой Vulkan и совместимый драйвер. Сверяйтесь с [документацией DXVK](https://github.com/doitsujin/dxvk) для конкретной версии.
- Портативный EXE — x64; DLL для игры выбираются с учётом её разрядности.
- Исходник использует стандартную библиотеку Python, Tkinter и Windows API. В исторической сборке обнаружена среда Python 3.13 x64. Отдельные pip-зависимости для работы исходника не заявлены.
- Интернет нужен для загрузки пакетов DXVK из upstream-репозитория, если их нет в локальном кэше.

[**Существующий выпуск 0.67**](https://github.com/ProstoDaniil/Vulkanizer-Pro/releases/tag/0%2C67). Исходный тег `0,67` и архив `vulkanizer_pro_0_67.7z` сохранены без переименования и пересборки. [Контрольные суммы SHA-256 и примечания к выпуску](docs/release-v0.67.md).

Точка входа исходника для проверки на отдельной тестовой системе — `vulkanizer_pro_0_67.py`. Программа запускает GUI, получает сведения о GPU, создаёт временный рабочий каталог и может предложить повышение прав администратора.

### Перед использованием

1. Сделайте восстанавливаемую копию папки игры, её профилей и сохранений. Системные изменения требуют отдельной полной резервной копии и фиксации исходных настроек.
2. Добавляйте только настоящий EXE игры, не лаунчер, не системный каталог. Проверьте API и выбирайте только нужные DLL.
3. Не используйте обёртки в сетевых, соревновательных и защищённых античитом играх, если издатель прямо не разрешает такой способ работы. Не обходите античит, антивирус или предупреждения Windows.
4. Проверяйте по одному изменению на изолированной системе. Общесистемные твики и широкую очистку по умолчанию лучше не применять.
5. При сбое остановитесь, восстановите проверенную копию или воспользуйтесь официальной проверкой/восстановлением файлов в лаунчере игры. Не удаляйте неизвестные DLL и конфиги наугад.

### Ограничения старой альфа-версии

- **Установка/удаление DLL** может принудительно закрыть процесс по имени EXE, заменить игровые библиотеки и конфиг; даже при неудачном резервировании удаление файла может продолжиться. Глубокое удаление также затрагивает чужие файлы, включая настройки ReShade, `commandline.txt`, `d3d12.dll`, `opengl32.dll` и `vulkan-1.dll`. Встроенный откат не заменяет полноценный бэкап.
- **Сброс профиля и очистка** ищут папки по шаблону и рекурсивно удаляют некоторые файлы настроек в Documents/AppData. Очистка GPU-кэша и Temp/Prefetch затрагивает временные данные других программ; автоматического восстановления нет, повторная компиляция шейдеров может временно ухудшить плавность.
- **Системные твики** меняют реестр HKCU/HKLM, приоритет EXE, питание, сетевые настройки и параметры таймера загрузки. Возможно потребуется перезагрузка; изменения способны повлиять на стабильность, сон, батарею и энергопотребление. Сброс всех твиков записывает заданные значения, а не сохранённое исходное состояние пользователя.
- **Загрузка DXVK** в историческом коде использует последнюю версию либо заданный fallback/legacy-пакет, извлекает архив без явной проверки хеша/подписи и явного фильтра распаковки. Перед использованием загрузчика/установщика стоит проверить этот код.
- **EXE без подписи.** Совпадение SHA-256 подтверждает идентичность архива, но не безопасность. Не отключайте средства защиты, если Windows показывает предупреждение.

### Что проверено

Проверены соответствие исходника тегу, синтаксис Python без выполнения, целостность архива, совпадение SHA-256 с данными GitHub, архитектура PE и отсутствие Authenticode-подписи. Программа **не запускалась**, DXVK не устанавливался, реестр, параметры загрузки, кэши, драйверы и питание не менялись. Функциональную совместимость, производительность и воспроизводимость сборки эта проверка не подтверждает.

[Сообщить о проблеме](https://github.com/ProstoDaniil/Vulkanizer-Pro/issues): укажите версию Windows, GPU и драйвер, игру, выбранный API, версию DXVK, ожидаемое и фактическое поведение; приложите логи без личных путей, токенов и других чувствительных данных.

---

## License / Лицензия

The current Vulkanizer Pro source is licensed under **GNU General Public License v3.0 only (GPL-3.0-only)**; see [LICENSE](LICENSE). Изменения документации не заменяют исторические теги и бинарные выпуски.

DXVK belongs to its upstream authors and is governed by its own license. Python, Tcl/Tk and packaging/runtime components likewise retain their original licenses. See [Third-party notices](THIRD_PARTY_NOTICES.md).

Original project attribution: EvilCat and AI (as credited in the existing source). Thanks to the upstream DXVK developers and all related open-source projects.

## Screenshots / Скриншоты

Original v0.67 interface rendered from the historical source with sample games and demonstration tweak statuses; DXVK was not installed and no system settings were changed. / Оригинальный интерфейс v0.67 из исторического исходника, демонстрационные игры и статусы твиков; установки DXVK и изменения системных настроек не выполнялись.

![games-ru](docs/screenshot-games-ru.jpg)

![games-en](docs/screenshot-games-en.jpg)

![tweaks-ru](docs/screenshot-tweaks-ru.jpg)

![tweaks-en](docs/screenshot-tweaks-en.jpg)
