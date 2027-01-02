# RuniDesk

Удалённый доступ к компьютерам Windows и Linux. Во время сеанса можно управлять рабочим столом, передавать файлы и общаться в чате. Подключайтесь только к своим устройствам или с разрешения владельца.

[Скачать RuniDesk](https://github.com/neonvalve/RuniDesk-releases/releases/latest) · [Первое подключение](QUICKSTART.md) · [Инструкции на русском](https://runidesk.ru/) · [Поддержка](mailto:admin@runidesk.ru)

**English** · RuniDesk lets you help someone on a Windows or Linux computer, transfer files and chat during a session. The person receiving help runs RuniDesk. The helper can use a browser or the desktop app. Connect only with the owner’s permission.

[Get started in 9 languages](QUICKSTART.md) · [Windows downloads](https://runidesk.com/en/windows) · [Linux packages](https://runidesk.com/en/linux) · [Browser instructions](https://runidesk.com/en/remote-support#browser)

## Как подключиться

Попросите человека у удалённого компьютера открыть RuniDesk и включить приём подключений. Если вы помогаете из браузера, установка приложения на вашей стороне не нужна. [Пошаговая инструкция для обоих участников](https://runidesk.ru/remote-support#browser).

* [Как передать файл между Windows и Linux](https://runidesk.ru/file-transfer)
* [Как проверить вместе с бухгалтером, почему отчёт в 1С пустой](https://runidesk.ru/support-1c)
* [Как подключить модель и настроить ИИ-агента в RuniDesk Pro](https://runidesk.ru/ai-agent)

## Выбор сборки

| Система | Какой файл выбрать |
| --- | --- |
| [Windows 11 и Windows 10 с версии 1809](https://runidesk.ru/windows) | Для обычной установки на x64 выберите файл с окончанием `-setup.exe` без меток `legacy` и `win32`. Для запуска из папки подойдёт `-win64.zip`. |
| [Windows 7 SP1, 8 и 8.1](https://runidesk.ru/windows) | Выберите сборку с меткой `legacy` на Qt 5. Проверьте разрядность системы. |
| [32-разрядная Windows](https://runidesk.ru/windows) | Ищите `win32` в имени установщика или архива. Для старых версий Windows нужны обе метки, `legacy` и `win32`. |
| [Ubuntu 24.04 amd64](https://runidesk.ru/linux) | Пакет с пометкой `ubuntu24` или архив `ubuntu24-amd64.tar.gz`. |
| [Debian 13 amd64](https://runidesk.ru/linux) | Пакет с пометкой `debian13` или архив `debian13-amd64.tar.gz`. |

Распакуйте переносимую версию целиком. В Linux для приёма подключений нужен открытый графический сеанс. На Wayland система может запросить разрешение на показ экрана.

## Проверка загрузки

Сравните SHA-256 скачанного файла с суммой из того же выпуска. Для файлов с меткой `win32` используйте `SHA256SUMS-win32.txt`, для остальных сборок — `SHA256SUMS.txt`. В Windows выполните `Get-FileHash` в PowerShell, в Linux — `sha256sum` с именем файла.

Этот репозиторий содержит документацию и готовые выпуски RuniDesk. Скачивайте программу из раздела **Assets** выбранного выпуска. Автоматические архивы **Source code** содержат файлы репозитория. Лицензия на программу и сведения о сторонних компонентах входят в поставку.

**English** · Download the installer or archive from **Assets** on the [latest release](https://github.com/neonvalve/RuniDesk-releases/releases/latest). The automatic **Source code** archives contain repository files only. Verify the SHA-256 hash against `SHA256SUMS-win32.txt` for `win32` builds or `SHA256SUMS.txt` for the other builds.
