# Blood Chain 0.5.2

[Русский](#ru) · [English](#en)

<a id="ru"></a>
## Русский

**Статус — в разработке.** Blood Chain объединяет локальный блокчейн и кошелёк в одном приложении для Windows x64, Linux x64/ARM64 и macOS ARM64.

### Установка в Windows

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

### Локальный узел · 0.5.2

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

**Данные.** Каталог по умолчанию зависит от платформы. На Windows это `%LOCALAPPDATA%\BloodChain\node`, на Linux — `$XDG_DATA_HOME/blood-chain` или `~/.local/share/blood-chain`, на macOS — `~/Library/Application Support/BloodChain`. Переопредели каталог через `BLOOD_CHAIN_HOME`. Останови старую версию перед первым запуском новой. `start` проверяет и переносит старый `chain.json`, если он есть. После переноса блоки находятся в `blocks/`, индекс транзакций в `transactions/`, а `head.json` фиксирует последнюю подтверждённую запись. Старый файл сохраняется. Используй 0.5.2 для дальнейшей записи в этот каталог.

`block` и `tx` читают нужный блок напрямую. `balance` и запуск узла воспроизводят цепочку с проверкой подписей. Для резервной копии останови узел и сохрани новый каталог целиком. Храни зашифрованные кошельки и пароль отдельно. `demo`, `verify` и `replay` работают без записи в хранилище.

### Реестр монет и Merkle-доказательства

Каждый действующий объект содержит `id`, адрес `owner`, `version` и `amount`. Перевод по-прежнему подписывается от счёта. Узел выбирает монеты отправителя по возрастанию ID. Полностью израсходованные монеты покидают активный реестр. У монеты с остатком сохраняется ID и повышается версия. Получатель получает новый объект. На счёте без монет список пуст.

~~~powershell
blood-chain objects <адрес>
blood-chain object <id>
blood-chain merkle
blood-chain proof <id>
blood-chain verify-proof proof.json <корень>
~~~

Для сохранения доказательства запиши JSON из `proof` в UTF-8. В PowerShell 7 можно выполнить `blood-chain proof $id | Set-Content -Encoding utf8 proof.json`. Для проверки возьми ожидаемый корень из доверенного источника. Корень привязан к показанной высоте и хешу в выводе программы. Корень из merkle-at для новых блоков входит в хеш блока. Устаревший корень из merkle сохраняется для совместимости.

Файл `objects.sqlite` хранит активные монеты и индекс владельцев. Он синхронизируется с подтверждёнными блоками. Если индекс отстаёт, команды объектов сообщают об этом. Останови узел и запусти `blood-chain objects-rebuild`, чтобы проверить историю и пересобрать реестр. Блоки остаются источником данных. Старые кошельки и подписанные файлы совместимы.

### Корни блоков, пакетный импорт и режимы хранения

Узел записывает новые блоки с корнем состояния и отдельным корнем объектов. Оба входят в хеш блока. Проверка повторно вычисляет корни по результату исполнения и отклоняет расхождение. Старые блоки и Genesis читаются в прежнем формате. После первого блока с корнями продолжение в старом формате отклоняется. Для обратного перехода нужна резервная копия, сделанная до обновления.

~~~powershell
blood-chain start --once --batch 32 tx1.json tx2.json
blood-chain block 1
blood-chain merkle-at 1
blood-chain mode
blood-chain mode full 256
blood-chain mode archive
~~~

Пакетный импорт группирует до 64 переводов на блок. Явный список публикуется целиком после проверки всех входов. Запусти его при остановленном писателе. Архивный режим по умолчанию хранит все исторические корни. В обычном режиме `mode full KEEP` остаются последние KEEP высот доказательств, с текущей высотой включительно. Удаляются корни вне этого окна и больше не достижимые узлы дерева. Файлы блоков сохраняются. Возврат в архивный режим восстанавливает доказательства воспроизведением блоков. Режим хранится в `retention.json`. Освобождённые страницы SQLite могут использоваться повторно, физический размер файла сразу уменьшаться не обязан.

### Бинарный обмен и локальный транспорт

~~~powershell
blood-chain export-blocks 1 4 batch.bcb
blood-chain import-blocks batch.bcb
blood-chain serve-blocks 17771 1 4
blood-chain pull-blocks 17771
~~~

Экспорт в файл с расширением `.json` сохраняет старый формат. Остальные имена дают бинарный пакет BCB1 с полями фиксированной формы и байтовым представлением данных ключей и подписей. Импорт распознаёт оба формата. Пакет ограничен 32 блоками и 8 МиБ. Для TCP есть экспериментальные команды для пары процессов на одном компьютере. Сервер слушает только `127.0.0.1`, отправляет один пакет и завершает работу. Для получателя укажи отдельный `BLOOD_CHAIN_HOME` и инициализируй тот же Genesis. Импорт проверяет подписи, выполнение, родителя и корни. Обнаружение узлов, публичный P2P и консенсус не реализованы.

### Нагрузка на ядро

~~~powershell
blood-chain bench 10000 64
blood-chain bench 100000 64
blood-chain bench 1000000 64
~~~

Команда создаёт временные ключи и измеряет отдельно подписание и исполнение реальных переводов в памяти. Она не читает пользовательские кошельки и не записывает в рабочий узел. Это замер ядра без SQLite, файловой записи и сети. Полученные скорости нельзя считать сетевым TPS.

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

### Linux и macOS

Используй Blood 0.0.28. Собери приложение в корне репозитория и установи его в пользовательский каталог для команд.

~~~sh
blood pkg fetch
BLOOD_CPU=generic blood build --release --offline -o blood-chain
mkdir -p "$HOME/.local/bin"
install -m 755 blood-chain "$HOME/.local/bin/blood-chain"
export PATH="$HOME/.local/bin:$PATH"
blood-chain --version
~~~

Добавь команду export в настройки оболочки, если каталог ещё не в PATH.

### Сборка и тесты

Проверено на anomalyco/blood 0.0.28. В VS Code **Ctrl+Shift+B** собирает один файл. Из PowerShell в корне проекта:

~~~powershell
blood pkg fetch
blood check
blood lint
blood test --release --offline
$env:BLOOD_CPU = "generic"
blood build --release -o blood-chain.exe
~~~

[Точка входа](main.blood) · [Ядро](protocol/blocks.blood) · [Транзакции](protocol/transactions.blood) · [Кошелёк](wallet/cli.blood) · [Криптография](crypto/) · [Тесты](tests/)

---

<a id="en"></a>
## English

**Status — in development.** Blood Chain combines a local blockchain and wallet in one application for Windows x64, Linux x64/ARM64 and macOS ARM64.

### Windows installation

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

### Local node · 0.5.2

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

**Storage.** Defaults are `%LOCALAPPDATA%\BloodChain\node` on Windows, `$XDG_DATA_HOME/blood-chain` or `~/.local/share/blood-chain` on Linux, and `~/Library/Application Support/BloodChain` on macOS. Set `BLOOD_CHAIN_HOME` to choose another folder. Stop the old version before upgrading. The first `start` validates and migrates an existing `chain.json`. Blocks are stored in `blocks/`, transaction lookups in `transactions/`, and `head.json` records the committed tip. The old file is preserved. Use 0.5.2 for subsequent writes to that data directory.

`block` and `tx` read the selected block directly. `balance` and startup replay history and verify signatures. Stop the node and copy the whole new directory to back it up. Keep encrypted wallets and passwords separately. `demo`, `verify` and `replay` do not write to the node store.

### Coin registry and Merkle proofs

Each live coin has an `id`, an `owner` address, a `version` and an `amount`. Existing signed payments continue to debit an account. The registry spends the sender's coins in ascending ID order. Fully spent coins leave the live set. Partial spends preserve the coin ID and increment its version. The recipient gets a new coin. An empty account has no live coins.

~~~sh
blood-chain objects <address>
blood-chain object <id>
blood-chain merkle
blood-chain proof <id>
blood-chain verify-proof proof.json <root>
~~~

Save the output of `proof` as UTF-8 JSON. Use a trusted expected root for verification. The CLI reports a root for the displayed height and block hash. New blocks commit to the root reported by merkle-at. The older merkle command retains its previous format.

`objects.sqlite` stores live coins and an owner index. It catches up with the committed block history. Object commands report a stale index. With the node stopped, run `blood-chain objects-rebuild` to validate the history and reconstruct the registry. Blocks remain the source of truth. Existing wallets and signed payment files are compatible.

### Block roots, batched import and retention modes

New blocks commit to both the state root and the object root. The node re-executes payments and checks the roots before accepting a block. Genesis and older blocks retain their earlier format. After the first committed-root block, legacy blocks cannot extend it. Keep a pre-upgrade backup if rollback is required.

~~~sh
blood-chain start --once --batch 32 tx1.json tx2.json
blood-chain block 1
blood-chain merkle-at 1
blood-chain mode
blood-chain mode full 256
blood-chain mode archive
~~~

Batched import accepts at most 64 payments per block and publishes the explicit list only after validation. Run it with the writer stopped. The default archive mode keeps historical roots. Full mode retains the most recent KEEP proof heights, including the tip. It drops expired roots and unreachable tree nodes. Block files remain available. Returning to archive mode rebuilds proofs from the block log. The setting is stored in `retention.json`. SQLite can reuse freed pages without immediately reducing file size.

### Binary exchange and local transport

~~~sh
blood-chain export-blocks 1 4 batch.bcb
blood-chain import-blocks batch.bcb
blood-chain serve-blocks 17771 1 4
blood-chain pull-blocks 17771
~~~

An export ending in `.json` uses the old format. Other filenames use BCB1, with packed keys and signatures. Import detects either format. Batches are limited to 32 blocks and 8 MiB. The experimental TCP server listens only on `127.0.0.1` and sends one batch before exiting. Use a separate `BLOOD_CHAIN_HOME` for the receiving process and initialize it with the same genesis. Import checks signatures, execution, parent links and roots. Peer discovery, public P2P and consensus remain future work.

### Execution benchmark

~~~sh
blood-chain bench 10000 64
blood-chain bench 100000 64
blood-chain bench 1000000 64
~~~

The benchmark signs and executes real transfers with temporary keys in memory and reports both timings. It does not use wallets or node data. It excludes SQLite, filesystem writes and network transport.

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

### Linux and macOS

Use Blood 0.0.28. Build from the repository root and install the binary in your user command directory.

~~~sh
blood pkg fetch
BLOOD_CPU=generic blood build --release --offline -o blood-chain
mkdir -p "$HOME/.local/bin"
install -m 755 blood-chain "$HOME/.local/bin/blood-chain"
export PATH="$HOME/.local/bin:$PATH"
blood-chain --version
~~~

Add the export to your shell configuration if the directory is missing from PATH.

### Build and test

Tested with anomalyco/blood 0.0.28. Press **Ctrl+Shift+B** in VS Code to build the single executable, or run these commands from the project root.

~~~powershell
blood pkg fetch
blood check
blood lint
blood test --release --offline
$env:BLOOD_CPU = "generic"
blood build --release -o blood-chain.exe
~~~

[Entry point](main.blood) · [Core](protocol/blocks.blood) · [Transactions](protocol/transactions.blood) · [Wallet](wallet/cli.blood) · [Cryptography](crypto/) · [Tests](tests/)







