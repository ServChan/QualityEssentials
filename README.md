<p><img src="src/client/resources/assets/qualityessentials/icon.png" width="64" height="64" alt=""></p>

# QualityEssentials

**Minecraft 26.3 · Fabric · Java 25 · только клиент**

Посмотри, чем добыть блок под прицелом, найди сообщение в чате после перезахода или вставь несколько страниц в книгу за один раз. Каждый модуль включается отдельно. Если за ту же задачу уже отвечает совместимый мод, QE уступает ему место: например, Jade или WTHIT показывает информацию о блоке вместо QE.

[Установка](#установка) · [Руководство на русском](docs/USER_GUIDE_RU.md) · [English guide](docs/USER_GUIDE_EN.md) · [Сообщить о проблеме](https://github.com/ServChan/QualityEssentials/issues)

## С чего начать

1. В **Mod Menu → QualityEssentials** открой настройки. Без Mod Menu назначь клавишу открытия: **Настройки → Управление → Привязки клавиш → QualityEssentials**. По умолчанию эта клавиша не назначена. `F10` открывает **схему клавиатуры**, не настройки мода.
2. Выбери **Что это**, включи модуль и наведи прицел на блок в мире. В настройках можно заранее посмотреть, как выглядит панель. Если установлен Jade или WTHIT, ищи панель этого мода.
3. Для перестановки панелей нажми кнопку редактора HUD.

| Хочу… | Где искать |
| --- | --- |
| Узнать свойства блока, оценить прочность брони или увидеть время эффекта | Разделы прицела, брони и эффектов; редактор расположения HUD |
| Найти старое сообщение, переключить вкладку или исправить раскладку | В открытом чате: `Ctrl+F`, `Ctrl+Tab`, `Pause` |
| Вставить длинный текст, сохранить книгу или скопировать все строки таблички | Разделы книг и табличек; сочетания приведены в [руководстве](docs/USER_GUIDE_RU.md) |
| Разобраться, почему две привязки срабатывают на одной клавише | `F10` в игре: схема клавиатуры |

## Два модуля в деталях

Это **иллюстрации, не скриншоты**. Первая показывает связь прицела с выбранным блоком, вторая объясняет перенос длинной вставки между страницами. [Редактируемые оригиналы PhotoCraft](docs/media/source).

![Схема прицела: мод читает свойства именно того блока, на который смотрит игрок](docs/media/01-crosshair.png)

![Схема книги: одна вставка длинного текста раскладывается по страницам](docs/media/02-book.png)

## Установка

Нужны Minecraft **26.3**, **Fabric Loader 0.19.3 или новее**, **Fabric API** и **Java 25**. Клиентский мод не требуется устанавливать на сервер. Mod Menu необязателен.

Версия исходников в этой ветке: **1.1.6**. В GitHub Releases готового JAR нет. Чтобы собрать мод:

```powershell
.\gradlew.bat build
```

Скопируй `build/libs/quality-essentials-1.1.6.jar` в `mods/` клиента. Файл с суффиксом `-sources.jar` для игры не подходит. Изменения перечислены в [CHANGELOG](CHANGELOG.md).

## English

**QualityEssentials** adds a crosshair inspector, chat search, book editing, HUD tools and a keybinding map. Use only the modules you need. The inspector steps aside for Jade or WTHIT. Open **Mod Menu → QualityEssentials**, or assign the otherwise unbound settings key in Controls. `F10` opens the keyboard map.

This branch contains version **1.1.6**. No binary is published in GitHub Releases. Build it with Java 25 and the supplied Gradle wrapper. Install only the runtime JAR on the Fabric 26.3 client, alongside Fabric API. The two plates above are illustrations, not in-game captures. [Full guide](docs/USER_GUIDE_EN.md) · [Report an issue](https://github.com/ServChan/QualityEssentials/issues).

License: [MIT](LICENSE).
