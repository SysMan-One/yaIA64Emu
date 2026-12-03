# Поддержать IA64Emu / Support IA64Emu

*Русский текст — первым, English below.*

---

## Русский

IA64Emu (программа `yaia64emu`) — эмулятор, бесплатный для некоммерческого использования (freeware), сервера HP Integrity (Itanium 2). Его пишет
один человек в свободное время. Полноценного эмулятора системы Itanium в
открытом доступе почти нет, а настоящие машины стареют и ломаются.

OpenVMS I64 V8.4 на нём уже загружается без изменений: модели rx2660 и
rx8640, до 32 CPU, сеть, VMScluster вместе с AlphaEmu, контрольные точки,
JIT, загрузка по сети и сателлиты OpenVMS. Четвёртый выпуск, X.01-07 (для x86-64
и AArch64), уже доступен; ваша помощь ускорит следующие.

### На что пойдут деньги

Планы, без сроков и обещаний:

- **Хосты AArch64.** Проверить на ARM 2-4 адаптера, сателлит на 82540EM и с
  MSCP-Hub, контрольную точку на 8 CPU, перезагрузку на 16 CPU, долгий
  нагрузочный тест; другие процессоры ARM и страницы 16 и 64 КиБ. (Сеть,
  VMScluster, установка с ISO, сателлит (загрузка по сети), общий диск,
  rx8640 и до 32 процессоров гостя проверены на ARM Cortex-A72, сборкой из
  исходников, для четвёртого выпуска.)
- **Скорость.** Более быстрый генератор JIT: цель - гость не медленнее
  OpenVMS Alpha на AlphaEmu (на x86-64 сейчас около 100 с против 97 с на тесте DCL).
- **Больше машин.** Старшие модели Integrity, новые модели Itanium.
- **Проверки.** Длительные (soak) тесты, разные версии OpenVMS I64.
- **Железо для стенда.** Машины и диски для тестов.

### Как поддержать

| Способ | Куда |
|---|---|
| USDT, USDC, BNB — сеть **BNB Smart Chain (BEP-20)** | `0x0f73bDeDF7d7699Ec235FCEc2466C8F0bb0e3016` |

Отправляйте **только в сети BNB Smart Chain (BEP-20)**. Перевод в другой
сети (TRON, Bitcoin и т.д.) на этот адрес может пропасть.

Любая сумма помогает. Пожертвование — это подарок на развитие проекта: оно
не даёт коммерческой лицензии.

Деньги — не единственный способ помочь:

- **Сообщите об ошибке** или о том, что у вас заработало: письмо на
  zator@yandex.ru.
- **Расскажите об эмуляторе** тем, у кого ещё работают Itanium-серверы.
- **Помогите с тестами** на своей OpenVMS I64.

### Компаниям

У вас OpenVMS на стареющем Integrity и нужна замена железу, доработка под
ваши задачи или поддержка с гарантированным сроком ответа? Напишите на
zator@yandex.ru. Обсудим условия.

### Лицензия

Как и AlphaEmu, IA64Emu выходит двоичными комплектами: freeware для
некоммерческого использования по лицензионному соглашению (EULA). Компания
может ознакомиться с IA64Emu в течение 90 дней (EULA.txt, раздел 2.1), дальше
для коммерческого использования нужна коммерческая лицензия. Исходные тексты не распространяются.

### Важно

OpenVMS, её носители и лицензии (PAK) к эмулятору не прилагаются. Их
нужно получить у владельца прав. Прошивка HP эмулятору не нужна: EFI, SAL,
PAL и FPSWA в нём свои.

---

## English

IA64Emu (the program `yaia64emu`) is a freeware emulator (free for non-commercial use) of an HP Integrity server (Itanium 2). One
person writes it in their spare time. There is almost no full-system Itanium
emulator in the open, and real machines are getting old and break down.

OpenVMS I64 V8.4 already boots on it with no changes: the rx2660 and rx8640
models, up to 32 CPUs, network, VMScluster together with AlphaEmu,
checkpoints, JIT, network boot and OpenVMS satellites. The fourth release,
X.01-07 (for x86-64 and AArch64), is out; your help makes the next ones come
sooner.

### What the money is for

Plans, no dates or promises:

- **AArch64 hosts.** Test 2 to 4 adapters, a satellite on the 82540EM or of
  MSCP-Hub, a checkpoint on 8 CPUs, a reboot on 16 CPUs and the long load
  test on ARM; other ARM processors, 16 KiB and 64 KiB pages. (The network,
  a VMScluster, the ISO install, a satellite (network boot), a shared disk,
  the rx8640 and up to 32 guest processors were tested on ARM Cortex-A72,
  with a build from the sources, for the fourth release.)
- **Speed.** A faster JIT code generator. Aim: the guest at least as fast as
  OpenVMS Alpha on AlphaEmu (on x86-64 now about 100 s against 97 s on a DCL benchmark).
- **More machines.** Larger Integrity models, newer Itanium models.
- **Testing.** Long soak tests, different OpenVMS I64 versions.
- **Test hardware.** Machines and disks for the test bench.

### How to help

| Way | Where |
|---|---|
| USDT, USDC, BNB — **BNB Smart Chain (BEP-20)** network | `0x0f73bDeDF7d7699Ec235FCEc2466C8F0bb0e3016` |

Send **only on the BNB Smart Chain (BEP-20)** network. A transfer on another
network (TRON, Bitcoin, etc.) to this address may be lost.

Any amount helps. A donation is a gift to the project: it gives no
commercial licence.

Money is not the only way to help:

- **Report a bug**, or tell us what works for you: write to
  zator@yandex.ru.
- **Tell people** who still run Itanium servers.
- **Help with testing** on your own OpenVMS I64.

### For companies

Do you run OpenVMS on an old Integrity and need to replace the hardware,
need changes for your own tasks, or support with a fixed response time?
Write to zator@yandex.ru. We can discuss terms.

### License

Like AlphaEmu, IA64Emu is released as binary kits: freeware for
non-commercial use under an End User License Agreement (EULA). A business
may evaluate IA64Emu for at most 90 days (EULA.txt, section 2.1); after that,
commercial use needs a commercial licence. Sources are not distributed.

### Please note

OpenVMS, its media and its licenses (PAKs) do not come with the emulator.
You must get them from the rights holder. The emulator does not need the HP
firmware: it has its own EFI, SAL, PAL and FPSWA.
