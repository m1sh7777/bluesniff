# Third-party notices

The standalone app includes Qt 6.10.2, PySide6 Essentials 6.10.2, and
Shiboken6 6.10.2 under the GNU Lesser General Public License, version 3.
Qt and its Python bindings are copyright The Qt Company Ltd. and contributors.
See the [LGPL v3](licenses/LGPL-3.0-only.txt) and
[GPL v3](licenses/GPL-3.0-only.txt) license texts.

Corresponding source is available from [Qt 6.10.2](https://download.qt.io/official_releases/qt/6.10/6.10.2/)
and [Qt for Python 6.10.2](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.10.2-src/).
You may replace these libraries and reverse-engineer the combined work to debug
those modifications. The executable supports an interface-compatible external
Qt runtime, including modified Qt, PySide6, and Shiboken6.

Install or unpack compatible Windows x64 wheels into a directory that contains
both the `PySide6` and `shiboken6` folders. Set `BLUESNIFF_QT_DIR` to the
absolute path of that directory and launch the same executable from PowerShell.

```powershell
$env:BLUESNIFF_QT_DIR = 'C:\path\to\compatible-qt'
.\BlueSniff.exe
```

Use a runtime compatible with the executable's Python 3.12 and Qt 6.10.2
interfaces. Clear the environment variable to return to the packaged runtime.
Qt's included components have separate [third-party notices](https://doc.qt.io/qt-6/qt-attribution.html).

- [Bleak](licenses/Bleak.txt) and [PyWinRT](licenses/PyWinRT.txt) are licensed under MIT.
- [Python](licenses/Python.txt) is licensed under the Python Software Foundation License.
- [typing_extensions](licenses/typing_extensions.txt) is licensed under the Python Software Foundation License.
- [PyInstaller](https://pyinstaller.org/en/stable/license.html) uses a GPL exception for its bootloader in distributed apps.
- The executable uses the system Visual C++ runtime. Microsoft supplies the [x64 redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe) separately.
- [DejaVu Sans Mono 2.37](https://dejavu-fonts.github.io/) is distributed with its [font license](licenses/DejaVu.txt).
- The [Bluetooth company registry](https://github.com/NordicSemiconductor/bluetooth-numbers-database/tree/ff94f14a22283e5af95b573c9ca4b2e393c2c98b) is distributed under Nordic Semiconductor's [BSD 3-Clause license](licenses/Nordic-Bluetooth-Numbers.txt).
