# platform-services Specification

## Purpose

Определяет инфраструктурный слой `projects/client-app`: ручной service locator, шину событий, фоновый исполнитель и контракт индекса изображений материалов. Это единственные «сервисы» приложения — DI-фреймворк не используется.

## Requirements

### Requirement: Service locator строковых ключей

Система SHALL получать инфраструктурные объекты через `ServiceLocator.getService(name, type)` и кешировать их в статическом реестре.

#### Scenario: Первый запрос сервиса

- **WHEN** ключ ещё отсутствует в реестре
- **THEN** создаётся `InitialContext`, `lookup` возвращает новый экземпляр, и он кладётся в `Map<String,Object>` реестра

#### Scenario: Повторный запрос сервиса

- **WHEN** тот же ключ запрашивают второй раз
- **THEN** возвращается кешированный экземпляр, `InitialContext` не создаётся

#### Scenario: Неизвестное имя сервиса

- **WHEN** запрошено имя, отличное от `EventBus`, `ImageIndex`, `ImageLoader`, `ExecutorService`
- **THEN** `InitialContext.lookup` возвращает `null`, и последующее использование приводит к `NullPointerException`

### Requirement: Набор сервисов

Система SHALL предоставлять ровно четыре сервиса.

#### Scenario: Регистрация сервисов

- **WHEN** сервисы запрашиваются
- **THEN** `EventBus` — экземпляр `service.eventbus.EventBus`
- **AND** `ImageIndex` — результат `ImageIndexProvider.get()`
- **AND** `ImageLoader` — экземпляр `CachingImageLoader`
- **AND** `ExecutorService` — `Executors.newSingleThreadExecutor()`

### Requirement: Шина событий

Система SHALL доставлять события подписчикам через собственный `EventBus` с `HandlerManager` и регистрацией обработчиков.

#### Scenario: Публикация события кэширования изображения

- **WHEN** фоновая загрузка файла изображения завершилась
- **THEN** `CachingImageLoader` публикует `ImageCachedEvent` с путями `remotePath` и `localPath`
- **AND** подписчики обновляют показанные `ImageView`

### Requirement: Фоновый исполнитель

Система SHALL выполнять фоновые задачи (загрузка картинок материалов) в single-thread исполнителе и останавливать его при завершении приложения.

#### Scenario: Очередь задач загрузки

- **WHEN** в кеше нет нужного изображения
- **THEN** задача `ImageDownloadTask` ставится в single-thread исполнитель и не блокирует JavaFX-поток

#### Scenario: Завершение работы

- **WHEN** приложение останавливается
- **THEN** `Main.stop()` вызывает `shutdownNow()`, и незапущенные задачи загрузки отбрасываются

### Requirement: Индекс изображений материалов

Система SHALL читать индекс изображений из `materials_resources/image_index.csv.zip` при первом запросе сервиса `ImageIndex`.

#### Scenario: Разбор индекса

- **WHEN** zip-архив читается
- **THEN** каждая непустая строка CSV разбирается как `<ключ>,<путьНаСервере>,<файл>`, значение собирается как `<путьНаСервере>/<файл>`, и ключ может иметь несколько значений

#### Scenario: Отсутствие файла индекса

- **WHEN** архив не читается
- **THEN** пишется `log.warn` и сервис возвращает `null`

## Известные отклонения

- `ServiceLocator.getService` не потокобезопасен (`HashMap` без синхронизации); параллельные первые запросы одного ключа могут создать два экземпляра сервиса (`service/ServiceLocator.java`).
- `CachingImageLoader` и `ImageIndexProvider` захватывают сервисы в `static`-полях при загрузке класса, поэтому порядок инициализации зависит от первого обратившегося класса, а не от явного старта приложения.
- `Guice 7.0.0` объявлен в `pom.xml`, но в `src/` не используется ни одного `createInjector`/`@Inject`.
