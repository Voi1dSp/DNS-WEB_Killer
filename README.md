# EN: Блокирует веб-сайты в Windows через файл hosts — портативное приложение, не требующее установки и запуска служб. \\ # RU: Блокирует сайты в Windows через файл hosts — портативное приложение, не требующее установки и запуска служб.


# Site Blocker

<img src="icon-256.png" width="96" alt="Site Blocker icon">

**English** | [Русский](#русский)

![Platform](https://img.shields.io/badge/platform-Windows%207%2B-0078D6)
![.NET](https://img.shields.io/badge/.NET%20Framework-4.0%2B-512BD4)
![License](https://img.shields.io/badge/license-MIT-green)

---

## English

A small Windows utility that blocks websites locally — through the system `hosts` file. No services, drivers, browser extensions or router settings involved.

### Features

- Blocks a domain and its `www` version with one click.
- Accepts addresses in any form: `youtube.com`, `https://www.youtube.com/watch?v=...`, `m.vk.com:443/page` — only the domain is extracted.
- Validates input: latin letters, digits, dots and hyphens, a real top-level zone, correct label length — typical mistakes are caught before anything is written to `hosts`.
- Lists current blocks and removes several of them at once (multi-select with `Ctrl`/`Shift`).
- Flushes the DNS cache (`ipconfig /flushdns`) immediately, so changes take effect without a reboot.
- Creates a `hosts.bak` backup on the first write.

### How it works

The app appends lines to `C:\Windows\System32\drivers\etc\hosts`:

```
0.0.0.0 youtube.com # SiteBlocker
0.0.0.0 www.youtube.com # SiteBlocker
```

The `# SiteBlocker` comment is a service marker. It lets the program tell its own entries from everything else: foreign lines in `hosts` are never modified or deleted, and a block is only lifted from records the app created itself. That makes it safe to use on a machine where `hosts` was already edited by something else.

### Build

Requires Windows and the C# compiler shipped with .NET Framework 4.x (part of the OS, no separate SDK needed).

```bat
build.bat
```

The script invokes `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe` and produces `SiteBlocker.exe` with a manifest that requests administrator rights at startup and the `siteblocker.ico` application icon. On success the console prints `BUILD_OK`.

Manual build:

```bat
"%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\csc.exe" /nologo /target:winexe ^
  /platform:anycpu /optimize+ /codepage:65001 /win32manifest:siteblocker.manifest ^
  /win32icon:siteblocker.ico ^
  /out:SiteBlocker.exe /r:System.dll /r:System.Drawing.dll /r:System.Windows.Forms.dll ^
  siteblocker.cs
```

#### Alternative C++ implementation

`siteblocker.cpp` is the same functionality on raw Win32 API, without .NET. There is no build script for it; compile it with MSVC:

```bat
cl /nologo /EHsc /DUNICODE /D_UNICODE /O2 siteblocker.cpp /link /SUBSYSTEM:WINDOWS ^
  /MANIFESTUAC:"level='requireAdministrator'"
```

### Usage

1. Run `SiteBlocker.exe` (Windows will ask for elevation — it is required to write to `hosts`).
2. **"Add block"** tab: enter an address, press "Block" or `Enter`.
3. **"Blocked list"** tab: review current blocks and remove the selected ones.
4. Restart the browser if the site was open before blocking.

### Project structure

| File | Purpose |
| --- | --- |
| `siteblocker.cs` | Main version — WinForms, C# |
| `siteblocker.cpp` | Alternative Win32 API version (C++) |
| `siteblocker.manifest` | Manifest: administrator elevation request, DPI awareness |
| `siteblocker.ico` | Application icon, 16–256 px, embedded into the exe |
| `icon-256.png` | Icon preview used in this README |
| `ЧТО-ДЕЛАТЬ-ЕСЛИ-НЕ-РАБОТАЕТ-БЛОКИРОВКА — WHAT-TO-DO-IF-BLOCKING-DOES-NOT-WORK.md` | Troubleshooting guide (English and Russian): a blocked site still opens |
| `build.bat` | Builds the C# version via `csc.exe` |
| `SiteBlocker.exe` | Prebuilt binary (better published in Releases than committed) |

### Limitations

This is not parental control and not a firewall — it is a tool for voluntary self-restraint on your own computer.

- `hosts` only blocks the domain name. The site stays reachable via its IP, a third-party DNS, VPN, proxy or DNS-over-HTTPS inside the browser.
- Subdomains (`m.`, `music.`, `api.`, etc.) are not blocked automatically — add them separately.
- Already loaded pages and the browser cache may keep the site accessible until a restart or cache clear.
- Some antivirus tools watch `hosts` and may warn about the change.
- Administrator rights are required; without them the app shows a warning and exits.

If a blocked site still opens, follow the step-by-step guide (English and Russian): [ЧТО-ДЕЛАТЬ-ЕСЛИ-НЕ-РАБОТАЕТ-БЛОКИРОВКА — WHAT-TO-DO-IF-BLOCKING-DOES-NOT-WORK.md](ЧТО-ДЕЛАТЬ-ЕСЛИ-НЕ-РАБОТАЕТ-БЛОКИРОВКА%20%E2%80%94%20WHAT-TO-DO-IF-BLOCKING-DOES-NOT-WORK.md).

### Network-wide blocking (router)

Site Blocker edits `hosts` on one PC only. To filter every device in a Wi-Fi network, the decision has to be made by the gateway — the router itself. On OpenWrt (or Padavan on older MT7620/MT7621 hardware) this is done with a local DNS filter:

1. **Check the exact model.** OpenWrt supports only some Xiaomi revisions, and the wrong image bricks the device. Save the stock firmware and the recovery method (TFTP/breed) before starting.
2. **Flash OpenWrt** and make sure there is a writable overlay: AdGuard Home needs room for its binary and logs, and on 128 MB of RAM it runs tight — a USB stick helps.
3. **Install AdGuard Home** and point the router's resolver at it: dnsmasq forwards to AGH on port 53, and DHCP hands out the router as the only DNS server.
4. **Enforce DNS:** a firewall rule redirects all outbound port 53 traffic to the router and drops direct 53 to other hosts, so a client cannot choose its own resolver.
5. **Close the obvious bypasses:** block outbound 853 (DoT) and known DoH endpoints by IP list. This is a best-effort measure by nature.
6. **Add blocklists** in AGH, plus per-client rules if different devices need different policies.

What this approach cannot do:

- Forced DNS works only while the client obeys it. Android "Private DNS" (DoT) and browser DoH go around it — hence step 5, which is always incomplete.
- An obfuscated VPN on port 443 looks exactly like ordinary HTTPS; 100 % VPN blocking does not exist.
- Mobile data is outside the router's reach: a phone on LTE is not filtered at all.
- Firmware and blocklist updates occasionally break the setup and need re-checking.
- For children's devices, OS-level family profiles are more reliable than a gateway and survive updates.

### Manual rollback

Remove the lines marked `# SiteBlocker` from `hosts`, or restore the file from `C:\Windows\System32\drivers\etc\hosts.bak`, then run:

```bat
ipconfig /flushdns
```

### Support the project

If Site Blocker saved you some time, a few small things keep it going:

- ⭐ Star this repository — it helps others find the project.
- 🐞 Report a bug or a blocked-but-still-working site in **Issues** — that is how the domain extraction and validation rules get better.
- 🔗 Share it with someone who needs a simple, no-install site blocker.
- 💬 Suggest a feature you miss — pull requests are welcome.

Crypto donations:

- **Bitcoin (BTC):** `bc1qj5s9cf9mh5ukg8k2qdr7vyqn4yegmdr36sf6g7`
- **Ethereum (ETH):** `0xF4Ee4672B969A69D3d27687F3AFAdC40De585Aca`

### License

MIT — see the `LICENSE` file. Add it before publishing if it is missing.

---

## Русский

Небольшая утилита для Windows, которая блокирует сайты локально — через системный файл `hosts`. Без установки служб, драйверов, расширений для браузера и без правки настроек роутера.

### Что умеет

- Блокирует домен и его `www`-версию одной кнопкой.
- Принимает адрес в любом виде: `youtube.com`, `https://www.youtube.com/watch?v=...`, `m.vk.com:443/page` — из строки извлекается только домен.
- Проверяет ввод: латиница, цифры, точка и дефис, наличие доменной зоны, длина метки — типичные ошибки отсекаются до записи в `hosts`.
- Показывает список текущих блокировок и позволяет снять блок с нескольких строк сразу (выбор с `Ctrl`/`Shift`).
- Сразу сбрасывает DNS-кэш (`ipconfig /flushdns`), поэтому изменения применяются без перезагрузки.
- При первой записи создаёт резервную копию `hosts.bak`.

### Как это работает

Утилита дописывает в `C:\Windows\System32\drivers\etc\hosts` строки вида:

```
0.0.0.0 youtube.com # SiteBlocker
0.0.0.0 www.youtube.com # SiteBlocker
```

Комментарий `# SiteBlocker` — служебная метка. По ней программа отличает свои записи от чужих: чужие строки в `hosts` не изменяются и не удаляются, а блок снимается только с тех записей, которые создала сама утилита. Поэтому её можно спокойно использовать на машине, где `hosts` уже кем-то отредактирован.

### Сборка

Требуется Windows и компилятор C# из состава .NET Framework 4.x (ставится вместе с системой, отдельный SDK не нужен).

```bat
build.bat
```

Скрипт вызывает `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe` и собирает `SiteBlocker.exe` с манифестом, который запрашивает права администратора при запуске. При успехе в консоли будет `BUILD_OK`.

Сборка вручную:

```bat
"%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\csc.exe" /nologo /target:winexe ^
  /platform:anycpu /optimize+ /codepage:65001 /win32manifest:siteblocker.manifest ^
  /win32icon:siteblocker.ico ^
  /out:SiteBlocker.exe /r:System.dll /r:System.Drawing.dll /r:System.Windows.Forms.dll ^
  siteblocker.cs
```

#### Альтернативная реализация на C++

В репозитории лежит `siteblocker.cpp` — тот же функционал на чистом Win32 API, без .NET. Отдельного скрипта сборки для него нет; собрать можно компилятором MSVC:

```bat
cl /nologo /EHsc /DUNICODE /D_UNICODE /O2 siteblocker.cpp /link /SUBSYSTEM:WINDOWS ^
  /MANIFESTUAC:"level='requireAdministrator'"
```

### Запуск

1. Запустите `SiteBlocker.exe` (Windows сама предложит повышение прав — оно нужно для записи в `hosts`).
2. Вкладка **«Добавить блок»**: введите адрес, нажмите «Заблокировать» или `Enter`.
3. Вкладка **«Список блоков»**: посмотреть, что заблокировано, и снять блок с выбранных записей.
4. Перезапустите браузер, если сайт был открыт до блокировки.

### Структура проекта

| Файл | Назначение |
| --- | --- |
| `siteblocker.cs` | Основная версия — WinForms, C# |
| `siteblocker.cpp` | Альтернативная версия на Win32 API (C++) |
| `siteblocker.manifest` | Манифест: запрос прав администратора, DPI-awareness |
| `siteblocker.ico` | Иконка приложения, 16–256 px, встраивается в exe |
| `icon-256.png` | Превью иконки для этого README |
| `ЧТО-ДЕЛАТЬ-ЕСЛИ-НЕ-РАБОТАЕТ-БЛОКИРОВКА — WHAT-TO-DO-IF-BLOCKING-DOES-NOT-WORK.md` | Инструкция (английский и русский): заблокированный сайт всё равно открывается |
| `build.bat` | Сборка C#-версии через `csc.exe` |
| `SiteBlocker.exe` | Готовый собранный файл (лучше выложить в Releases, а не коммитить) |

### Ограничения

Это не родительский контроль и не межсетевой экран — инструмент рассчитан на добровольное самоограничение на своём компьютере.

- `hosts` блокирует только доменное имя. Сайт откроется, если заходить по IP, через сторонний DNS, VPN, прокси или DNS-over-HTTPS в браузере.
- Поддомены (`m.`, `music.`, `api.` и т. п.) не блокируются автоматически — их нужно добавлять отдельно.
- Запросы к уже открытым страницам и кэш браузера могут сохранять доступ до перезапуска или очистки кэша.
- Некоторые антивирусы и средства защиты следят за изменениями `hosts` и могут предупреждать о них.
- Требуются права администратора; без них приложение покажет предупреждение и закроется.

Если заблокированный сайт всё равно открывается — пошаговая инструкция (английский и русский): [ЧТО-ДЕЛАТЬ-ЕСЛИ-НЕ-РАБОТАЕТ-БЛОКИРОВКА — WHAT-TO-DO-IF-BLOCKING-DOES-NOT-WORK.md](ЧТО-ДЕЛАТЬ-ЕСЛИ-НЕ-РАБОТАЕТ-БЛОКИРОВКА%20%E2%80%94%20WHAT-TO-DO-IF-BLOCKING-DOES-NOT-WORK.md).

### Блокировка на всю сеть (роутер)

Site Blocker правит `hosts` только на одном компьютере. Чтобы фильтровать все устройства в Wi-Fi, решение должен принимать шлюз — сам роутер. На OpenWrt (или Padavan для старого железа на MT7620/MT7621) это делается локальным DNS-фильтром:

1. **Проверьте точную модель.** OpenWrt поддерживает лишь часть ревизий Xiaomi, а неподходящий образ превращает роутер в кирпич. Сохраните стоковую прошивку и способ восстановления (TFTP/breed) до начала работ.
2. **Прошейте OpenWrt** и позаботьтесь о записываемом overlay: AdGuard Home нужно место под бинарь и логи, а на 128 МБ RAM он живёт впритык — выручает USB-флешка.
3. **Установите AdGuard Home** и переведите на него резолвер роутера: dnsmasq пересылает запросы в AGH на порт 53, а DHCP выдаёт клиентам только адрес роутера как DNS.
4. **Закрепите DNS:** правило файрвола перенаправляет весь исходящий трафик на порт 53 на роутер и отбрасывает прямые запросы к чужим резолверам, чтобы клиент не мог выбрать свой.
5. **Закройте очевидные обходы:** заблокируйте исходящий 853 (DoT) и известные DoH-эндпоинты по IP-листам. Мера по своей природе неполная.
6. **Добавьте блок-листы** в AGH и правила по клиентам, если разным устройствам нужны разные политики.

Чего эта схема не умеет:

- Принудительный DNS работает, только пока клиент его слушается. Android «Private DNS» (DoT) и DoH в браузере уходят мимо — отсюда шаг 5, который никогда не бывает полным.
- Обфусцированный VPN на порту 443 неотличим от обычного HTTPS; 100 % блокировки VPN не существует.
- Мобильный интернет роутеру неподконтролен: телефон в LTE не фильтруется вообще.
- Обновления прошивки и списков периодически ломают схему, и её приходится перепроверять.
- Для детских устройств профили ограничений на уровне ОС надёжнее шлюза и переживают обновления.

### Как откатить всё вручную

Удалите из `hosts` строки с меткой `# SiteBlocker` либо восстановите файл из `C:\Windows\System32\drivers\etc\hosts.bak`, затем выполните:

```bat
ipconfig /flushdns
```

### Поддержать проект

Если Site Blocker сэкономил вам время, поддержать его можно простыми вещами:

- ⭐ Поставьте звезду репозиторию — так проект легче находят другие.
- 🐞 Сообщите об ошибке или о сайте, который заблокирован, но всё равно открывается, в **Issues** — именно на таких отчётах улучшаются правила разбора и проверки доменов.
- 🔗 Поделитесь утилитой с тем, кому нужен простой блокировщик без установки.
- 💬 Предложите функцию, которой не хватает, — pull requests приветствуются.

Криптовалютные реквизиты:

- **Bitcoin (BTC):** `bc1qj5s9cf9mh5ukg8k2qdr7vyqn4yegmdr36sf6g7`
- **Ethereum (ETH):** `0xF4Ee4672B969A69D3d27687F3AFAdC40De585Aca`

### Лицензия

MIT — см. файл `LICENSE`. Если файла ещё нет, добавьте его при публикации.
