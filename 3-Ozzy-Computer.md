## Ozzy Computer

The **Ozzy** is a computer built on the OZ-3: a processor with its cores, memory banks, and ports, and a console of a [screen, a keyboard, and a teletype](3.1-ozzy-devices). It is the hardware, as the Osborne 1 was. The operating system it runs will have a name of its own, as the Osborne ran CP/M.

Ozzys aren't all alike. A config file says how fast an Ozzy is, how many cores and how much memory it has, and which devices it has and how they are wired. Programs find out what they are running on from the **machine table**, which the Ozzy puts in memory at power on.

Values are written as the default instruction set writes them, with `h` for hexadecimal, apart from the config file, which writes them as its own format does.

### The config file

An Ozzy is described by a `.ozzy` file. Everything has a default, so an empty file is the default Ozzy: 1 MHz, one core, 32 ports, one bank with 56 Kiw of RAM, a screen, and a keyboard.

```
// hello.ozzy
clock_hz: 1000000,  // 1 Hz to 100 MHz
cores: 4,           // 1 to 8
ports: 32,          // 16 to 256
banks: [
  { ram: 0x7FFE },  // Bank 0: pages 1 to 14 (page 0 is always the boot ROM)
  { ram: 0xFFFF }   // Bank 1: every page
],
devices: [
  { type: "screen", bank: 0, page: 15, interrupt: 6, columns: 80, rows: 24 },
  { type: "keyboard", port: 1, interrupt: 1, interrupt_cores: 0 }
]
```

The format is like JSON, without the braces around the whole file: keys needn't be quoted, strings may be in single or double quotes, `//` and `/* */` comments are allowed, and numbers may be hexadecimal (`0x7FFE`). As in JSON, entries are separated by commas, including the file's own, and there is no comma after the last one.

| Key        | Default   | What                                                       |
| ---------- | --------- | ---------------------------------------------------------- |
| `clock_hz` | 1000000   | The clock rate, in Hz: 1 to 100,000,000                    |
| `cores`    | 1         | The cores: 1 to 8                                          |
| `ports`    | 32        | The ports: 16 to 256. Ports 0 to 15 are for devices.       |
| `banks`    | one bank  | The memory banks, 1 to 16 of them (see below)              |
| `devices`  | see below | The devices, each a map with a `type` and its own settings |

#### Banks

`banks` is a list of the Ozzy's banks, from bank 0. Each is a map with one key, `ram`: its RAM pages, as a mask with bit `n` for page `n`, as the read and write masks state pages (see [Specifications](2-specifications#overview)). In hexadecimal, each digit is four pages. A bank with no `ram` has none. The default is one bank, `{ ram: 0x7FFE }`.

Page 0 of bank 0 is always the boot ROM, so bank 0's mask can't have bit 0. An Ozzy must have some RAM, in any bank, as the boot ROM needs a page of it for its stack.

#### Devices

`devices` is a list of the Ozzy's devices, each a map with a `type` of `"screen"`, `"keyboard"`, or `"teletype"`, and the settings below. A setting left out takes the Ozzy's default for that type, so `{ type: "keyboard" }` is a keyboard on port 1. Without `devices`, the Ozzy has a screen and a keyboard, each with its defaults, and `devices: []` is an Ozzy with none.

An Ozzy has at most one of each device, as its console shows one screen and one teletype, and is typed on with one keyboard.

| Screen key        | Default     | What                                                                                       |
| ----------------- | ----------- | ------------------------------------------------------------------------------------------ |
| `bank`            | 0           | The bank the screen's page is in                                                           |
| `page`            | 15          | The screen's page, which must not be RAM or the boot ROM                                   |
| `interrupt`       | 6           | The interrupt raised at each refresh: 0 to 31                                              |
| `interrupt_cores` | `"all"`     | The cores the interrupt line is connected to                                               |
| `columns`         | 80          | 1 to 132                                                                                   |
| `rows`            | 24          | 1 to 64, with at most 4080 cells                                                           |
| `refresh_hz`      | 30          | Refreshes a second                                                                         |
| `slow_blink_hz`   | 1           | The slow blink, at least 1 and at most half of `refresh_hz`                                |
| `fast_blink_hz`   | 4           | The fast blink, at least 1 and at most half of `refresh_hz`                                |
| `characters`      | Ozzy's font | The character set at power on: 2560 words, laid out as the character set window has them  |

| Keyboard key      | Default | What                                                        |
| ----------------- | ------- | ----------------------------------------------------------- |
| `port`            | 1       | The keyboard's port                                         |
| `interrupt`       | 1       | The interrupt raised when a key is put in the port: 0 to 31 |
| `interrupt_cores` | `0`     | The cores the interrupt line is connected to                |

| Teletype key  | Default | What                                                                    |
| ------------- | ------- | ----------------------------------------------------------------------- |
| `port`        | 2       | The teletype's port                                                     |
| `baud`        | 0       | Bits a second, 10 to a character, or 0 to print as fast as cores write  |
| `buffer_size` | 4096    | The characters the teletype holds until the host takes them: at least 4 |

`interrupt_cores` is the cores an interrupt line is connected to: one core (`0`), a list of them (`[0, 2]`), or `"all"`, which is every core the Ozzy has. A core the Ozzy doesn't have is an error.

See [Ozzy Devices](3.1-ozzy-devices) for what each device does with these.

#### Errors

A config file with an error doesn't make an Ozzy. An unknown key, a value of the wrong type, and a value out of range are all errors, so a typo never goes unnoticed. Each error names the setting it is about, by its keys and list indexes:

```
devices[1].interrupt_cores: the Ozzy has no core 2
banks[0]: RAM can't be on the boot ROM's page
screen: page 3 of bank 0 is RAM
```

A device's settings that don't fit together (such as a screen of more than 4080 cells), and a port or interrupt the Ozzy doesn't have, are errors naming the device: `Screen`, `Keyboard`, or `Teletype`.

### Memory

Each page of a bank is RAM, the boot ROM, a device's, or empty. An empty page has no memory: it reads 0, and writes to it are ignored.

| Bank 0 pages | What                                                                     |
| ------------ | ------------------------------------------------------------------------ |
| 0            | The boot ROM, with the machine table at F00h                             |
| 1            | RAM, by default, with the boot ROM's stack at its top (see [The boot ROM's stack](#the-boot-roms-stack)) |
| 2 to 14      | RAM, by default                                                          |
| 15           | The screen, by default                                                   |

* **The boot ROM** is page 0 of bank 0, in every Ozzy. Cores can read it, but not write it.
* **RAM** is the pages the config's `ram` masks give, and no others. It is all 0 at power on. The boot ROM's stack is in its first page (see [The boot ROM's stack](#the-boot-roms-stack)).
* **A device's pages** are its own, as the screen's page is (see [Ozzy Devices](3.1-ozzy-devices#screen)). They are never RAM or the boot ROM, so the machine table says plainly what each page is.

### The machine table

At power on, the Ozzy writes the **machine table** into the boot ROM's page, at F00h in bank 0, so the boot ROM, and the operating system after it, learn the hardware from it. It is 256 words, and everything in it has a fixed place, so a program finds what it needs at a constant address:

| Words      | What                                  |
| ---------- | ------------------------------------- |
| F00h-F07h  | The header                            |
| F08h-F27h  | 16 bank entries, of 2 words each      |
| F28h-FA7h  | 16 device entries, of 8 words each    |
| FA8h-FFFh  | Reserved: 0                           |

| Word | Header                                     |
| ---- | ------------------------------------------ |
| 0    | Version: 1                                 |
| 1, 2 | Clock rate, in Hz: a dword, low word first |
| 3    | Cores                                      |
| 4    | Ports                                      |
| 5    | Banks                                      |
| 6    | Devices                                    |
| 7    | Reserved: 0                                |

Bank `n`'s entry is at `F08h + 2n`, with bit `p` for page `p`. A bank the Ozzy doesn't have is 0, 0: no ROM, and no RAM.

| Word | Bank entry                                   |
| ---- | -------------------------------------------- |
| 0    | ROM pages: 0001h for bank 0, and 0 otherwise |
| 1    | RAM pages                                    |

Device entry `n` is at `F28h + 8n`. The Ozzy's devices come first, in a fixed order: the screen, the keyboard, then the teletype, for those it has. The entries after them are all 0.

| Word | Device entry                                                      |
| ---- | ----------------------------------------------------------------- |
| 0    | Type: 1 for the screen, 2 the keyboard, 3 the teletype, 0 for none |
| 1    | Port, or FFFFh for none                                           |
| 2    | Interrupt, or FFFFh for none                                      |
| 3    | Interrupt cores, with bit `n` for core `n`, or 0 for no interrupt |
| 4    | Bank of the device's pages, or FFFFh for none                     |
| 5    | First page, or FFFFh for none                                     |
| 6, 7 | The type's own: the screen's columns and rows, and otherwise 0    |

* The interrupt cores are only cores the Ozzy has, so `"all"` on an Ozzy with one core is 0001h.
* A program finds a device by its type, not its place in the table, as an Ozzy may not have every device. It reads the entries from F28h until the header's count of devices, or until an entry of type 0. Devices to come (a timer, a disk drive) will have types of their own.
* A program checks the version, which changes only if the table's layout does.

For example, the default Ozzy's table is:

| Words      | Values                               | What                                                            |
| ---------- | ------------------------------------ | --------------------------------------------------------------- |
| F00h-F07h  | 1, 4240h, 000Fh, 1, 20h, 1, 2, 0     | Version 1, 1 MHz, 1 core, 32 ports, 1 bank, and 2 devices       |
| F08h-F09h  | 0001h, 7FFEh                         | Bank 0: the boot ROM on page 0, and RAM on pages 1 to 14        |
| F0Ah-F27h  | 0                                    | Banks 1 to 15, which it doesn't have                            |
| F28h-F2Fh  | 1, FFFFh, 6, 0001h, 0, 0Fh, 50h, 18h | The screen: interrupt 6 on core 0, page 15 of bank 0, 80 by 24  |
| F30h-F37h  | 2, 1, 1, 0001h, FFFFh, FFFFh, 0, 0   | The keyboard: port 1, and interrupt 1 on core 0                 |
| F38h-FFFh  | 0                                    | No more devices, and the reserved words                         |

### The boot ROM

At power on, core 0 runs the boot ROM from its start, and the other cores are idle. The boot ROM reads the machine table to find the screen and the teletype, and then:

* **With a screen**, it clears the screen, filling every cell with a space, and prints the banner at the top. Then it leaves a blank line, and shows the cursor, a slow blinking underline, at the start of the line after it.
* **Without one, with a teletype**, it prints the banner to the teletype, followed by a carriage return and a line feed, twice.
* **With neither**, it has nowhere to print.

Then it halts, with interrupts disabled.

The banner names the machine: `OZZY`, the boot ROM's version, and the clock rate, cores, and RAM from the machine table. The clock rate is in the largest of Hz, kHz, and MHz that it is a whole number of (`4770 kHz`, or `32768 Hz`), and the RAM in K, as old machines wrote it: on an Ozzy, K is 1024 words (1 Kiw), so a page is 4K:

```
OZZY 0.1  1 MHz  1 core  56K RAM
```

On a screen too narrow for it, the banner wraps onto the next row at the right edge, and a new line on the bottom row scrolls the screen up a row, clearing the new bottom row (see [Scrolling and clearing](3.1-ozzy-devices#scrolling-and-clearing)). So a small screen shows what fits.

#### The boot ROM's stack

The boot ROM's stack is the first page of RAM in the lowest bank that has any: page 1 of bank 0 by default, or else the lowest RAM page of bank 0, or of the first bank after it with RAM. So every Ozzy must have some RAM.

* Core 0's `STACK` bank is that bank, and `BS` is the end of the page (2000h for page 1), so the stack grows down from the page's last word (1FFFh by default).
* The boot ROM's variables are the first 6 words it pushes, at the top of the page (1FFAh to 1FFFh by default), and its stack is below them. It uses far less than the page.
* The rest of RAM, and the rest of that page, the boot ROM leaves alone, and it uses the page for as long as it runs.

The boot ROM's source is `oz3/ozzy/boot_rom.oza`, written for the [default instruction set](2.2-default-instruction-set), which `oz3asm` assembles for a listing (see [Program Source](2.5-program-source#oz3asm)).
