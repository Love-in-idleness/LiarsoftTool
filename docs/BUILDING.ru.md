# Сборка и упаковка

[中文](BUILDING.zh.md) | [English](BUILDING.en.md) | [Русский](BUILDING.ru.md) | [日本語](BUILDING.ja.md)

[Вернуться к каталогу документации](README.ru.md) · [Основной README](../README.ru.md)

Все команды выполняются из корня репозитория. Зависимости сборки нужны только на сборочной машине; пользователям готовых релизов среда разработки не требуется.

## Зависимости и параметры CMake

| Область | Требуемые зависимости |
| --- | --- |
| Ядро / CLI | CMake 3.10+, компилятор C++17, WebP, Vorbis/Ogg, статическая библиотека `uchardet`, `libcurl` 7.85+; в Unix также `iconv` |
| GUI (дополнительно) | GTK4 4.10+, libadwaita 1.5+, `gettext`, `pkg-config` |
| Аудиопросмотр (дополнительно) | Медиабэкенд GTK, плагины GStreamer `base` и `good` |
| Тесты (дополнительно) | `libvorbisenc`; для безголовых GUI-тестов в Linux также нужны `xvfb-run`, `xgettext`, `msgcmp` |

| Параметр CMake | По умолчанию | Назначение |
| --- | --- | --- |
| `BUILD_GUI` | `ON` | Сборка графического интерфейса GTK4/libadwaita; значение `OFF` собирает только CLI без зависимостей GUI |
| `BUILD_TESTING` | `ON` | Сборка и регистрация тестов CTest |
| `BUILD_RUNTIME` | `OFF` | Включение общих модулей и тестов RScript Runtime в основной сборке |

## Linux

Debian / Ubuntu (при наличии в репозиториях указанных минимальных версий):

```bash
sudo apt install build-essential cmake pkg-config libwebp-dev libvorbis-dev libogg-dev libuchardet-dev libcurl4-openssl-dev libgtk-4-dev libadwaita-1-dev gettext gstreamer1.0-plugins-base gstreamer1.0-plugins-good
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j2
ctest --test-dir build --output-on-failure
```

Исполняемые файлы создаются в `build/liarsofttool` и `build/liarsofttool-gui`. Для сборки только CLI передайте `-DBUILD_GUI=OFF` на этапе конфигурации.

## Windows (MSYS2 UCRT64)

Установите зависимости в терминале MSYS2 **UCRT64** и выполните в корне репозитория:

```bash
pacman -S mingw-w64-ucrt-x86_64-{gcc,cmake,make,pkgconf,libadwaita,gettext-tools,libwebp,libvorbis,libogg,uchardet,curl,gstreamer,gst-plugins-base,gst-plugins-good}
cmake -S . -B build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release
cmake --build build -j2
bash tools/bundle_windows.sh build build/windows-bundle /ucrt64
```

- Каталог назначения `build/windows-bundle` не должен существовать заранее.
- `windows-bundle` — промежуточный каталог с библиотеками; проверить сборку можно запуском `build/windows-bundle/bin/liarsofttool-gui.exe`.
- Плагины GStreamer и их сканер необходимы для предпросмотра аудио и должны сохраняться вместе с GTK.
- Для сборки только CLI передайте `-DBUILD_GUI=OFF`; GTK4/libadwaita и `bundle_windows.sh` не потребуются.

## Однофайловые релизы Windows

Установите [Enigma Virtual Box](https://www.enigmaprotector.com/en/downloads.html) и используйте Python 3.9+ и GNU `objdump`, чтобы упаковать промежуточный каталог в раздельные однофайловые EXE для CLI и GUI (конечным пользователям упаковщик не нужен):

```bash
python tools/pack_windows.py build/windows-bundle build/windows-single "C:/Program Files/Enigma Virtual Box/enigmavbconsole.exe"
python tests/test_windows_pack.py
```

- Каталог вывода `build/windows-single` не должен существовать заранее.
- Публикуйте `liarsofttool.exe` и `liarsofttool-gui.exe` по отдельности, не объединяя их в один ZIP.
- Включены сжатие и поддержка подпроцессов медиабэкенда GUI; CLI содержит только собственные зависимости.
- После упаковки обязательно проверьте конвертацию, все четыре языка интерфейса, просмотр изображений и воспроизведение аудио — одного факта создания EXE недостаточно.
- Скрипт можно запускать и на Linux при установленном Wine; пути преобразуются через `winepath`.

## Кросс-сборка Windows из Linux

Подготовьте библиотеки WebP, Vorbis/Ogg, статический `uchardet`, `libcurl` 7.85+ под целевую платформу Windows и инструментарий MinGW. Укажите их через `CMAKE_PREFIX_PATH` или соответствующие переменные CMake, чтобы не скомпоновать системные библиотеки Linux.

Пример для CLI:

```bash
cmake -S . -B build/win -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_SYSTEM_NAME=Windows -DBUILD_GUI=OFF \
    -DCMAKE_CXX_COMPILER=x86_64-w64-mingw32-g++-posix \
    -DCMAKE_PREFIX_PATH=/path/to/windows-dependencies
cmake --build build/win -j2
```

- Для кросс-сборки GUI дополнительно требуются согласованные библиотеки разработки GTK4/libadwaita под Windows и файлы `pkg-config`.
- Компилятор и все библиотеки должны использовать единую архитектуру, среду исполнения и модель потоков; нельзя смешивать библиотеки UCRT64 и MINGW64.

## Необязательно: RScript Runtime

RScript Runtime сопровождается в основной ветке вместе с конвертером и не входит в обычную сборку:

- Добавьте `-DBUILD_RUNTIME=ON` при конфигурации основного проекта, чтобы включить общие модули и тесты runtime.
- 32-разрядный загрузчик Windows и функциональные DLL можно собирать отдельно без GTK и libcurl; см. [RScript Runtime: Сборка и проверка](../runtime/README.ru.md#сборка-и-проверка).

## Автоматическая сборка (CI)

[GitHub Actions](../.github/workflows/ci.yml) выполняет сборку и тестирование при отправке коммитов, запросах на слияние и ручном запуске:

- Linux x64: CLI, GUI и общие модули runtime;
- Windows x64: CLI и GUI (MSYS2 UCRT64);
- Windows x86 (32-разрядный): runtime с включёнными и отключёнными игровыми модулями.

Тесты используют только сгенерированные образцы, не запускают игры и не загружают игровые ресурсы; рабочий процесс не публикует релизы автоматически. Результаты и журналы доступны на вкладке Actions репозитория.
