# yaIA64Emu - IA64Emu, эмулятор HP Integrity (Itanium 2) / HP Integrity (Itanium 2) emulator

*Русский текст - первым, English below.*

## Русский

### Что это

IA64Emu - системный эмулятор сервера HP Integrity с процессорами Intel
Itanium 2 для Linux x86-64 и Linux AArch64 (64-битный ARM), с транслятором
(JIT) на обоих. На нём без изменений загружается и работает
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
  образ - файл хоста; до 8 дисков (`disk.0`-`disk.7`; rx8640: 7);
* привод CD/DVD, читающий ISO-файлы (`disk.#.cdrom`);
* сетевой адаптер Broadcom BCM5704 с двумя портами (`EWA0:`, `EWB0:`,
  по умолчанию) или до четырёх Intel 82540EM (`EIA0:`-`EID0:`) на
  TAP-устройствах хоста, jumbo-кадры;
* последовательная консоль (`OPA0:`) на TCP или UNIX-сокете;
* USB (OHCI, EHCI, клавиатура, планшет);
* контрольные точки (checkpoint) состояния;
* VMScluster из узлов IA64Emu и AlphaEmu по LAN;
* транслятор гостевого кода (JIT), включён по умолчанию.

### Выпуски

| Версия | Дата | Архив |
|---|---|---|
| X.01-07 (1.7.0) | 03-DEC-2026 | `IA64Emu-X.01-07-x86_64.tar.gz`, `IA64Emu-X.01-07-aarch64.tar.gz` - четвёртый выпуск: сетевой адаптер Broadcom BCM5704 настоящей rx2660 (по умолчанию), на хостах AArch64 (сборка из исходников) проверены сеть, VMScluster, установка с DVD, сателлит (загрузка по сети), общий диск, rx8640 и до 32 процессоров |
| X.01-06 (1.6.0) | 28-NOV-2026 | `IA64Emu-X.01-06-x86_64.tar.gz`, `IA64Emu-X.01-06-aarch64.tar.gz` - третий выпуск: загрузка по сети, сателлит OpenVMS (с другого эмулятора или с MSCP-Hub), две rx8640 на одном системном диске, часы USB по ходу гостя (`usb.pace`) |
| X.01-05 (1.5.0) | 23-NOV-2026 | `IA64Emu-X.01-05-x86_64.tar.gz`, `IA64Emu-X.01-05-aarch64.tar.gz` - второй выпуск: хосты AArch64, установка с DVD, до 8 дисков, перезагрузка без выхода |
| X.01-00 (1.0.0) | 14-NOV-2026 | `IA64Emu-X.01-00.tar.gz` - первый выпуск (только x86-64) |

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
minisign -Vm IA64Emu-X.01-07-x86_64.tar.gz -P RWQl4NAqFsHKkNoHkS52WSZSk+2kb+e58DWYpoi/jVFa6TqOTAm3Ph14
```

Пример для хоста x86-64. Возьмите комплект для вашего хоста: `uname -m`
печатает `x86_64` или `aarch64` - это имя и подставьте.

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
* или Linux AArch64 (ARMv8, 64 бита), ядро 4.14 или новее, glibc 2.34 или
  новее; проверено на сервере ARM Neoverse-N1 с Oracle Linux 9 (glibc 2.34,
  2 ядра) и на хостах ARM Cortex-A72 (8 и 16 ядер, Ubuntu 20.04, сборка из
  исходников: самому комплекту нужна glibc 2.34), страницы 4 КиБ; другие
  процессоры ARM и страницы 16 и 64 КиБ не проверялись; на AArch64 проверено
  меньше, чем на x86-64: не проверялись 2-4 адаптера, сателлит на 82540EM и
  с MSCP-Hub, контрольная точка на 8 CPU, перезагрузка на 16 CPU, долгий
  нагрузочный тест (руководство, 1.6);
* память: память гостя, плюс память транслятора (руководство, 4.3.3 и 1.6:
  на AArch64 меньше), плюс около 200 МБ; по ядру хоста на каждый процессор
  гостя;
* для сети - TAP-устройство.

### Быстрый старт (от root)

```
uname -m                              # x86_64 или aarch64: имя комплекта ниже
sha256sum -c IA64Emu-X.01-07-x86_64.tar.gz.sha256
tar xzf IA64Emu-X.01-07-x86_64.tar.gz
cd IA64Emu-X.01-07-x86_64
sha256sum -c SHA256SUMS
./install.sh                          # в /opt/ia64emu
/opt/ia64emu/bin/yaia64emu /VERSION   # X.01-07
mkdir -p /srv/i64
cp /opt/ia64emu/samples/ia64emu.cfg /srv/i64/i64.cfg
vi /srv/i64/i64.cfg                   # disk.0 = ваш образ диска OpenVMS I64 V8.4
/opt/ia64emu/bin/yaia64emu /srv/i64/i64.cfg 2>/srv/i64/i64.log &
echo $! > /srv/i64/i64.pid
telnet 127.0.0.1 4031                 # консоль OPA0
```

Пример для хоста x86-64; на AArch64 пишите `aarch64` вместо `x86_64`
(каталог после распаковки - `IA64Emu-X.01-07-<arch>`).

Остановка: сначала остановите OpenVMS (`@SYS$SYSTEM:SHUTDOWN`), дождитесь
`SYSTEM SHUTDOWN COMPLETE` на консоли, потом (руководство, 3.6)
`kill -TERM $(cat /srv/i64/i64.pid); rm /srv/i64/i64.pid`.

Подробно - руководство пользователя (`doc/ia64emu_users_guide_ru.pdf`), глава 3;
что делать при каждом коде сообщения - главы 6 и 7.

### Чего в комплекте нет

OpenVMS, её носители и лицензии (PAK), прошивка HP и Intel. Нужен ваш
собственный образ системного диска с уже установленной OpenVMS I64 V8.4
либо ваш образ DVD (ISO) OpenVMS I64 V8.4: установка с него на пустой диск
работает (руководство, 5.1.2).

### Ограничения

* до 8 дисков (`disk.0`-`disk.7`; на rx8640 - 7); привод CD/DVD только
  читает ISO-файлы (записи CD нет), ленты нет;
* нет EFI shell и меню загрузки: прошивка сразу загружает диск (или
  грузится по сети, `boot.net`);
* перезагрузка OpenVMS не завершает эмулятор (`machine.reset`; с
  `machine.reset = exit` он завершается);
* только хосты x86-64 и AArch64; на AArch64 проверено меньше, чем на
  x86-64 (руководство, 1.6);
* адаптер по умолчанию - Broadcom BCM5704 (`EWA0:`, `EWB0:`); система,
  настроенная на 82540EM (`EIA0:`), с ним сети не найдёт: допишите
  `nic.model = e1000` или настройте сеть на `EWA0:`; 2-4 адаптера - только
  с `nic.model = e1000`; контрольная точка прежних выпусков загружается
  только с `nic.model = e1000` (руководство, «что нового»);
* на rx2660 установленная OpenVMS может не увидеть привод CD/DVD (нет
  `DKAn00`); тогда подключите ISO-образ как диск только для чтения
  (`disk.#.readonly = 1`; руководство, приложение A.1);
* при нескольких процессорах оставьте `usb.present = 0` (так в образце cfg;
  по умолчанию 1): в драйвере USB самой OpenVMS (SYS$USBDRIVER) есть гонка
  (руководство, глава 7).

### Сопутствующие проекты

| Проект | Что это | URL |
|---|---|---|
| AlphaEmu | эмулятор AlphaServer ES40 и GS80 для OpenVMS Alpha V8.3; узлы IA64Emu и AlphaEmu работают в одном VMScluster | https://github.com/SysMan-One/yaAlphaEmu |
| MSCP-Hub | MSCP-сервер дисков на Linux для узлов OpenVMS: диски кластера и загрузка сателлитов IA64Emu (BOOTP и TFTP) | https://github.com/SysMan-One/MSCP-Hub |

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
Itanium 2 processors, for Linux x86-64 and Linux AArch64 (64-bit ARM), with
the translator (JIT) on both. OpenVMS I64 V8.4 boots and runs on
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
  the image is a host file; up to 8 disks (`disk.0`-`disk.7`; rx8640: 7);
* a CD/DVD drive that reads ISO files (`disk.#.cdrom`);
* the dual-port Broadcom BCM5704 network adapter (`EWA0:`, `EWB0:`, the
  default) or up to four Intel 82540EM (`EIA0:`-`EID0:`) on host TAP
  devices, jumbo frames;
* a serial console (`OPA0:`) on a TCP or UNIX socket;
* USB (OHCI, EHCI, keyboard, tablet);
* checkpoints of the machine state;
* a VMScluster of IA64Emu and AlphaEmu nodes over the LAN;
* a guest code translator (JIT), on by default.

### Releases

| Version | Date | Archive |
|---|---|---|
| X.01-07 (1.7.0) | 03-DEC-2026 | `IA64Emu-X.01-07-x86_64.tar.gz`, `IA64Emu-X.01-07-aarch64.tar.gz` - the fourth release: the Broadcom BCM5704 network adapter of a real rx2660 (the default); on AArch64 hosts (a build from the sources) the network, a VMScluster, the DVD install, a satellite (network boot), a shared disk, the rx8640 and up to 32 processors tested |
| X.01-06 (1.6.0) | 28-NOV-2026 | `IA64Emu-X.01-06-x86_64.tar.gz`, `IA64Emu-X.01-06-aarch64.tar.gz` - the third release: network boot, an OpenVMS satellite (from another emulator or from MSCP-Hub), two rx8640 on one system disk, the USB clock following the guest (`usb.pace`) |
| X.01-05 (1.5.0) | 23-NOV-2026 | `IA64Emu-X.01-05-x86_64.tar.gz`, `IA64Emu-X.01-05-aarch64.tar.gz` - the second release: AArch64 hosts, install from a DVD, up to 8 disks, a reboot without leaving the emulator |
| X.01-00 (1.0.0) | 14-NOV-2026 | `IA64Emu-X.01-00.tar.gz` - the first release (x86-64 only) |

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
minisign -Vm IA64Emu-X.01-07-x86_64.tar.gz -P RWQl4NAqFsHKkNoHkS52WSZSk+2kb+e58DWYpoi/jVFa6TqOTAm3Ph14
```

The example is for an x86-64 host. Take the kit for your host: `uname -m`
prints `x86_64` or `aarch64` - use that name.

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
* or Linux AArch64 (ARMv8, 64-bit), kernel 4.14 or later, glibc 2.34 or
  later; tested on an ARM Neoverse-N1 server with Oracle Linux 9 (glibc
  2.34, 2 cores) and on ARM Cortex-A72 hosts (8 and 16 cores, Ubuntu 20.04,
  a build from the sources: the kit itself needs glibc 2.34), 4 KiB pages;
  other ARM processors and 16 KiB or 64 KiB pages were not tested; on
  AArch64 fewer tests were run than on x86-64: 2 to 4 adapters, a satellite
  on the 82540EM or of MSCP-Hub, a checkpoint on 8 CPUs, a reboot on 16 CPUs
  and the long load test were not run (Guide, 1.6);
* memory: the guest memory, plus the translator's memory (Guide, 4.3.3 and
  1.6: less on AArch64), plus about 200 MB; one host core for each guest
  processor;
* a TAP device for the network.

### Quick start (as root)

```
uname -m                              # x86_64 or aarch64: the kit name below
sha256sum -c IA64Emu-X.01-07-x86_64.tar.gz.sha256
tar xzf IA64Emu-X.01-07-x86_64.tar.gz
cd IA64Emu-X.01-07-x86_64
sha256sum -c SHA256SUMS
./install.sh                          # into /opt/ia64emu
/opt/ia64emu/bin/yaia64emu /VERSION   # X.01-07
mkdir -p /srv/i64
cp /opt/ia64emu/samples/ia64emu.cfg /srv/i64/i64.cfg
vi /srv/i64/i64.cfg                   # disk.0 = your OpenVMS I64 V8.4 disk image
/opt/ia64emu/bin/yaia64emu /srv/i64/i64.cfg 2>/srv/i64/i64.log &
echo $! > /srv/i64/i64.pid
telnet 127.0.0.1 4031                 # the console, OPA0
```

The example is for an x86-64 host; on AArch64 write `aarch64` in place of
`x86_64` (the unpacked directory is `IA64Emu-X.01-07-<arch>`).

To stop: shut OpenVMS down first (`@SYS$SYSTEM:SHUTDOWN`), wait for
`SYSTEM SHUTDOWN COMPLETE` on the console, then (Guide, 3.6)
`kill -TERM $(cat /srv/i64/i64.pid); rm /srv/i64/i64.pid`.

More: the User's Guide (`doc/ia64emu_users_guide.pdf`), chapter 3; what
to do for each message code - chapters 6 and 7.

### What the kit does not contain

OpenVMS, its media and licences (PAKs), HP or Intel firmware. You need your
own system disk image with OpenVMS I64 V8.4 already installed, or your own
OpenVMS I64 V8.4 DVD ISO image: installing from it onto an empty disk works
(Guide, 5.1.2).

### Limits

* up to 8 disks (`disk.0`-`disk.7`; on the rx8640, 7); the CD/DVD drive only
  reads ISO files (no CD writing), no tape;
* no EFI shell and no boot menu: the firmware boots the disk (or the network,
  `boot.net`) at once;
* a reboot of OpenVMS does not end the emulator (`machine.reset`; with
  `machine.reset = exit` it ends);
* x86-64 and AArch64 hosts only; on AArch64 fewer tests were run than on
  x86-64 (Guide, 1.6);
* the default adapter is the Broadcom BCM5704 (`EWA0:`, `EWB0:`); a system
  set up for the 82540EM (`EIA0:`) finds no network with it: add
  `nic.model = e1000` or set the network up on `EWA0:`; 2 to 4 adapters only
  with `nic.model = e1000`; a checkpoint of an older release loads only with
  `nic.model = e1000` (Guide, What Is New);
* on the rx2660 an installed OpenVMS may not see the CD/DVD drive (no
  `DKAn00`); then attach the ISO image as a read-only disk
  (`disk.#.readonly = 1`; Guide, Appendix A.1);
* with more than one CPU keep `usb.present = 0` (the sample cfg sets it; the
  built-in default is 1): OpenVMS's own USB driver (SYS$USBDRIVER) has a race
  (Guide, chapter 7).

### Related projects

| Project | What it is | URL |
|---|---|---|
| AlphaEmu | an AlphaServer ES40 and GS80 emulator for OpenVMS Alpha V8.3; IA64Emu and AlphaEmu nodes work in one VMScluster | https://github.com/SysMan-One/yaAlphaEmu |
| MSCP-Hub | an MSCP disk server on Linux for OpenVMS nodes: the cluster's disks and the boot of IA64Emu satellites (BOOTP and TFTP) | https://github.com/SysMan-One/MSCP-Hub |

### Licence and trademarks

The licence agreement is [EULA.txt](EULA.txt) (also in the archive); third-party
components and trademarks are in [NOTICES.txt](NOTICES.txt). Not affiliated
with HPE, VMS Software or Intel.

### Bugs and questions

GitHub Issues or a letter to zator@yandex.ru: the version (`yaia64emu
/VERSION`), the configuration file, the emulator's log (stderr). To support
the project - [SUPPORT.md](SUPPORT.md).
