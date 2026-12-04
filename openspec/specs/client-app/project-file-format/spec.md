# project-file-format Specification

## Purpose

Определяет формат файла проекта `.kproj` клиента `projects/client-app`: структуру контейнера, схему `mainInfo.json`, поведение создания, открытия, сохранения и закрытия проекта, а также обратную совместимость со старыми файлами. Формат читается и пишется `ru.koreanika.utils.ProjectHandler`.

## Requirements

### Requirement: Контейнер файла проекта

Система SHALL сохранять проект как ZIP-архив с entry `mainInfo.json` и смещать каждый байт файла на `+76` при записи и на `-76` при чтении.

#### Scenario: Запись

- **WHEN** вызывается `ProjectHandler.saveProject`
- **THEN** в ZIP кладётся entry `mainInfo.json` (UTF-8, json-simple)
- **AND** если `ReceiptManager.imageViewSketch` задан, кладётся entry `receiptManagerSketchImage.png`
- **AND** после закрытия потока весь файл побайтно сдвигается на `+76`

#### Scenario: Чтение зашифрованного файла

- **WHEN** файл не является ZIP и не парсится как JSON
- **THEN** побайтовый сдвиг `-76` даёт корректный ZIP, который читается как обычный проект

### Requirement: Имя и расширение файла проекта

Система SHALL работать с расширением `.kproj` и принимать устаревшее `.krnkproj` как вход.

#### Scenario: Создание проекта

- **WHEN** вызывается `ProjectHandler.createProject` с именем без расширения
- **THEN** к имени и пути добавляется `.kproj`

#### Scenario: Открытие файла неизвестного типа

- **WHEN** имя файла не оканчивается на `.kproj` или `.krnkproj`
- **THEN** показывается сообщение «Неизвестный тип файла!!!» и открытие возвращает `false`

### Requirement: Схема mainInfo.json

Система SHALL сериализовать проект в корневые секции `info`, `ProjectSettings`, ветку дизайнера по типу проекта, `CutDesigner` и `receiptManager`.

#### Scenario: Секция info

- **WHEN** проект создаётся или сохраняется
- **THEN** записываются `createDate`, `editDate`, `name`, `windowWidth`, `windowHeight`, `windowPosX`, `windowPosY`

#### Scenario: Секция ProjectSettings

- **WHEN** проект сохраняется
- **THEN** записываются `projectType` (имя `ProjectType`), `priceMainCoefficient`, `priceMaterialCoefficient`
- **AND** `materialSettings` содержит `materialsNewList` (массив объектов материала), `materialsList` (устаревший массив строк `name#depth`), `defaultMaterial` (`name#depth`)

#### Scenario: Ветка табличного конструктора

- **WHEN** `projectType == TABLE_TYPE`
- **THEN** корневая секция `TableDesigner` содержит массивы `MainItemsList`, `AdditionalItemsList`, `MainWorkItemsList`, `AdditionalWorkItemsList`

#### Scenario: Ветка эскизного конструктора

- **WHEN** `projectType == SKETCH_TYPE`
- **THEN** корневая секция `SketchDesigner` содержит массивы `elements`, `unions`, `dimensions`

#### Scenario: Секция receiptManager

- **WHEN** проект сохраняется
- **THEN** записываются `RUBtoUSD`, `RUBtoEUR`, `coefficient`, `costumerAddress`, `costumerName`, `managerName`, `documentName`, `salaryLogInfoProcessing`, `salaryLogInfoMounting`, `jsonCustomItemsArray`

### Requirement: Дискриминатор типа позиции

Система SHALL различать позиции табличного конструктора по полю `itemName` и восстанавливать только известные классы.

#### Scenario: Разбор при открытии

- **WHEN** читается элемент списка `TableDesigner`
- **THEN** по `itemName` создаётся соответствующий `TableDesignerItem`: `StoneProductItem`, `BorderItem`, `EdgeItem`, `CutoutItem`, `RadiatorGroovesItem`, `GroovesItem`, `RodsItem`, `SinkItem`, `SiphonItem`, `DeliveryItem`, `JointItem`, `LeakGrooveItem`, `MeasurerItem`, `RadiusItem`, `MetalFootingItem`, `PlywoodItem`, `StonePolishingItem`, `MountingItem`, `PlumbingAlveusItem`, `PlumbingItem`, `PalletItem`, `CustomItem`, `DiscountItem`

### Requirement: Открытие проекта с эвристикой формата

Система SHALL определять формат файла проверкой на ZIP и на разбор JSON, а не по расширению.

#### Scenario: Обычный ZIP

- **WHEN** `new ZipFile(path)` открывается успешно
- **THEN** читаются entry `mainInfo.json` и, при наличии, `receiptManagerSketchImage.png`

#### Scenario: Старый текстовый JSON

- **WHEN** файл парсится как JSON до проверки ZIP
- **THEN** проект открывается из plain JSON (`OLD TEXT type`) и над текстом применяется миграция названий материалов

#### Scenario: Ошибка разбора

- **WHEN** JSON парсится с ошибкой
- **THEN** показывается «Поврежден mainInfo файл» и открытие возвращает `false`

#### Scenario: Ошибка чтения

- **WHEN** возникает `IOException` при чтении контейнера
- **THEN** показывается «Ошибка контента» и открытие возвращает `false`

#### Scenario: Отсутствующий обязательный ключ

- **WHEN** при разборе бросается `NullPointerException`
- **THEN** показывается «Проект поврежден! (…)» с текстом последней ошибки и открытие возвращает `false`

### Requirement: Миграция устаревших названий материалов

Система SHALL при открытии переименовывать устаревшие названия материалов в разобранном JSON.

#### Scenario: Применение миграции

- **WHEN** содержимое `mainInfo.json` прочитано
- **THEN** вызывается `changeDektoneNameInProject`, которая заменяет `Массив$` на `Массив_шпон$`
- **AND** отсутствующий в каталоге материал не прерывает открытие: пишется `log.warn` и запоминается текст ошибки

### Requirement: Восстановление состояния дизайнеров

Система SHALL после разбора файла инициализировать дизайнеры и менеджеры в фиксированном порядке.

#### Scenario: TABLE_TYPE

- **WHEN** тип проекта — табличный
- **THEN** инициализируются `CutDesigner.initFromJson`, затем `TableDesigner.initFromJSON`, затем `refreshCutView()` для корректного подсчёта использования листов

#### Scenario: SKETCH_TYPE

- **WHEN** тип проекта — эскизный
- **THEN** инициализируются `SketchDesigner.setInstanceFromJson`, затем `CutDesigner.initFromJson`

#### Scenario: receiptManager

- **WHEN** проект любого типа открыт
- **THEN** вызывается `ReceiptManager.initFromJsonObject` с секцией `receiptManager`

### Requirement: Проверка актуальности цен листов после открытия

Система SHALL сравнить зафиксированные в проекте цены листов с текущим прайс-листом и сообщить о расхождении.

#### Scenario: Расхождение найдено

- **WHEN** `CheckSheetsPrices.checkPrices` возвращает `false` хотя бы для одного использованного листа
- **THEN** показывается окно `CheckSheetsPrices.showInfoWindow` со сгруппированным по материалу списком различий

### Requirement: Сохранение проекта

Система SHALL сохранять проект только при наличии данных проекта и выбранного материала по умолчанию.

#### Scenario: Пустой проект

- **WHEN** `userProject == null` или `defaultMaterial == null`
- **THEN** запись на диск не выполняется, пишется `log.warn` и пользовательского сообщения нет

#### Scenario: Успешное сохранение

- **WHEN** проект сохранён
- **THEN** обновляются `info.windowWidth/Height/PosX/PosY`, `info.editDate`, `info.name`, пересобираются `ProjectSettings`, ветка дизайнера, `CutDesigner`, `receiptManager`
- **AND** показывается сообщение «Проект сохранен»

#### Scenario: Ошибка записи

- **WHEN** запись файла завершилась `IOException`
- **THEN** показывается сообщение «Ошибка дирректории»

### Requirement: Автосохранение

Система SHALL сохранять проект автоматически в точках, заданных настройками `autosave.afterReceipt` и `autosave.afterCut`.

#### Scenario: Перед документом

- **WHEN** вызывается `MainWindow.showReceiptWithCutting()` и `autosave.afterReceipt == true`
- **THEN** выполняется `ProjectHandler.saveProject` до запуска автораскроя

#### Scenario: После раскроя

- **WHEN** раскрой завершён и `autosave.afterCut == true`
- **THEN** `CutPane` сохраняет проект

### Requirement: Закрытие проекта

Система SHALL при закрытии проекта сохранять его и очищать всё глобальное состояние проекта.

#### Scenario: Очистка состояния

- **WHEN** вызывается `ProjectHandler.closeProject`
- **THEN** обнуляются `userProject`, списки использованных материалов, кромок, бордюров, высот и толщин, `defaultMaterial`, счётчик созданных фич `AdditionalFeature.createdFeaturesNumbersList`
- **AND** `MainWindow.setCutDesigner(null)`, `MainWindow.setSketchDesigner(null)`, `projectOpened` становится `false`

### Requirement: Утилиты кодирования файла

Система SHALL предоставлять отдельно `encodeProjectFile`/`decodeProjectFile` для ручной конвертации файла проекта.

#### Scenario: Раскодирование

- **WHEN** вызван `decodeProjectFile(src, dst)`
- **THEN** применяется сдвиг `-76`; если результат не является ZIP, восстановленный исходный текст копируется в `dst` и метод возвращает `false`

## Известные отклонения

- `ProjectHandler.openProject` в ветке «не ZIP и не JSON» расшифровывает файл и перезаписывает его тем же путём: открытие необратимо меняет файл пользователя на диске.
- Замена `.krnkproj` → `.kproj` выполнена как `replace("\\.krnkproj", ".kproj")`: шаблон ищет литеральные бэкслэши и никогда не срабатывает, поэтому файлы `.krnkproj` не конвертируются (`createProject`, `saveProject`).
- `setCurProjectName` дописывает `.krnkproj` к имени без расширения, а `setCurProjectPath` дописывает `.krnkproj`, если путь уже им заканчивается — оба противоречат новому формату `.kproj`.
- `createProject` пишет секцию `cutDesigner` (строчная буква), а `saveProject`/`openProject` используют `CutDesigner` — в новом проекте эскиза секция раскроя отсутствует до первого сохранения.
- При создании проекта в `info.editDate` записывается строка-заглушка `"1919"`.
- `createProject` не создаёт файл на диске; пустой проект появляется только после явного сохранения.
- `changeDektoneNameInProject` присваивает второй `replace` результат из `project`, а не из `res`, поэтому замена `Dektone$D` → `Кварцекерамический камень$D` теряется.
- `TableDesignerItem.initFromJSON` — заглушка, возвращающая `null`; реальный разбор типов живёт в `TableDesigner.initFromJSON`.
- Прочитанные `info.window*` значения не применяются к окну (код закомментирован).
