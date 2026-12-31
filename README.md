# Blood Chain 0.5.1 · Windows x64

[Русский](#ru) · [English](#en)

<a id="ru"></a>
## Русский

**Статус — в разработке.** Blood Chain объединяет локальный блокчейн и кошелёк в одном приложении для Windows x64.

### Установка

Скачай только **blood-chain.exe**. Открой PowerShell в папке с загруженным файлом и выполни команду без прав администратора.

```powershell
.\blood-chain.exe install
```

Закрой терминал и открой заново через меню «Пуск». В любой папке выполни `blood-chain --version`. Если используешь встроенный терминал VS Code, перезапусти сам редактор.

Установка копирует приложение в `%LOCALAPPDATA%\Programs\BloodChain` и добавляет этот каталог в пользовательский PATH. Для обновления запусти ту же команду из папки с новой версией. Чтобы удалить приложение, убери эту строку из пользовательского PATH и удали только установленный EXE. Кошельки и история переводов хранятся отдельно в выбранных тобой файлах.

Можно запустить без установки через `.\blood-chain.exe --help`. Красные акценты работают в совместимом терминале. Чтобы отключить их для сеанса, выполни `$env:NO_COLOR = "1"`. При перенаправлении вывода программа отключает цвета автоматически.

### Первый запуск

~~~powershell
blood-chain --help
blood-chain wallet --help
blood-chain demo
~~~

Без аргументов запускается demo. Программа создаёт два временных кошелька и переводит 25 монет из 100. Ожидай два блока, балансы 75 и 25 и сообщение «История проверена». Адреса каждый раз новые. Демо не меняет файлы кошельков.

### Язык

Русский выбран по умолчанию. Флаг `--lang ru` или `--lang en` в начале или конце команды действует один раз и имеет приоритет над переменной окружения. Имена команд, поля JSON и адреса одинаковы в обоих языках.

~~~powershell
blood-chain --lang en --help
$env:BLOOD_CHAIN_LANG = "en"
blood-chain demo
blood-chain --lang ru wallet --help
$env:BLOOD_CHAIN_LANG = "ru"
~~~

### Локальный узел · 0.5.1

Выбери один способ инициализации. `blood-chain init` предложит придумать пароль и создаст новый `genesis.wallet`. Если у тебя уже есть кошелёк, вместо этого укажи его публичную карточку, например `blood-chain init alice.wallet.public.json`. Можно также передать сам адрес. Убедись, что у тебя есть ключи от этого адреса. Именно ему начисляются первые 100 монет. Повторный init не перезаписывает сеть.

~~~powershell
blood-chain init
blood-chain status
blood-chain block 0
blood-chain start
~~~

`start` держит терминал открытым до **Ctrl+C**. Раз в секунду узел проверяет папку `inbox`. В другом терминале можно выполнять запросы даже после остановки узла. Замени значения в угловых скобках своими данными.

| Команда | Результат |
|---|---|
| `blood-chain status` | Запущен ли узел, адрес сети, высота, количество блоков и переводов, хеш последнего блока и путь к данным |
| `blood-chain balance <address>` | Баланс и следующий nonce отправителя |
| `blood-chain history <address>` | Начисление genesis, входящие и исходящие переводы, их хеши |
| `blood-chain block <height>` | Блок по высоте, начиная с нуля, хеш родителя и список переводов |
| `blood-chain tx <hash>` | Сумма, адреса, nonce, номер и хеш блока. Скопируй 64 символа после `tx` из history |

**Добавление перевода.** Команда `wallet send` подписывает файл. Для включения в цепочку скопируй готовый файл в `inbox`. Используй имена `001.json`, `002.json` и так далее в порядке применения. Узел оставляет файлы на месте, пропускает повторы и сообщает об отклонённых переводах. После исправления порядка перезапусти узел. Один принятый перевод создаёт один блок.

~~~powershell
Copy-Item .\tx1.json "$env:LOCALAPPDATA\BloodChain\node\inbox\001.json"
blood-chain status
blood-chain block 1
~~~

**Без постоянного процесса.** При остановленном узле `blood-chain start --once` обработает inbox один раз. Чтобы применить файлы напрямую, выполни `blood-chain start --once tx1.json tx2.json`. Файлы должны относиться к этой сети и ещё не входить в цепочку. Явный список записывается целиком только при успехе всех проверок. В режиме inbox каждый файл проверяется отдельно. Одновременно доступен только один процесс записи.

**Данные.** Каталог по умолчанию — `%LOCALAPPDATA%\BloodChain\node`. Для отдельной сети установи `$env:BLOOD_CHAIN_HOME = "D:\BloodNode"` до init и используй ту же переменную в других терминалах. Узел сохраняет `chain.json` с атомарной заменой файла. Запросы повторно проверяют цепочку и подписи с начального блока, поэтому время чтения растёт вместе с историей. Для резервной копии останови узел, сохрани `chain.json` и отдельно зашифрованные кошельки. Смена содержимого всей локальной копии не обнаруживается без независимого эталона. Команды `demo`, `verify` и `replay` не меняют хранилище.

### Что готово

| Часть | Возможности |
|---|---|
| Ядро | Начальный блок, высота, SHA-256, связь с родителем, проверка блоков, повторное применение истории |
| Переводы | Целые суммы, проверка баланса, сети, адреса, подписи и nonce. Ошибка одного перевода отменяет весь блок |
| Кошелёк | Генерация ключей, публичная карточка, подписи ML-DSA-65, зашифрованный файл формата v2 с Argon2id и AES-256-GCM |
| Комментарии | ML-KEM-768, HKDF-SHA-256 и AES-256-GCM. До 512 байт UTF-8. Сумма и адреса публичны |
| Консоль | Создание кошелька, подпись, чтение, проверка переводов и расчёт балансов на русском и английском |

**Ограничения.** Блоки сохраняются локально. P2P, консенсуса и сетевой финальности пока нет. Своя реализация криптографии не проходила независимый аудит. Используй только тестовые монеты.

### Первая транзакция

1. Создай два кошелька. Ввод пароля скрыт. Минимум — 14 символов. Существующие файлы не перезаписываются. Команда new выводит адрес, который PowerShell сохранит в переменную.

~~~powershell
$genesis = blood-chain wallet new alice.wallet
blood-chain wallet new bob.wallet
$genesis
~~~

2. В этой сети адрес genesis задаёт сеть и получает 100 монет при каждом воспроизведении. Проверь адрес получателя, введи `yes` для подписи и при желании добавь комментарий. Подписание создаёт файл перевода. Для расчёта балансов выполни replay.

~~~powershell
blood-chain wallet send alice.wallet bob.wallet.public.json 25 0 tx1.json --network $genesis
blood-chain wallet read bob.wallet tx1.json
blood-chain verify $genesis tx1.json
blood-chain replay $genesis tx1.json
~~~

3. У каждого отправителя свой счётчик nonce. Первая отправка Алисы имеет номер 0, вторая — 1. У Боба первая отправка по-прежнему имеет номер 0. Чтобы вернуть 7 монет, передай обе транзакции в исходном порядке.

~~~powershell
blood-chain wallet send bob.wallet alice.wallet.public.json 7 0 tx2.json --network $genesis
blood-chain replay $genesis tx1.json tx2.json
~~~

Результат — 67 у Алисы и 33 у Боба. Консоль собирает по одному блоку на файл. Команда verify проверяет предоставленную последовательность с указанным genesis. Она не устанавливает, какая история принята другими узлами.

**Уже есть кошелёк v2?** Сохрани файл `.wallet` и пароль. Вместо старого `wallet.exe public` используй `blood-chain wallet public alice.wallet`. Чтобы получить адрес существующего кошелька, выполни следующую команду с нужным именем файла.

~~~powershell
$genesis = (blood-chain wallet public alice.wallet | ConvertFrom-Json).address
~~~

Передавай получателям только публичную карточку `.wallet.public.json`. Закрытый файл `.wallet` и его резервную копию храни отдельно. Восстановление забытого пароля не предусмотрено.

### Сборка и тесты

Проверено на anomalyco/blood 0.0.28. В VS Code **Ctrl+Shift+B** собирает один файл. Из PowerShell в корне проекта:

~~~powershell
blood check
blood lint
blood test --release --offline
$env:BLOOD_CPU = "generic"
blood build --release -o blood-chain.exe
~~~

[Точка входа](main.blood) · [Ядро](core/chain.blood) · [Транзакции](core/transactions.blood) · [Кошелёк](wallet/cli.blood) · [Криптография](crypto/) · [Тесты](tests/)

---

<a id="en"></a>
## English

**Status — in development.** Blood Chain combines a local blockchain and wallet in one Windows x64 application.

### Installation

Download only **blood-chain.exe**. Open PowerShell in the download folder and run this command as a regular user.

```powershell
.\blood-chain.exe install
```

Close the terminal and reopen it from the Start menu. Run `blood-chain --version` from any directory. For the VS Code integrated terminal, restart VS Code itself.

The installer copies the executable to `%LOCALAPPDATA%\Programs\BloodChain` and adds that directory to your user PATH. To update, run the same command from the new download folder. To uninstall, remove this entry from your user PATH and delete only the installed executable. Wallets and transactions stay in the files you created.

For portable use, run `.\blood-chain.exe --help` without installing. Red highlights appear in compatible terminals. Set `$env:NO_COLOR = "1"` to disable them for the session. Redirected output is always plain text.

### Quick start

~~~powershell
blood-chain --lang en --help
$env:BLOOD_CHAIN_LANG = "en"
blood-chain wallet --help
blood-chain demo
~~~

Running without arguments also starts the demo. Two temporary wallets transfer 25 of the initial 100 coins. Expect two blocks, balances of 75 and 25, and “Replay OK”. Addresses change on each run. The demo leaves existing wallet files untouched.

### Language

Russian is the default. Set `$env:BLOOD_CHAIN_LANG = "en"` or `"ru"` for the current PowerShell session. Use `--lang en` or `--lang ru` at the beginning or end of a command to override the session setting for one run. Command names, JSON fields and addresses stay the same.

### Local node · 0.5.1

Choose one initialization method. `blood-chain init` prompts for a password and creates a new `genesis.wallet`. To use an existing wallet, run `blood-chain init alice.wallet.public.json` instead. An address is also accepted. Make sure you control its keys. This address receives the initial 100 coins. Repeating init never replaces an existing network.

~~~powershell
blood-chain init
blood-chain status
blood-chain block 0
blood-chain start
~~~

`start` keeps the terminal open until **Ctrl+C**. It checks `inbox` every second. Run queries in a second terminal or after stopping the node. Replace the bracketed placeholders with actual values.

| Command | Result |
|---|---|
| `blood-chain status` | Running state, network address, height, block and transaction counts, tip hash and data path |
| `blood-chain balance <address>` | Balance and next sender nonce |
| `blood-chain history <address>` | Genesis credit, incoming and outgoing payments with transaction hashes |
| `blood-chain block <height>` | Block at a zero-based height, parent hash and payments |
| `blood-chain tx <hash>` | Amount, addresses, nonce, block height and hash. Copy the 64 characters after `tx` from history |

**Adding a payment.** `wallet send` signs a file. Copy the completed file to `inbox` for inclusion. Use filenames such as `001.json` and `002.json` in execution order. The node leaves files in place, skips duplicates and reports rejections. Restart after correcting the order. Each accepted transaction creates one block.

~~~powershell
Copy-Item .\tx1.json "$env:LOCALAPPDATA\BloodChain\node\inbox\001.json"
blood-chain status
blood-chain block 1
~~~

**One-shot mode.** With the node stopped, `blood-chain start --once` scans the inbox once. To import files directly, use `blood-chain start --once tx1.json tx2.json`. These must be new transactions for the initialized network. An explicit list is committed only if every file passes. Inbox files are accepted independently. Only one writer can run at a time.

**Storage.** The default folder is `%LOCALAPPDATA%\BloodChain\node`. To use another network, set `$env:BLOOD_CHAIN_HOME = "D:\BloodNode"` before init and use the same setting in other terminals. The node atomically replaces `chain.json`. Each query verifies the history and signatures from genesis, so read time increases with chain length. Stop the node before backing up `chain.json` and keep encrypted wallet backups separately. Replacing the entire local history cannot be detected without an independent reference. `demo`, `verify` and `replay` leave stored blocks unchanged.

### What works today

| Component | Capabilities |
|---|---|
| Core | Genesis, heights, SHA-256 hashes, parent links, block validation and history replay |
| Transactions | Integer amounts, balances, network and address checks, signature verification and nonces. One invalid transfer rejects the whole block |
| Wallet | Key generation, public cards, ML-DSA-65 signatures and encrypted v2 wallet files with Argon2id and AES-256-GCM |
| Memos | ML-KEM-768, HKDF-SHA-256 and AES-256-GCM. Up to 512 UTF-8 bytes. Addresses and amounts are public |
| CLI | Wallet creation, signing, memo reading, verification and balance replay in English and Russian |

**Limits.** Blocks are stored locally. P2P, consensus and network finality are not implemented. The custom cryptography has not been independently audited. Use test coins only.

### First payment

1. Create two wallets. Password input is hidden. Use at least 14 characters. Existing files are never overwritten. PowerShell captures the first printed address in `$genesis`.

~~~powershell
$env:BLOOD_CHAIN_LANG = "en"
$genesis = blood-chain wallet new alice.wallet
blood-chain wallet new bob.wallet
$genesis
~~~

2. The genesis address identifies this local network and starts with 100 coins on every replay. Check the recipient, enter `yes` to sign, then enter an optional memo. Signing creates a transaction file. Replay applies it to the ledger.

~~~powershell
blood-chain wallet send alice.wallet bob.wallet.public.json 25 0 tx1.json --network $genesis
blood-chain wallet read bob.wallet tx1.json
blood-chain verify $genesis tx1.json
blood-chain replay $genesis tx1.json
~~~

3. Nonces start at zero per sender. Alice’s next nonce is 1. Bob’s first nonce is still 0. Send 7 coins back and replay both files in order.

~~~powershell
blood-chain wallet send bob.wallet alice.wallet.public.json 7 0 tx2.json --network $genesis
blood-chain replay $genesis tx1.json tx2.json
~~~

Expected balances are 67 for Alice and 33 for Bob. The CLI constructs one block per file. Verify checks the supplied history against the given genesis. It cannot determine which history other nodes accepted.

**Existing v2 wallet?** Keep the wallet file and password. Replace `wallet.exe public` with `blood-chain wallet public alice.wallet`. To retrieve an existing genesis address, substitute the correct wallet filename below.

~~~powershell
$genesis = (blood-chain wallet public alice.wallet | ConvertFrom-Json).address
~~~

Share only the `.wallet.public.json` card. Store the private `.wallet` file and its backup separately. There is no password recovery.

### Build and test

Tested with anomalyco/blood 0.0.28. Press **Ctrl+Shift+B** in VS Code to build the single executable, or run these commands from the project root.

~~~powershell
blood check
blood lint
blood test --release --offline
$env:BLOOD_CPU = "generic"
blood build --release -o blood-chain.exe
~~~

[Entry point](main.blood) · [Core](core/chain.blood) · [Transactions](core/transactions.blood) · [Wallet](wallet/cli.blood) · [Cryptography](crypto/) · [Tests](tests/)
