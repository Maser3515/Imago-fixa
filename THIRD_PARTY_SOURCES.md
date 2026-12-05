# Sources and replacement of third-party libraries

This application dynamically loads unmodified Qt/PySide 6.12.0 libraries. Imago fixa application sources are private. The following archive contains only third-party library sources and original build files.

[Download the corresponding third-party sources](https://github.com/Maser3515/Imago-fixa/releases/download/v1.2.0/ImagoFixa-third-party-sources.zip). The same release page supplies the application binary and these sources without a fee.

- [qtbase-everywhere-src-6.12.0.tar.xz](https://download.qt.io/official_releases/qt/6.12/6.12.0/submodules/qtbase-everywhere-src-6.12.0.tar.xz) — SHA-256 `a951bd163c7b80fc6b8c88d7668fb56abf91c152373e13c10666763238131307`
- [qtsvg-everywhere-src-6.12.0.tar.xz](https://download.qt.io/official_releases/qt/6.12/6.12.0/submodules/qtsvg-everywhere-src-6.12.0.tar.xz) — SHA-256 `e4ab39534ec97987b1b9b60ef7f4d3253d5912a69f8c713a01753174a4029331`
- [qtimageformats-everywhere-src-6.12.0.tar.xz](https://download.qt.io/official_releases/qt/6.12/6.12.0/submodules/qtimageformats-everywhere-src-6.12.0.tar.xz) — SHA-256 `0943132b5db8de6b6a7f1d162682173e8763c7ed94e80fd39113292845f67762`
- [qttranslations-everywhere-src-6.12.0.tar.xz](https://download.qt.io/official_releases/qt/6.12/6.12.0/submodules/qttranslations-everywhere-src-6.12.0.tar.xz) — SHA-256 `85929c0c30d6f273f23bd879bb69803ea17b010ab73cab2f8abf95357f6f6bbb`
- [pyside-setup-everywhere-src-6.12.0.tar.xz](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.12.0-src/pyside-setup-everywhere-src-6.12.0.tar.xz) — SHA-256 `099c1a597cf33c1b000e11cf68a0b82d216fb802bf81726efc720394f10c7751`

Qt/PySide shared libraries are under `_internal/PySide6` and `_internal/shiboken6`. Compatible modified versions may replace them. The program performs no signature or hash check preventing such replacement. Keep the CPU architecture, Python ABI and Qt/PySide interface compatible. Build instructions are included in the original source archives; see also https://doc.qt.io/qt-6/windows-building.html and https://doc.qt.io/qtforpython-6/building_from_source/index.html .

Rights under the LGPL, including reverse engineering for debugging modifications to the covered libraries, are not restricted by Imago fixa usage terms.
