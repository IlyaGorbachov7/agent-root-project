# configuration-and-branding Specification

## Purpose

Определяет слои конфигурации клиента `projects/client-app`, ключи и значения по умолчанию внешнего `updater.properties`, хранение пользовательских настроек в реестре Windows и поведение бренда (`AppType`), от которого зависят тема, диапазоны ценовых коэффициентов и шаблон документа.

## Requirements

### Requirement: Три слоя конфигурации

Система SHALL разделять конфигурацию на встроенную в jar, внешнюю в рабочей директории и пользовательскую в реестре Windows.

#### Scenario: Чтение слоёв

- **WHEN** приложение определяет пути
- **THEN** `inner.configuration.properties` из classpath задаёт `application.configuration.dir` (`${sys:user.home}/.koreanika`), `application.log.dir` (`<configuration.dir>/logs`), `application.file.name` (`koreanikaMD.properties`) и внутренние флаги (`receipt.additional.info`)
- **AND** `updater.properties` из рабочей директории задаёт параметры запуска, цен и портала
- **AND** узел реестра `koreanika_designer` (`java.util.prefs`, `Preferences.userRoot()`) хранит токены, выбранный бренд и адрес компании

#### Scenario: Fallback путей каталогов

- **WHEN** `InnerConfiguration` не вернул каталог
- **THEN** `Main.getPathAppDir()` использует `~/.def-koreanika`, а `Main.getPathLogsDir()` — `<appDir>/def-logs`

### Requirement: Ключи updater.properties

Система SHALL хранить в `updater.properties` конфигурацию запуска и портала и читать её через `Main.getProperty`.

#### Scenario: Используемые ключи

- **WHEN** коду нужны настройки
- **THEN** читаются ключи `server.host`, `mainCoefficient`, `materialCoefficient`, `companyAddress`, `autosave.afterCut`, `autosave.afterReceipt`, `project.cardsView`, `project.rowsView`, `suggest.open.specification`, `suggest.open.mounting`, `suggest.open.processing`, `auto-cutter.packages.unselected`
- **AND** ключи `appName`, `appPath`, `updateZipFilePath`, `updateZipFilePrefix`, `lastUpdatedFileInfo`, `host`, `username`, `password`, `owner` присутствуют в файле, но не читаются текущим кодом запуска (`owner` читался только из закомментированной ветки `initMainProperties`)

#### Scenario: Изменение настройки во время работы

- **WHEN** вызывается `Main.updateFieldInProperties` или `Main.updateCoefficientProperties`
- **THEN** значение записывается в `Properties` и файл синхронно перезаписывается целиком

### Requirement: Пользовательские настройки в реестре

Система SHALL хранить токены и выбранный бренд в `UserPreferences` (узел `koreanika_designer`) как singleton.

#### Scenario: Ключи и значения по умолчанию

- **WHEN** приложение читает настройки
- **THEN** используются ключи `accessToken`, `refreshToken`, `selectedApp` (по умолчанию `k`), `companyAddress`
- **AND** при первом создании singleton отсутствующий `companyAddress` инициализируется значением по умолчанию для выбранного бренда и сохраняется

#### Scenario: Смена бренда

- **WHEN** вызывается `UserPreferences.saveSelectedApp` с другим значением
- **THEN** новые значения получают все подписанные `AppTypeChangeListener`

### Requirement: Бренд приложения

Система SHALL поддерживать бренды `AppType` и менять поведение в зависимости от выбранного.

#### Scenario: Доступные бренды

- **WHEN** определяется бренд
- **THEN** допустимы `ZETTA` (`z`), `KOREANIKA` (`k`), `KOREANIKAMASTER` (`km`), `KOREANIKAMASTERTEST` (`kmt`), `PROMEBEL` (`pm`); `AppType.getByShortName` возвращает `null` для неизвестного значения

#### Scenario: Влияние бренда на документы

- **WHEN** выбран бренд
- **THEN** `MainWindow` создаёт `ReceiptManagerKoreanika` для `k`/`km`/`kmt`, `ReceiptManagerZetta` для `z`, `ReceiptManagerPromebel` для `pm`
- **AND** диапазоны ценовых коэффициентов берутся из констант `PriceCoefficientsWindow` для этого бренда
- **AND** оформление строится CSS-темами `styles/colors{Koreanika,Zetta,Promebel}.css`

### Requirement: Диапазоны и применение ценовых коэффициентов

Система SHALL ограничивать коэффициенты цены диапазонами бренда и применять их к ценам материалов.

#### Scenario: Границы по бренду

- **WHEN** открываются границы коэффициентов
- **THEN** для `k`: main `1.0..∞`, material `1.0..∞`; для `km`/`kmt`: main `0.9..∞`, material `0.9..∞`; для `z`: main `2.0..2.0`, material `1.0..1.0`; для `pm`: main `1.0..∞`, material `1.0..∞`
- **AND** для неизвестного бренда используются значения `1.0` с максимумом `1.0`

#### Scenario: Выход за границы

- **WHEN** вызывается `ProjectHandler.setPriceMainCoefficient` или `setPriceMaterialCoefficient` со значением вне диапазона
- **THEN** устанавливается минимально допустимое значение, а не переданное

#### Scenario: Расчёт цены материала

- **WHEN** вычисляется `Material.getPrice(elementType, depth)`
- **THEN** цена из таблицы материала делится на 100 и умножается на `priceMaterialCoefficient × priceMainCoefficient`
- **AND** `Material.getRawPrice` возвращает цену без коэффициентов

## Известные отклонения

- `UserPreferences` читает значения реестра один раз в инициализаторах полей singleton; изменения, внесённые другим процессом в течение сессии, не видны (`Preferences/UserPreferences.java`).
- `AppType.getByShortName(null)` приводит к `NullPointerException`, а не к значению по умолчанию; `getSelectedApp()` возвращает `null` для неизвестного короткого имени, и `MainWindowDecorator` показывает `login/none`.
- Ключи `username`/`password` портала лежат в `updater.properties` в открытом виде и закоммичены в репозиторий; ротация и удаление из истории не выполнены.
- `PriceCoefficientsWindow` валидирует ввод цветом текста (`red`/`black`), но `ProjectHandler` при выходе за границы молча подставляет минимум без сообщения пользователю.
