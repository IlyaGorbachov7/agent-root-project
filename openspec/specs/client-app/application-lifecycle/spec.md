# application-lifecycle Specification

## Purpose

Определяет поведение жизненного цикла desktop-клиента `projects/client-app` (Koreanika Product Designer): инициализацию конфигурации и логгера до старта JavaFX, порядок запуска приложения, обработку фатальных и нефатальных ошибок старта, оболочку главного окна, закрытие приложения и обработку необработанных исключений.

## Requirements

### Requirement: Инициализация конфигурации до старта JavaFX

Система SHALL выполнять инициализацию внутреннего конфига, sysprops путей и внешнего `updater.properties` в `static`-блоке `ru.koreanika.utils.Main` — до создания любого JavaFX-объекта.

#### Scenario: Порядок инициализации

- **WHEN** класс `Main` загружается JVM
- **THEN** создаётся `InnerConfiguration`, его каталоги записываются в sysprops `PATH_CONF_APP` и `PATH_LOGS`
- **AND** создаётся `LoggerSlf4JConfiguration` и SLF4J-логгер
- **AND** только после этого читается внешний файл `updater.properties`

#### Scenario: Отсутствие updater.properties

- **WHEN** файл `updater.properties` не найден в текущей рабочей директории или не может быть прочитан
- **THEN** приложение пишет `log.error` и завершает процесс через `System.exit(1)` без показа окна

### Requirement: Значения по умолчанию в updater.properties

Система SHALL при каждом старте дополнять отсутствующие ключи `updater.properties` значениями по умолчанию и сохранять файл, если что-либо было добавлено.

#### Scenario: Добавление отсутствующих ключей

- **WHEN** в `updater.properties` нет одного из ключей `mainCoefficient`, `materialCoefficient`, `autosave.afterCut`, `autosave.afterReceipt`, `server.host`, `project.cardsView`, `project.rowsView`, `suggest.open.specification`, `suggest.open.mounting`, `suggest.open.processing`
- **THEN** система подставляет значения: коэффициенты — минимумы из `PriceCoefficientsWindow`, `autosave.afterCut=false`, `autosave.afterReceipt=true`, `server.host=portal.koreanika.ru`, `project.cardsView=true`, `project.rowsView=false`, `suggest.open.*=true`
- **AND** вызывает сохранение файла

#### Scenario: Некорректное числовое значение коэффициента

- **WHEN** значение `mainCoefficient` или `materialCoefficient` не парсится как `double`
- **THEN** система пишет сообщение в stderr и заменяет значение на минимально допустимое
- **AND** сохраняет файл

#### Scenario: Первый запуск без адреса компании

- **WHEN** ключ `companyAddress` отсутствует
- **THEN** система записывает адрес ООО «Кореаника» по умолчанию и немедленно сохраняет файл

### Requirement: Версия приложения

Система SHALL определять версию приложения из файла `version` в рабочей директории и НЕ считывать её из ресурсов jar.

#### Scenario: Файл version отсутствует

- **WHEN** файл `./version` не читается
- **THEN** `Main.appVersion` и `Main.actualAppVersion` получают строку `*dev version`
- **AND** пишется `log.warn`, запуск продолжается

### Requirement: Загрузка внешних шрифтов

Система SHALL загружать шрифты PDF-документов из внешней папки `resources/fonts/` относительно рабочей директории.

#### Scenario: Старт сцены

- **WHEN** выполняется `Main.start`
- **THEN** загружаются `MinionPro-Regular.ttf`, `OpenSans-Regular.ttf`, `OpenSans-Bold.ttf` из `file:resources/fonts/`

### Requirement: Оболочка главного окна

Система SHALL показывать главное окно как прозрачную сцену фиксированного стартового размера с собственной оболочкой окна вместо системного заголовка.

#### Scenario: Первичный показ окна

- **WHEN** приложение запускается
- **THEN** создаётся `MainWindow` и `MainWindowDecorator`, сцена `1350×800`, `StageStyle.TRANSPARENT`, заливка сцены прозрачная
- **AND** `sizeToScene()` вызывается перед `show()`
- **AND** иконка окна берётся из ресурса `/styles/icons/koreanika_icon_3.png`

#### Scenario: Перетаскивание файла проекта в окно

- **WHEN** пользователь бросает файл на окно
- **THEN** система принимает `COPY_OR_MOVE` и открывает первый файл через `ProjectHandler.openProjectFromArguments`

### Requirement: Открытие проекта из аргументов запуска

Система SHALL после успешной авторизации открыть проект из первого аргумента командной строки.

#### Scenario: Двойной клик по .kproj

- **WHEN** `accessPermitted` становится `true` и `getParameters().getRaw()` непуст
- **THEN** вызывается `MainWindow.projectOpenedLogic(new File(args[0]))` и обновляются контролы `MainWindowDecorator`

### Requirement: Закрытие приложения

Система SHALL при закрытии окна спрашивать подтверждение, если проект открыт, и останавливать фоновый исполнитель.

#### Scenario: Закрытие без открытого проекта

- **WHEN** пользователь закрывает окно и `ProjectHandler.getUserProject()` равен `null`
- **THEN** окно закрывается без подтверждения

#### Scenario: Закрытие с открытым проектом

- **WHEN** пользователь закрывает окно при открытом проекте
- **THEN** показывается `ExitDialogView` и запрос на закрытие потребляется

#### Scenario: Остановка JavaFX-приложения

- **WHEN** вызывается `Main.stop()`
- **THEN** сервис `ExecutorService` останавливается через `shutdownNow()`

### Requirement: Обработка необработанных исключений

Система SHALL перехватывать необработанные исключения потока запуска: логгировать, показывать детали и (вне режима разработки) отправлять обращение на портал.

#### Scenario: Исключение в рантайме

- **WHEN** необработанное исключение поймано `UncaughtExceptionHandler`
- **THEN** пишется `log.error` с именем потока и полным stack trace
- **AND** показывается `Alert` типа ERROR с заголовком `ERROR: <exception>` и stack trace в `TextArea`

#### Scenario: Отправка claim в production-режиме

- **WHEN** `Main.isDevelopmentMode()` возвращает `false`
- **THEN** отправляется `MaintenanceMessage` с `ClimeType.ERROR`
- **AND** при `ExecutionException`/`InterruptedException` показывается предупреждение о недоступности сервера

#### Scenario: Ошибка загрузки прайс-листа материалов

- **WHEN** `ProjectHandler.projectHandlerInit()` бросает `ParseXLSFileException`
- **THEN** исключение НЕ приводит к падению, а откладывается: обработчик будет вызван, когда `Authorization.accessPermittedProperty()` сменит значение

### Requirement: Выбор конфигурации логгирования

Система SHALL выбирать конфигурацию Log4j2 по режиму запуска.

#### Scenario: Режим разработки

- **WHEN** существует каталог `target/classes`
- **THEN** применяется `log4j2-dev.xml`, иначе применяется `log4j2.xml` из classpath

## Известные отклонения

Факты ниже — подтверждённое текущее поведение кода, противоречащее замыслу; они зафиксированы, чтобы будущее изменение могло их устранить.

- `Main.getActualVersion` вызывается до загрузки окна, но сохранённые в `info` геометрию окна `openProject` применяет через закомментированный код — восстановление размера и позиции окна не работает (`utils/ProjectHandler.java`, ветка после парсинга `info`).
- `Main.initMainProperties` использует `System.err.println` для сообщений о некорректных коэффициентах вместо логгера (`utils/Main.java`).
- `Main.start` регистрирует `UncaughtExceptionHandler` только для текущего потока (`Thread.currentThread()`), фоновые потоки портала и раскроя остаются без него.
