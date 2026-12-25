# Third-party notices / Сведения о сторонних компонентах

Vulkanizer Pro is an independent GUI utility. Its source license is [GPL-3.0-only](LICENSE). The following upstream software keeps its own licenses.

| Component | Role and license information |
| --- | --- |
| [DXVK](https://github.com/doitsujin/dxvk) | Upstream Direct3D-to-Vulkan translation layer. Developed by Philip Rebohle (doitsujin) and other contributors; see its [zlib/libpng license and copyright notices](https://github.com/doitsujin/dxvk/blob/master/LICENSE). Vulkanizer retrieves it from upstream release downloads; it is not a bundled DXVK distribution in the 0.67 archive. |
| [CPython / Python standard library](https://www.python.org/) | Python runtime and standard-library modules used by the GUI, including `ctypes`, `winreg`, `tkinter` and others. Python Software Foundation and contributors; see the [Python 3.13 license and incorporated third-party acknowledgements](https://docs.python.org/3.13/license.html). |
| [Tcl/Tk](https://www.tcl.tk/) | Tkinter GUI runtime. See the upstream [Tcl license terms](https://github.com/tcltk/tcl/blob/main/license.terms) and [Tk license terms](https://github.com/tcltk/tk/blob/main/license.terms). |
| [PyInstaller](https://pyinstaller.org/) | The historical Windows EXE's archive layout identifies a PyInstaller-style bundle. PyInstaller and its bootloader have separate [license terms and bootloader exception](https://pyinstaller.org/en/stable/license.html). |

Static package inspection identified `python313.dll`, `tcl86t.dll`, `tk86t.dll` and Tk license terms in the historical executable, along with a PyInstaller-style bootstrap and application-script entry. Exact packaging tool and individual library patch versions have not been reproduced. This notice therefore does **not** claim that the historical binary has been rebuilt, that its embedded runtime notices are exhaustive, or that the binary is a reproducible distribution of the tagged source. A future rebuilt binary should provide a complete dependency/build manifest and include the applicable full third-party notices.

---

## Русский

Вулканизатор Про лицензирован отдельно от DXVK. Права на DXVK принадлежат разработчикам upstream; пакет распространяется под собственной лицензией zlib/libpng и не включён в архив 0.67 отдельно. При использовании исходника/бинарника сохраняются условия лицензий Python (PSF и лицензии его сторонних компонентов), Tcl/Tk и средств упаковки; ссылки на официальные тексты приведены выше.

Статическая проверка старого EXE обнаружила Python 3.13, Tcl/Tk 8.6 и структуру архива PyInstaller. Полный состав сборки, точные версии инструментов и всех библиотек не воспроизводились. Для новой бинарной сборки следует подготовить полный список компонентов и приложить требуемые оригинальные уведомления о лицензиях.

Спасибо разработчикам DXVK и сообществам Python, Tcl/Tk и PyInstaller.
