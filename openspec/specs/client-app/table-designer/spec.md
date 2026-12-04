# table-designer Specification

## Purpose

Определяет табличный конструктор клиента `projects/client-app` — смету/спецификацию без геометрии: набор типов позиций, их жизненный цикл в таблице, отображение (строки/карточки), расчёт цены и сериализацию в файл проекта.

## Requirements

### Requirement: Разделение позиций по четырём спискам

Система SHALL хранить позиции табличного конструктора в четырёх списках и сериализовать их под соответствующими ключами.

#### Scenario: Сериализация

- **WHEN** `TableDesigner.getJsonView()` вызывается
- **THEN** пишутся массивы `MainItemsList`, `AdditionalItemsList`, `MainWorkItemsList`, `AdditionalWorkItemsList`

#### Scenario: Восстановление

- **WHEN** `TableDesigner.initFromJSON` читает эти массивы
- **THEN** каждая позиция создаётся по своему `itemName`, а неизвестное имя не добавляет элемент

### Requirement: Набор типов позиций

Система SHALL поддерживать фиксированный набор типов позиций, каждый со своим рядом таблицы и окном настроек.

#### Scenario: Добавление позиции

- **WHEN** пользователь создаёт позицию
- **THEN** доступны типы: изделие из камня (`StoneProductItem`), кромка (`EdgeItem`), бордюр (`BorderItem`), врезка (`CutoutItem`), паз (`GroovesItem`), штанга (`RodsItem`), мойка (`SinkItem`), сифон (`SiphonItem`), стык (`JointItem`), радиаторный паз (`RadiatorGroovesItem`), гидропаз (`LeakGrooveItem`), радиус (`RadiusItem`), металлическая опора (`MetalFootingItem`), фанера (`PlywoodItem`), полировка (`StonePolishingItem`), замер (`MeasurerItem`), монтаж (`MountingItem`), доставка (`DeliveryItem`), поддон (`PalletItem`), сантехника (`PlumbingItem`, `PlumbingAlveusItem`), произвольная позиция (`CustomItem`), скидка (`DiscountItem`)

#### Scenario: Собственный FXML ряда

- **WHEN** позиция отображается в таблице
- **THEN** каждый тип загружает свой FXML из `fxmls/TableDesigner/TableItems/` (например `DiscountRow.fxml`) и общий шаблон карточки `ItemCardViewTemplate.fxml`

### Requirement: Единый контракт позиции

Система SHALL требовать от каждой позиции набора операций жизненного цикла.

#### Scenario: Обязательные операции

- **WHEN** класс наследует `TableDesignerItem`
- **THEN** он реализует `setRowNumber`, `updateRowPrice`, `getMainImageView`, `removeThisItem`, `exitEditMode`, `getJsonView`
- **AND** базовый класс хранит `quantity` (по умолчанию 1) и логическое свойство `editModeProperty`

#### Scenario: Подсветка редактируемой позиции

- **WHEN** `editModeProperty` становится `true`
- **THEN** ряд и карточка перекрашиваются в цвет выделения, иначе возвращаются к обычному фону

### Requirement: Двухрежимное отображение

Система SHALL показывать позиции строками таблицы или карточками и запоминать выбор.

#### Scenario: Переключение режима

- **WHEN** пользователь нажимает `btnRowsView` или `btnCardsView`
- **THEN** выбранный режим сохраняется в `updater.properties` (`project.rowsView`, `project.cardsView`) и восстанавливается при следующем запуске

#### Scenario: Карточка позиции

- **WHEN** позиция отображается карточкой
- **THEN** карточка содержит заголовок, цену за штуку, количество, четыре пары «параметр/значение», цену за позицию, кнопки минус/плюс/удалить/редактировать и изображения

### Requirement: Расчёт цены позиции

Система SHALL вычислять цену позиции из таблиц цен материала и коэффициентов проекта и пересчитывать её при изменении входных значений.

#### Scenario: Цена материала

- **WHEN** позиция зависит от материала (`DependOnMaterial`)
- **THEN** цена за единицу берётся из `Material.getPrice(elementType, depth)` и уже включает `priceMaterialCoefficient × priceMainCoefficient`

#### Scenario: Изменение коэффициентов

- **WHEN** значения `ProjectHandler.getPriceMainCoefficient()` или `getPriceMaterialCoefficient()` меняются
- **THEN** позиции пересчитывают цену через `updateRowPrice()`

#### Scenario: Позиция без цены

- **WHEN** позиция не имеет денежного выражения (например `DiscountItem`)
- **THEN** в строке и в карточке вместо цены отображается `-`, а скидка показывается процентом

### Requirement: Преобразование позиции в строку документа

Система SHALL для каждого типа позиции строить одну или несколько строк документа (`ReceiptItem`).

#### Scenario: Применение главного коэффициента

- **WHEN** `TableDesigner` строит список строк (`getSinkReceipt`, `getBorderReceipt`, `getEdgeReceipt`, `getGroovesReceipt`, `getRodsReceipt`, `getRadiusReceipt`, `getPlywoodReceipt`, `getStonePolishingReceipt`, `getSiphonReceipt`, `getMeasurerReceipt`, `getJointReceipt`, `getCutoutReceipt`, `getRadiatorGroovesReceipt`, `getLeakGroovesReceipt`, `getMetalFootingReceipt`, `getDeliveryReceiptList`)
- **THEN** существует вариант с флагом `multiplyMainCoefficient`, позволяющий включить или исключить коэффициент из строки документа

#### Scenario: Группировка по материалу

- **WHEN** формируется блок строк по материалу
- **THEN** количество и цена берутся из агрегатов использованных листов (`getSumAreaAllCutShapeByMaterial`, `getSumPriceAllProductsByMaterial`)

### Requirement: Обновление таблицы при изменении списка

Система SHALL перестраивать представление таблицы при изменении списка позиций.

#### Scenario: Слушатель списка

- **WHEN** в `tableDesignerMainItemsList` добавляется или удаляется элемент
- **THEN** `ListChangeListener` в конструкторе `TableDesigner` обновляет нумерацию рядов и содержимое контейнера

## Известные отклонения

- `TableDesignerItem.initFromJSON` — заглушка, возвращающая `null`; восстановление позиций дублируется двумя почти идентичными ветками в `TableDesigner.initFromJSON` (Main/Additional и Work-списки), из-за чего новый тип позиции нужно регистрировать в нескольких местах.
- Часть позиций сериализует только имя материала (`material` = `getName()`), а толщину — отдельно (`depth`), поэтому при изменении набора толщин в прайсе позиция может восстановиться с недоступной толщиной.
- Цены в позициях представлены `double` в рублях; округление к формату отображения выполняется в узлах документа, а не в модели, поэтому сумма строк и итог могут расходиться на копейки.
