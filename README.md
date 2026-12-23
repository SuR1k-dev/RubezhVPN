# RubezhVPN

Официальные сборки приложений RubezhVPN. Здесь только готовые файлы для установки, исходного кода нет.

## Скачать

| Система | Версия | Файл |
| --- | --- | --- |
| Windows 10 и 11 | 0.4.4 | [Скачать установщик](https://github.com/SuR1k-dev/RubezhVPN/releases/download/v0.4.4/RubezhVPN-0.4.4-setup.exe) |
| Ubuntu, Debian, Mint | 0.4.4 | [Скачать .deb](https://github.com/SuR1k-dev/RubezhVPN/releases/download/v0.4.4/rubezhvpn-0.4.4.deb) |
| Fedora, openSUSE | 0.4.4 | [Скачать .rpm](https://github.com/SuR1k-dev/RubezhVPN/releases/download/v0.4.4/rubezhvpn-0.4.4.rpm) |
| Android 8 и новее | 0.4.4 | [Скачать APK](https://github.com/SuR1k-dev/RubezhVPN/releases/download/v0.4.4/RubezhVPN-0.4.4-universal.apk) |

Все версии — в разделе [Releases](https://github.com/SuR1k-dev/RubezhVPN/releases).

## Что умеет

- Вход в подписку через Telegram, по почте или по ключу.
- Серверы списком и проверка, какой из них быстрее.
- Kill Switch: если VPN оборвётся, интернет закроется, пока подключение не вернётся.
- Сам переключается на другой сервер, если выбранный не отвечает.
- Проверка адреса и скорости прямо в приложении.
- Свои цвета на Android, размер окна и текста на компьютере.

Приложению нужна действующая подписка RubezhVPN: без неё подключиться не получится.

## Установка

**Windows.** Запустите установщик. Windows может предупредить, что издатель неизвестен: у программы пока нет сертификата подписи. Нажмите «Подробнее» → «Выполнить в любом случае».

**Linux.** Нужен systemd. В папке со скачанным файлом:

```
sudo apt install ./rubezhvpn-0.4.4.deb
sudo dnf install ./rubezhvpn-0.4.4.rpm
```

## Как проверить файл

Контрольные суммы лежат рядом с файлами в `SHA256SUMS.txt`. Приложение для Android подписано сертификатом с отпечатком SHA-256:

```
8dc9f51ff804657a7155f1ea0bbf688a43a4e5db548857d74270eb009c8f2e59
```

## Сторонние компоненты

Внутри работает [Xray-core](https://github.com/XTLS/Xray-core) (MPL 2.0). Полный список лицензий есть в приложении: «Настройки» → «Лицензии».
