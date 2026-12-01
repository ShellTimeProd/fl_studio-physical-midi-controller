
# DIY MIDI-контроллер для FL Studio

Самодельный USB-MIDI контроллер на Raspberry Pi Pico с 20 ручками для управления параметрами плагинов в FL Studio. Ручки автоматически привязываются к плагину, который сейчас в фокусе, а OLED-дисплей показывает название и значение параметра, который вы крутите.

> **Статус: v1 — первая версия.** Здесь же будут появляться следующие версии проекта: доработки прошивки, новые варианты дисплеев, корпус и печатная плата. Изменения между версиями описываются в разделе [Версии](#версии).

## Возможности v1

- 20 потенциометров, MIDI по USB без драйверов
- Управление плагином в фокусе через MIDI-скрипт FL Studio (Python)
- OLED 0.96″ показывает плагин, имя параметра и его значение
- Страницы параметров (кнопки «Стр −» / «Стр +»), если у плагина больше 20 параметров
- Кнопка Shift для дополнительных функций

## Компоненты

| Компонент | Кол-во |
|---|---|
| Raspberry Pi Pico (RP2040) или Pico 2 | 1 |
| Потенциометр 10 кОм, линейный (B10K) | 20 |
| Ручки (колпачки) под вал потенциометра | 20 |
| Мультиплексор CD74HC4067 (модуль 16 каналов) | 2 |
| OLED 0.96″ 128×64 SSD1306, I2C (4 контакта) | 1 |
| Тактовая кнопка | 3 |
| Конденсаторы 100 нФ / 10 мкФ | 4 / 1 |
| USB-кабель с передачей данных | 1 |

## Компоновка панели

![Компоновка передней панели](docs/panel.png)

## Схема подключения

![Схема подключения](docs/wiring.png)

| Сигнал | GPIO | Пин Pico |
|---|---|---|
| SIG MUX 1 / MUX 2 | GP26 / GP27 | 31 / 32 |
| S0 / S1 / S2 / S3 (общие для обоих MUX) | GP10–GP13 | 14–17 |
| OLED SDA / SCL | GP4 / GP5 | 6 / 7 |
| Кнопки Стр − / Стр + / Shift | GP6 / GP7 / GP8 | 9 / 10 / 11 |
| Питание ручек, MUX, OLED | 3V3 OUT | 36 |
| Земля ручек | AGND | 33 |
| Земля MUX, OLED, кнопок | GND | 38, 3, 13 |

> ⚠️ Всё питается только от 3,3 В. Не подключайте VBUS/VSYS (5 В) к потенциометрам или мультиплексорам — это повредит АЦП.

## Быстрый старт

> Прошивка и скрипт для FL Studio появятся в репозитории в ближайших коммитах. Ниже — порядок действий, который будет актуален после их публикации.

1. **Соберите схему** по картинке выше. Для начала удобно проверить на макетной плате одну ручку и один мультиплексор.
2. **Прошейте Pico**
   - Установите [Arduino IDE](https://www.arduino.cc/en/software) и ядро [arduino-pico](https://github.com/earlephilhower/arduino-pico).
   - Откройте `firmware/firmware.ino`, в меню *Tools → USB Stack* выберите **Adafruit TinyUSB**.
   - Зажмите BOOTSEL, подключите Pico к компьютеру и нажмите *Upload*.
3. **Установите скрипт для FL Studio**
   - Скопируйте папку `fl-script/` в `Documents\Image-Line\FL Studio\Settings\Hardware\`.
4. **Настройте FL Studio**
   - *Options → MIDI Settings* → выберите устройство в списке Input.
   - В поле *Controller type* выберите скрипт контроллера и включите **Enable**.
5. Откройте любой плагин — названия параметров появятся на дисплее при движении ручки.

## Структура репозитория

```
├── docs/          схемы и изображения
├── firmware/      прошивка для Raspberry Pi Pico (скоро)
├── fl-script/     MIDI-скрипт для FL Studio (скоро)
└── README.md
```

## Версии

| Версия | Что нового |
|---|---|
| **v1** | Первая версия: 20 ручек, 2 мультиплексора, OLED с последней ручкой, 3 кнопки |
| v2+ | Планируется. Следите за обновлениями в этом репозитории |

## Лицензия

MIT License

Copyright (c) 2026 ShellTime

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
