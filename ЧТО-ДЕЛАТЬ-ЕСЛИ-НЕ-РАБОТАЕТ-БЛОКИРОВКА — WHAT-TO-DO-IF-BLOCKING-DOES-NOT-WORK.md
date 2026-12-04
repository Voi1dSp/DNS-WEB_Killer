# Что делать, если блокировка не работает

**English** | [Русский](#русский)

---

## English

The site is on the list, but it still opens. The checks below go from the most common cause to the rare one — the first two are enough in most cases.

---

### Step 1. Check that the entry is actually in hosts

Open **cmd** (Win+R → `cmd` → Enter) and run, replacing the domain with yours:

```bat
findstr /i "mydomen.com" %SystemRoot%\System32\drivers\etc\hosts
```

You should see:

```
0.0.0.0 mydomen.com # SiteBlocker
0.0.0.0 www.mydomen.com # SiteBlocker
```

- **No lines** → the record was not saved. Most likely the app ran without administrator rights, or an antivirus rolled the file back (see step 5). Start `SiteBlocker.exe` again, add the domain, and repeat the check.
- **Lines present** → go to step 2.

### Step 2. Check that the name resolves to 0.0.0.0

```bat
ping mydomen.com
```

- **"could not find host"** or an answer of `0.0.0.0` → the block works at system level and the problem is in the browser. Go to step 3.
- **A real IP answers** (for example `87.250.250.242`) → the DNS cache is stale. Run:

```bat
ipconfig /flushdns
```

and repeat `ping`. If a real IP is still returned, the name resolves around `hosts` — that is DoH (step 4) or a typo in the record (check the domain character by character, including the `.ru`/`.net`/`.com` zone).

### Step 3. The browser keeps an old connection or cache

This is the most common case after step 2 succeeds.

1. Close the browser **completely** — all windows, not just the tabs. Check Task Manager (`Ctrl+Shift+Esc`) that no browser processes are left.
2. Open the browser again and type the address by hand (not from a bookmark or history).
3. Try a private/InPrivate window — it starts with a clean cache.
4. If that does not help, reboot the computer.

### Step 4. Disable Secure DNS (DoH)

With DNS-over-HTTPS enabled, the browser resolves names on its own through a third-party server, and the system `hosts` simply does not exist for it: `ping` cannot find the domain, yet the browser opens the site.

**Firefox**

1. Menu → Settings → Privacy & Security.
2. Scroll to the bottom → "Enable secure DNS" → choose **Off**.
3. If the item is missing: open `about:config` in the address bar, accept the risk, set `network.trr.mode` to `5`, then `doh-rollout.mode` to `0`.
4. Restart the browser.

**Chrome**

Settings → Privacy and security → Security → "Use secure DNS" → **Off**.

**Edge**

Settings → Privacy, search, and services → Security → "Use secure DNS" → **Off**.

**Yandex Browser, Opera, Vivaldi, Brave**

Settings → "Security"/"Network" section → turn off "Secure DNS" or "DNS over HTTPS".

Restart the browser and open the site again.

### Step 5. An antivirus restored the hosts file

Kaspersky, ESET, Dr.Web, Avast and some "optimizers" watch `hosts` and restore it from their own copy.

1. Open the antivirus protection settings and find the `hosts` option ("Hosts file protection", "Change control").
2. Allow the change or add `SiteBlocker.exe` to the exclusions.
3. Add the domain again and repeat step 1.

### Step 6. Proxy, VPN, extensions

If traffic goes through a proxy or VPN, blocking by name will not work — the connection bypasses `hosts`.

1. Disable VPN extensions and "accelerators" in the browser.
2. Check the system proxy: Settings → Network & Internet → Proxy → "Use a proxy server" must be off.
3. In cmd: `netsh winhttp show proxy` must report "Direct access (no proxy server)".

### Step 7. Check the address itself

Exactly the domain you entered is blocked. Look at the address bar after the page loads:

- `m.mydomen.com`, `lk.mydomen.com`, `api.mydomen.com` — subdomains are not blocked automatically. Add the one you need separately.
- The site moved to another domain after loading (`mydomen.net`) — block the new address.
- The site opens in a separate app or client rather than a browser — `hosts` may not apply there.

### If nothing helped

- Make sure `SiteBlocker.exe` runs as administrator: the window title shows no warnings, and a UAC prompt appears on start.
- Remember the limits of the method: `hosts` affects this computer only. A phone, tablet or TV on the same Wi-Fi network will not see the block — they need router-level configuration (see "Network-wide blocking" in the README).
- Direct access by the site's IP address, as well as VPN/proxy bypass, will not be stopped by `hosts` — by design.

---

## Русский

Сайт добавлен в список, но открывается. Ниже — проверки по порядку, от самой частой причины к редкой. Почти всегда достаточно первых двух пунктов.

### Шаг 1. Проверить, что запись вообще есть в hosts

Откройте **cmd** (Win+R → `cmd` → Enter) и выполните, подставив свой домен:

```bat
findstr /i "mydomen.com" %SystemRoot%\System32\drivers\etc\hosts
```

Должны появиться строки:

```
0.0.0.0 mydomen.com # SiteBlocker
0.0.0.0 www.mydomen.com # SiteBlocker
```

- **Строк нет** → запись не сохранилась. Скорее всего, приложение запускалось без прав администратора, либо антивирус откатил файл (см. шаг 5). Запустите `SiteBlocker.exe` ещё раз, добавив домен, и повторите проверку.
- **Строки есть** → переходите к шагу 2.

### Шаг 2. Проверить, что имя резолвится в 0.0.0.0

```bat
ping mydomen.com
```

- **«Не удалось найти узел»** или ответ `0.0.0.0` → блокировка на уровне системы работает, проблема в браузере. Идите к шагу 3.
- **Отвечает реальный IP** (например, `87.250.250.242`) → устарел DNS-кэш. Выполните:

```bat
ipconfig /flushdns
```

и повторите `ping`. Если IP всё равно реальный, значит имя резолвится в обход `hosts` — это DoH (шаг 4) или запись с опечаткой (проверьте домен посимвольно, включая зону `.ru`/`.net`/`.com`).

### Шаг 3. Браузер держит старое соединение или кэш

Самый частый случай после успешного шага 2.

1. Закройте браузер **полностью**: все окна, а не только вкладки. Проверьте в Диспетчере задач (`Ctrl+Shift+Esc`), что процессов браузера не осталось.
2. Откройте браузер заново и введите адрес вручную (не через закладку и не через историю).
3. Проверьте в приватном/InPrivate-окне — оно стартует с чистым кэшем.
4. Если не помогло — перезагрузите компьютер.

### Шаг 4. Отключить «Защищённый DNS» (DoH)

С включённым DNS-over-HTTPS браузер резолвит домены сам, через сторонний сервер, и системный `hosts` для него не существует: `ping` домен не находит, а браузер сайт открывает.

**Firefox**

1. Меню → Настройки → Приватность и защита.
2. Прокрутите до конца → «Включить защищённый DNS» → выберите **Выкл.**
3. Если пункта нет: в адресной строке `about:config`, принять риск, найти `network.trr.mode` → поставить `5`, затем `doh-rollout.mode` → `0`.
4. Перезапустить браузер.

**Chrome**

Настройки → Конфиденциальность и безопасность → Безопасность → «Использовать безопасный DNS» → **Выкл.**

**Edge**

Настройки → Конфиденциальность, поиск и службы → Безопасность → «Использовать безопасный DNS» → **Выкл.**

**Яндекс Браузер, Opera, Vivaldi, Brave**

Настройки → раздел «Безопасность»/«Сеть» → отключить «Защищённый DNS» или «DNS over HTTPS».

После отключения перезапустите браузер и снова откройте сайт.

### Шаг 5. Антивирус вернул файл hosts

Kaspersky, ESET, Dr.Web, Avast и некоторые «оптимизаторы» следят за `hosts` и восстанавливают его из своей копии.

1. Откройте защиту/настройки антивируса и найдите опцию про `hosts` («Защита файла hosts», «Контроль изменений»).
2. Разрешите изменение или добавьте `SiteBlocker.exe` в исключения.
3. Добавьте домен заново и проверьте шаг 1.

### Шаг 6. Прокси, VPN, расширения

Если трафик идёт через прокси или VPN, блокировка по имени не сработает — соединение уходит мимо `hosts`.

1. Отключите VPN-расширения и «ускорители» в браузере.
2. Проверьте системный прокси: Параметры → Сеть и Интернет → Прокси → «Использовать прокси» должно быть выключено.
3. В cmd: `netsh winhttp show proxy` — должно быть «Direct access (no proxy server)».

### Шаг 7. Проверить сам адрес

Блокируется ровно тот домен, который указан. Посмотрите на адресную строку после загрузки:

- `m.mydomen.com`, `lk.mydomen.com`, `api.mydomen.com` — поддомены не блокируются автоматически. Добавьте нужный отдельно.
- Сайт после загрузки переехал на другой домен (`mydomen.net`) — блокируйте новый адрес.
- Сайт открывается в отдельном приложении или клиенте, а не в браузере — там `hosts` может не применяться.

### Если ничего не помогло

- Убедитесь, что `SiteBlocker.exe` запущен от имени администратора: в заголовке окна не должно быть предупреждений, а при старте появляется запрос UAC.
- Помните про границы метода: `hosts` действует только на этом компьютере. Телефон, планшет и телевизор в той же Wi-Fi-сети блокировку не увидят — для них нужна настройка на роутере (см. раздел «Блокировка на всю сеть» в README).
- Прямой переход по IP-адресу сайта, а также обход через VPN/прокси `hosts` не остановит by design.
