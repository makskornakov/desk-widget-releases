# Desk Widget

Погода и курсы валют прямо на рабочем столе — для macOS и Windows.

Виджет лежит на рабочем столе **под окнами**, поверх обоев, и показывает:

- погоду в одном или нескольких городах, по желанию с анимированными иконками;
- прогноз по часам или по дням;
- до 10 валютных пар: курсы **ВТБ** и **Сбера** (в офисе или онлайн), мировой курс любых валют, криптовалюты.

Перетаскивается мышью, размер меняется за правый нижний угол. Настройки открываются шестерёнкой при наведении мыши или через значок в строке меню (macOS) / в трее (Windows).

## Скачать

**[Последняя версия →](https://github.com/makskornakov/desk-widget-releases/releases/latest)**

В разделе **Assets** выберите файл:

- **macOS** (Apple Silicon и Intel): `Desk Widget_…_universal.dmg`
- **Windows 10 / 11**: `Desk Widget_…_x64-setup.exe`

## Первый запуск

Приложение не подписано сертификатом Apple или Microsoft, поэтому система сначала предупредит.

**macOS.** Откройте `.dmg` и перетащите Desk Widget в «Программы». Если при запуске macOS пишет, что приложение «повреждено» или его «не удаётся проверить», выполните в Терминале:

```
xattr -cr "/Applications/Desk Widget.app"
```

и запустите снова. При первом запуске виджет попросит доступ к геопозиции, чтобы показать погоду в вашем городе. Можно отказаться — тогда будет Москва, город меняется в настройках.

**Windows.** Если SmartScreen пишет «Windows защитила ваш компьютер», нажмите «Подробнее» → «Выполнить в любом случае».

## Данные

Виджет ничего не собирает и никуда не отправляет. Он только запрашивает погоду и курсы у источников:

- погода — [Open-Meteo.com](https://open-meteo.com/) (данные по лицензии [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/));
- название города по геопозиции — [BigDataCloud](https://www.bigdatacloud.com/);
- мировой курс — [Rates By Exchange Rate API](https://www.exchangerate-api.com);
- криптовалюты — [CoinGecko](https://www.coingecko.com/), запасные Binance и Coinbase;
- курсы ВТБ и Сбербанка — с их сайтов. Это не официальные API: если банк изменит сайт, курс может перестать обновляться.

Программа распространяется «как есть», без каких-либо гарантий. Курсы показываются для справки.

---

## English

**Desk Widget** shows the weather and exchange rates on your desktop, beneath your windows (macOS and Windows).
Download the [latest release](https://github.com/makskornakov/desk-widget-releases/releases/latest): the `.dmg` for macOS, the `-setup.exe` for Windows.
The app is not code-signed: on macOS run `xattr -cr "/Applications/Desk Widget.app"` if it refuses to open; on Windows choose "More info" → "Run anyway".
Provided as is, without warranty of any kind.

Fonts and icons: Manrope (SIL Open Font License 1.1), Tabler Icons (MIT).
