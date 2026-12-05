# Сторонние компоненты

Imago fixa использует Python, Qt/PySide6, Pillow и pypdf. В переносимой сборке также могут присутствовать вспомогательные зависимости этих библиотек. Тексты лицензий, найденные в установленных пакетах при сборке, сохранены в `licenses`.

Публичная сборка использует динамически загружаемые Qt/PySide6 6.12.0 с сохранением прав, предусмотренных LGPLv3. Исходники соответствующих сторонних библиотек и сведения об их замене приведены в `licenses/SOURCES.md` внутри сборки и в `THIRD_PARTY_SOURCES.md` публичного репозитория. Qt Virtual Keyboard, не используемый этим редактором, в публичную сборку не включается.

Условия использования собственных частей Imago fixa описаны в `USAGE.md`; они не ограничивают права, предоставленные лицензиями сторонних компонентов.

- Python: [лицензия Python](https://docs.python.org/3/license.html).
- Qt/PySide6: [проект Qt for Python](https://doc.qt.io/qtforpython-6/), [сведения о лицензировании](https://doc.qt.io/qtforpython-6/licenses.html).
- Pillow: [проект и лицензия](https://github.com/python-pillow/Pillow/blob/main/LICENSE).
- pypdf: [проект и лицензия](https://github.com/py-pdf/pypdf/blob/main/LICENSE).
- PyInstaller: [лицензия и исключение для сборок](https://pyinstaller.org/en/stable/license.html).
- Шрифт Press Start 2P: Copyright 2012 The Press Start 2P Project Authors, SIL Open Font License 1.1. Шрифт используется в заголовках тёмной темы; текст лицензии находится в `assets/fonts/OFL-PressStart2P.txt`. [Официальный источник](https://github.com/google/fonts/tree/main/ofl/pressstart2p).

Демо-иллюстрации, элементы интерфейса и новая графика созданы для Imago fixa. Ollama и языковые модели не входят в сборку; их условия распространяются отдельно.

Технические источники: [локальный API Ollama](https://docs.ollama.com/api/chat), [преобразования PDF в pypdf](https://pypdf.readthedocs.io/en/stable/user/cropping-and-transforming.html), [рисование в потоках Qt](https://doc.qt.io/qt-6/threads-modules.html#painting-in-threads).
