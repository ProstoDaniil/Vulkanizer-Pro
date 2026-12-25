# Vulkanizer Pro — alpha 0.67

Existing release: [v0.67 (tag `0,67`)](https://github.com/ProstoDaniil/Vulkanizer-Pro/releases/tag/0%2C67) · **August 20, 2026** · Windows x64 portable build

This is a documentation refresh of the existing alpha, **not a new build**. The tag and `vulkanizer_pro_0_67.7z` asset remain unchanged.

## English

### Changes in 0.67

- **Explicit API selection.** Removed unreliable Auto installation. The executable scan suggests an API; you choose DX9, DX10, DX11 or All to decide which DXVK libraries will be copied.
- **Improved folder import.** Choose the actual game executables from the found files instead of automatically adding everything.
- **Fixed single-file import.** A manually added executable is selected in the active game list.

### Compatibility and integrity

Experimental Windows-only GUI wrapper for upstream DXVK; no FPS or universal compatibility promise. The app can modify game files and optional administrator-level system settings, including registry, power plans and boot timing. Use a backed-up, isolated test installation. Avoid multiplayer/anti-cheat games unless the publisher explicitly permits wrappers; never bypass security controls.

The historical uninstall and reset functions may delete unrelated game/mod/profile files, and the system reset writes fixed defaults rather than restoring the user's previous values. DXVK downloads in this alpha are not digest-verified or pinned to a specific upstream version; extraction has no explicit safety filter. Read the [important limitations](../README.md#important-limitations-of-the-historical-alpha) before launch.

The existing EXE is unsigned. The archive integrity test, GitHub-recorded SHA-256 and local archive matched; the tagged source was syntax-checked without execution. The packaged executable was inspected, not run or rebuilt. Functional Windows testing and reproducible-build comparison were not performed.

## Русский

### Что изменилось в 0.67

- **Ручной выбор API:** удалён ненадёжный Auto для установки DLL. Сканер подсказывает API, но окончательное решение (DX9, DX10, DX11 или All) принимает пользователь.
- **Улучшено добавление папки:** из найденных EXE можно выбрать нужные игры вместо автоматического добавления всех файлов.
- **Исправлено добавление одного EXE:** файл после ручного добавления корректно выбирается в активном списке.

### Совместимость и проверка

Это экспериментальная Windows-оболочка для DXVK, не драйвер и не обещание роста FPS. Утилита изменяет файлы игры и может выполнять дополнительные операции с правами администратора: реестр, питание, параметры загрузки и прочие системные настройки. Используйте отдельную тестовую систему и резервную копию. Не применяйте обёртки в сетевых/защищённых античитом играх без явного разрешения издателя; не обходите средства защиты.

В старой альфе удаление/сброс могут удалить чужие файлы и параметры; «сброс всех твиков» не восстанавливает сохранённое исходное состояние. Загружаемый пакет DXVK не закреплён за конкретной версией и не проверяется по хешу/подписи, явный фильтр распаковки отсутствует. Прежде чем запускать программу, прочтите [ограничения в README](../README.md#ограничения-старой-альфа-версии).

EXE не подписан. Целостность архива подтверждена, SHA-256 совпадает с опубликованными данными GitHub. Исходник тега синтаксически проверен без выполнения; EXE не запускался и не пересобирался. Функциональное тестирование Windows, производительность и воспроизводимость сборки не проверены.

## SHA-256 / Контрольные суммы

| File / Файл | Size / Размер | SHA-256 |
| --- | ---: | --- |
| [`vulkanizer_pro_0_67.7z`](https://github.com/ProstoDaniil/Vulkanizer-Pro/releases/download/0%2C67/vulkanizer_pro_0_67.7z) | 10,763,375 bytes | `60e8493d8a9f07d0f978bc2e46f26f48b50dfe10963e9c88646ce54843407349` |
| `vulkanizer_pro_0_67.exe` (inside archive / внутри архива) | 11,122,824 bytes | `595ab4877e0ec9a5afe3f0413b1877b8c5b89a661c4c995e6e60a9967f2c629a` |

The archive contains the EXE and original text README, with no separately packaged DXVK archive or DLLs. SHA-256 confirms file identity/integrity, not safety or a digital signature.

В архиве EXE и оригинальный текстовый README; отдельного архива DXVK или его DLL нет. SHA-256 подтверждает идентичность и целостность, но не является цифровой подписью или подтверждением безопасности.
