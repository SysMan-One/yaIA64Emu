# yaIA64Emu - IA64Emu, эмулятор HP Integrity (Itanium 2) / HP Integrity (Itanium 2) emulator

*Русский текст - первым, English below.*

## Русский

### Что это

IA64Emu - системный эмулятор сервера HP Integrity с процессорами Intel
Itanium 2 для Linux x86-64. На нём без изменений загружается и работает
OpenVMS I64 V8.4. Прошивка (EFI, SAL, PAL, FPSWA) - собственная, написана
на C; прошивка HP или Intel не нужна и не поставляется. Программа
называется `yaia64emu`. Автор: Ruslan R. Laishev (StarLet Squad).

Это репозиторий только с готовыми двоичными комплектами; исходных текстов
здесь нет. Freeware для некоммерческого использования; компания может
ознакомиться с эмулятором в течение 90 дней, дальше для коммерческого
использования нужна коммерческая лицензия (EULA.txt, раздел 2.1;
zator@yandex.ru).

Что моделируется:

* машины rx2660 (по умолчанию) и rx8640 (1-4 ячейки, `machine.cells`);
* от 1 до 32 процессоров Itanium 2: 9040 (Montecito), 9140M/N и 9150M/N
  (Montvale), с потоками (`machine.threads=on`);
* системный диск на LSI SAS1068 (rx2660) или LSI 53C1030 SCSI (rx8640),
  образ - файл хоста;
* до четырёх сетевых адаптеров Intel 82540EM (`EIA0:`-`EID0:`) на
  TAP-устройствах хоста, jumbo-кадры;
* последовательная консоль (`OPA0:`) на TCP или UNIX-сокете;
* USB (OHCI, EHCI, клавиатура, планшет);
* контрольные точки (checkpoint) состояния;
* VMScluster из узлов IA64Emu и AlphaEmu по LAN;
* транслятор гостевого кода (JIT), включён по умолчанию.

### Выпуски

| Версия | Дата | Архив |
|---|---|---|
| X.01-00 (1.0.0) | 14-NOV-2026 | `IA64Emu-X.01-00.tar.gz` - первый выпуск |

Архивы, их контрольные суммы `.sha256` и подписи `.minisig` - на странице Releases
(GitHub) и в Packages (GitLab).

### Проверка подписи

Архивы подписаны ключом [minisign](https://jedisct1.github.io/minisign/) - тем же,
что и комплекты AlphaEmu. Контрольная сумма ловит только порчу при скачивании,
подпись - ещё и подмену. Открытый ключ (он же в файле `minisign.pub`):

```
RWQl4NAqFsHKkNoHkS52WSZSk+2kb+e58DWYpoi/jVFa6TqOTAm3Ph14
```

```
minisign -Vm IA64Emu-X.01-00.tar.gz -P RWQl4NAqFsHKkNoHkS52WSZSk+2kb+e58DWYpoi/jVFa6TqOTAm3Ph14
```

Должно быть `Signature and comment signature verified`. Если нет - не
запускайте архив и напишите нам.

В архиве: `bin/yaia64emu` (эмулятор), `doc/` (руководство пользователя на
английском и русском, PDF и Markdown), `samples/ia64emu.cfg` (образец файла
параметров), `samples/nvimport.py`, `install.sh`, `README.txt`, `EULA.txt`,
`NOTICES.txt`, `LICENSE-Apache-2.0.txt` (только для `samples/` и libstarlet -
EULA 3.2, NOTICES.txt), `SHA256SUMS`.

### Требования к хосту

* Linux x86-64, ядро 4.14 или новее, glibc 2.34 или новее (Debian 12,
  Debian 13, Ubuntu 22.04 и новее);
* память: память гостя, плюс память транслятора (руководство, 4.3.3),
  плюс около 200 МБ; по ядру хоста на каждый процессор гостя;
* для сети - TAP-устройство.

### Быстрый старт (от root)

```
sha256sum -c IA64Emu-X.01-00.tar.gz.sha256
tar xzf IA64Emu-X.01-00.tar.gz
cd IA64Emu-X.01-00
sha256sum -c SHA256SUMS
./install.sh                          # в /opt/ia64emu
/opt/ia64emu/bin/yaia64emu /VERSION
mkdir -p /srv/i64
cp /opt/ia64emu/samples/ia64emu.cfg /srv/i64/i64.cfg
vi /srv/i64/i64.cfg                   # disk.0 = ваш образ диска OpenVMS I64 V8.4
/opt/ia64emu/bin/yaia64emu /srv/i64/i64.cfg 2>/srv/i64/i64.log &
echo $! > /srv/i64/i64.pid
telnet 127.0.0.1 4031                 # консоль OPA0
```

Остановка: сначала остановите OpenVMS (`@SYS$SYSTEM:SHUTDOWN`), дождитесь
`SYSTEM SHUTDOWN COMPLETE` на консоли, потом (руководство, 3.6)
`kill -TERM $(cat /srv/i64/i64.pid); rm /srv/i64/i64.pid`.

Подробно - руководство пользователя (`doc/ia64emu_users_guide_ru.pdf`), глава 3;
что делать при каждом коде сообщения - главы 6 и 7.

### Чего в комплекте нет

OpenVMS, её носители и лицензии (PAK), прошивка HP и Intel. Нужен ваш
собственный образ системного диска с уже установленной OpenVMS I64 V8.4:
установки с CD/DVD в эмуляторе нет.

### Ограничения

* один диск (`disk.0`), нет CD, ленты и второго диска;
* нет EFI shell и меню загрузки: прошивка сразу загружает диск;
* перезагрузка OpenVMS завершает эмулятор - запустите его снова;
* при нескольких процессорах оставьте `usb.present = 0` (так в образце cfg;
  по умолчанию 1): в драйвере USB самой OpenVMS (SYS$USBDRIVER) есть гонка
  (руководство, глава 7).

### Лицензия и товарные знаки

Лицензионное соглашение - [EULA.txt](EULA.txt) (оно же в архиве), компоненты
сторонних авторов и товарные знаки - [NOTICES.txt](NOTICES.txt). Проект не
связан с HPE, VMS Software или Intel.

### Ошибки и вопросы

Issues на GitHub или письмо на zator@yandex.ru: версия (`yaia64emu
/VERSION`), файл параметров, журнал эмулятора (stderr). Поддержать
проект - [SUPPORT.md](SUPPORT.md).

---

## English

### What it is

IA64Emu is a full-system emulator of an HP Integrity server with Intel
Itanium 2 processors, for Linux x86-64. OpenVMS I64 V8.4 boots and runs on
it unchanged. The firmware (EFI, SAL, PAL, FPSWA) is its own, written in C;
no HP or Intel firmware is needed or shipped. The program is called
`yaia64emu`. Author: Ruslan R. Laishev (StarLet Squad).

This repository holds only ready binary kits; there are no sources here.
Freeware for non-commercial use; a business may evaluate it for 90 days,
then commercial use needs a commercial licence (EULA.txt, section 2.1;
zator@yandex.ru).

What it emulates:

* the rx2660 (default) and rx8640 (1-4 cells, `machine.cells`) machines;
* 1 to 32 Itanium 2 processors: 9040 (Montecito), 9140M/N and 9150M/N
  (Montvale), with threads (`machine.threads=on`);
* a system disk on an LSI SAS1068 (rx2660) or LSI 53C1030 SCSI (rx8640),
  the image is a host file;
* up to four Intel 82540EM network adapters (`EIA0:`-`EID0:`) on host TAP
  devices, jumbo frames;
* a serial console (`OPA0:`) on a TCP or UNIX socket;
* USB (OHCI, EHCI, keyboard, tablet);
* checkpoints of the machine state;
* a VMScluster of IA64Emu and AlphaEmu nodes over the LAN;
* a guest code translator (JIT), on by default.

### Releases

| Version | Date | Archive |
|---|---|---|
| X.01-00 (1.0.0) | 14-NOV-2026 | `IA64Emu-X.01-00.tar.gz` - the first release |

The archives, their `.sha256` checksums and `.minisig` signatures are on the
Releases page (GitHub) and in Packages (GitLab).

### Checking the signature

The archives are signed with a [minisign](https://jedisct1.github.io/minisign/) key -
the same one as the AlphaEmu kits. A checksum catches only a damaged download;
a signature also catches a replaced one. The public key (also in `minisign.pub`):

```
RWQl4NAqFsHKkNoHkS52WSZSk+2kb+e58DWYpoi/jVFa6TqOTAm3Ph14
```

```
minisign -Vm IA64Emu-X.01-00.tar.gz -P RWQl4NAqFsHKkNoHkS52WSZSk+2kb+e58DWYpoi/jVFa6TqOTAm3Ph14
```

It must say `Signature and comment signature verified`. If it does not, do
not run the archive and write to us.

In the archive: `bin/yaia64emu` (the emulator), `doc/` (the User's Guide in
English and Russian, PDF and Markdown), `samples/ia64emu.cfg` (a sample
configuration file), `samples/nvimport.py`, `install.sh`, `README.txt`,
`EULA.txt`, `NOTICES.txt`, `LICENSE-Apache-2.0.txt` (for `samples/` and
libstarlet only - EULA 3.2, NOTICES.txt), `SHA256SUMS`.

### Host requirements

* Linux x86-64, kernel 4.14 or later, glibc 2.34 or later (Debian 12,
  Debian 13, Ubuntu 22.04 and later);
* memory: the guest memory, plus the translator's memory (Guide, 4.3.3),
  plus about 200 MB; one host core for each guest processor;
* a TAP device for the network.

### Quick start (as root)

```
sha256sum -c IA64Emu-X.01-00.tar.gz.sha256
tar xzf IA64Emu-X.01-00.tar.gz
cd IA64Emu-X.01-00
sha256sum -c SHA256SUMS
./install.sh                          # into /opt/ia64emu
/opt/ia64emu/bin/yaia64emu /VERSION
mkdir -p /srv/i64
cp /opt/ia64emu/samples/ia64emu.cfg /srv/i64/i64.cfg
vi /srv/i64/i64.cfg                   # disk.0 = your OpenVMS I64 V8.4 disk image
/opt/ia64emu/bin/yaia64emu /srv/i64/i64.cfg 2>/srv/i64/i64.log &
echo $! > /srv/i64/i64.pid
telnet 127.0.0.1 4031                 # the console, OPA0
```

To stop: shut OpenVMS down first (`@SYS$SYSTEM:SHUTDOWN`), wait for
`SYSTEM SHUTDOWN COMPLETE` on the console, then (Guide, 3.6)
`kill -TERM $(cat /srv/i64/i64.pid); rm /srv/i64/i64.pid`.

More: the User's Guide (`doc/ia64emu_users_guide.pdf`), chapter 3; what
to do for each message code - chapters 6 and 7.

### What the kit does not contain

OpenVMS, its media and licences (PAKs), HP or Intel firmware. You need your
own system disk image with OpenVMS I64 V8.4 already installed: the emulator
cannot install from a CD or DVD.

### Limits

* one disk (`disk.0`); no CD, tape or second disk;
* no EFI shell and no boot menu: the firmware boots the disk at once;
* a reboot of OpenVMS ends the emulator - start it again;
* with more than one CPU keep `usb.present = 0` (the sample cfg sets it; the
  built-in default is 1): OpenVMS's own USB driver (SYS$USBDRIVER) has a race
  (Guide, chapter 7).

### Licence and trademarks

The licence agreement is [EULA.txt](EULA.txt) (also in the archive); third-party
components and trademarks are in [NOTICES.txt](NOTICES.txt). Not affiliated
with HPE, VMS Software or Intel.

### Bugs and questions

GitHub Issues or a letter to zator@yandex.ru: the version (`yaia64emu
/VERSION`), the configuration file, the emulator's log (stderr). To support
the project - [SUPPORT.md](SUPPORT.md).
