# SBDV-00033

Контроллер светодиодной ленты использует чип BL2028N, являющийся клоном Beken BK7231N

![Распиновка](pinout.png)

## Взаимодействие

Читать/писать flash-память можно через UART, подключившись к пинам TX1 и RX1. Для работы с чипом подходит утилита [`ltchiptool`](https://github.com/libretiny-eu/ltchiptool)

Чтение:

```bash
$ uvx ltchiptool flash read -d /dev/cu.usbserial-XXXX bk7231n dump.bin
```

Запись:

```bash
$ uvx ltchiptool flash write dump.bin -d /dev/cu.usbserial-XXXX -s 0x0 -f bk7231n
```

## Ключ шифрования

Прошивка в памяти чипа хранится в зашифрованном виде. Алгоритм очень тупой, ключ легко подбирается по образу загрузчика с помощью утилиты [`bk7231_key_calculator`](https://github.com/mildsunrise/bk7231_key_calculator)

Просканировать структуру дампа можно через [`bk7231tools`](https://github.com/tuya-cloudcutter/bk7231tools):

```bash
$ uvx bk7231tools dissect_dump dump.bin
RBL containers:
        0xfe9a: FAILED TO PARSE - Partition bootloader does not have enough bytes for payload
Missing app RBL container. Using a scan pattern instead
        0x11000: app - [NO RBL, size=0xd21e0]
Missing bootloader RBL container. Using a scan pattern instead
        0x0: bootloader - [NO RBL, size=0xdb80]
```

За каждыми 32 байтами следуют 2 байта контрольной суммы CRC16, а утилита `bk7231tools` возвращает размер без этих контрольных сумм, поэтому нужно учитывать дополнительные байты. В итоге для извлечения загрузчика нужно считать `0xe938` (`0xdb80 / 32 * 34`) байт, а для прошивки `0xdf3fe` (`0xd21e0 / 32 * 34`)

```bash
$ dd if=dump.bin of=bootloader_raw.bin bs=1 count=0xe938
```

Отрезать лишние CRC:

```bash
$ uvx ltchiptool soc bkpackager uncrc bootloader_raw.bin bootloader_raw_nocrc.bin
```

Подобрать ключ:

```bash
$ ./bk7231_key_calculator bootloader_raw_nocrc.bin 0 'incorrect header check'
```

Результат: `00000000 00000000 d7809c3e 55001042`

## Расшифровка

Пользуясь ранее полученными данными, можно извлечь зашифрованные образы загрузчика и прошивки, а затем расшифровать их:

```bash
$ dd if=dump.bin of=bootloader_raw.bin bs=1 count=0xe938
$ dd if=dump.bin of=app_raw.bin bs=1 skip=0x11000 count=0xdf3fe

$ uvx ltchiptool soc bkpackager decrypt 0000000000000000d7809c3e55001042 bootloader_raw.bin bootloader.bin 0x0
$ uvx ltchiptool soc bkpackager decrypt 0000000000000000d7809c3e55001042 app_raw.bin app.bin 0x10000
```

## Дампы

- [Прошивка](app.bin)
- [Загрузчик](bootloader.bin)

## GPIO

| #   | Значение          |
| --- | ----------------- |
| 24  | Red (PWM4)        |
| 6   | Green (PWM0)      |
| 9   | Blue (PWM3)       |
| 8   | Cold White (PWM2) |
| 7   | Warm White (PWM1) |
| 14  | Кнопка            |
