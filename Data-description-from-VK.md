# 📦 Сервис "Конструктор сайтов"
## Основные таблицы
### 🔹 Таблица `sites_site`
Представляет собой структуру для хранения информации о сайте внутри системы. Может быть как самостоятельным сайтом, так и вложенным (дочерним сайтом или разделом).
#### Поля:
- `id` (`UUID`, primary key) – Уникальный идентификатор сайта, генерируется автоматически. Строковый формат.
- `name` (`String`, unique) – Уникальное название сайта. Обязательное.
- `description` (`String`, default="") – Описание сайта. Необязательное текстовое поле.
- `slug` (`String`, unique) – Уникальный slug (человеко-читаемый идентификатор), используется, например, в URL.
- `status` (`String`, default=SiteStatus.draft, indexed) – Статус сайта (enum):
```python
class SiteStatus(str, Enum):
    draft = "draft"
    published = "published"
    archived = "archived"
```
- `is_navigation_visible` (`Boolean`, default=True) – Показывается ли сайт в навигации.
- `filestorage_root_folder_id` (`UUID`, nullable) – Идентификатор корневой папки файлов (может быть NULL).
- `parent_id` (`UUID`, nullable) – FK на родительский сайт (ON DELETE SET NULL).
- `created_by_id` (`UUID`, nullable) – FK на пользователя, создавшего сайт.
- `updated_by_id` (`UUID`, nullable) – FK на пользователя, который последним редактировал сайт.
#### Особенности:
- ****Иерархия:**** сайты могут быть вложенными, строя древовидные структуры.
- ****Гибкие связи:**** через ServiceObject и Page можно связать с контентом, меню и т.п.
---
### 🔹 Таблица `pages_page`
Представляет сущность страницы, используемую для хранения контента, метаданных, связей и полнотекстового поиска.
#### ВАЖНО:
Принадлежность страницы к сайту определяется через таблицу `sites_serviceobject`, где:
- `ServiceObject.external_id` = `id страницы`
- `ServiceObject.site_id` = `id сайта`
##### Пример SQL-запроса: найти страницы сайта с `id = 45f1ce96-405a-439a-ad12-92e381e34835`
```sql
SELECT *
FROM pages_page AS pp
LEFT JOIN sites_serviceobject AS sso ON sso.external_id = pp.id::TEXT
WHERE sso.site_id = '45f1ce96-405a-439a-ad12-92e381e34835';
```
#### Поля:
- `id` (`UUID`) – Первичный ключ
- `name` (`Text`) – Название страницы
- `slug` (`Text`, unique) – Слаг URL
- `body` (`JSON`) – Контент страницы
- `views_count` (`Integer`) – Кол-во просмотров
- `status` (`PageStatus`, enum) – Статус публикации
- `is_main` (`Boolean`) – Основная страница сайта
- `settings` (`JSONB`) – Настройки отображения страницы
#### Метаданные:
- `created_at` (`DateTime`) – Дата создания
- `created_by_id` (`UUID`) – Пользователь-создатель
- `updated_at` (`DateTime`) – Дата обновления
- `updated_by_id` (`UUID`) – Последний редактор
#### Иерархия и связи:
- `parent_id` – FK на родительскую страницу
---
# 🗂 Сервис "Файловое хранилище"
 # Таблица `StorageObject`
`StorageObject` — это основная модель файлового хранилища, представляющая как файлы, так и папки, с поддержкой версионирования, иерархии, прав доступа, контекста, избранного и т.д.
## 📌 Общие поля
- `id (UUIDField)` — Уникальный идентификатор объекта, используется UUID v4.
- `type (PositiveSmallIntegerField)` — Тип объекта (`Файл` или `Папка`), определяется через enum `StorageObjectType`.
- `name (TextField)` — Название объекта.
- `description (CharField, max_length=255)` — Описание (необязательное поле).
- `deprecated_tags (ArrayField)` — Массив строк-тегов, устаревшая функциональность.
- `categories (ManyToManyField)` — Категории, к которым относится объект.
## 📁 Структура и контекст
- `parent (ForeignKey)` — Родительский объект (`StorageObject`), используется для построения иерархии.
- `context_folder (ForeignKey)` — Папка, определяющая контекст (например, `Blog_{id}`).
- `file_storage_display_type (CharField)` — Тип отображения (`tile`, `list`, и т.д.).
## ⚙️ Метаданные
- `size (PositiveIntegerField)` — Размер файла (в байтах), если это файл.
- `additional (JSONField)` — Произвольные дополнительные данные, включая `context`.
## 👤 Аудит
- `created_by`, `updated_by`, `deleted_by (ForeignKey → User)` — Пользователи, выполнявшие действия.
- `created_at`, `updated_at`, `deleted_at (DateTimeField)` — Соответствующие временные метки.
## 🔄 Версионность
- `version (OneToOneField)` — Связь с последней версией файла (`Version`), если применимо.

**ДОПОЛНИТЕЛЬНО**

Основные таблицы, которые нужны 
- `storage_storageobject`, `storage_version` содержат информацию о файлах и папках. версиях файлов.

`storage_storageobject` - это обьект файлового хранилища. Это может быть как папка, так и файл. Что это за объект можно определить по полю `type`, которое может быть `file`, `folder` (1, 0).

```python
class  StorageObjectType(models.IntegerChoices):
    FOLDER_TYPE = 0, 'Папка'
    FILE_TYPE = 1, 'Файл'
```

В таблице `storage_version` поле `link` содержит ссылку на сам файл. Учитывайте, что может быть несколько версий — используйте последнюю.

**ВАЖНО**

Как определить файл в папке? 
- `storage_storageobject` с типом  `file`(1) у которого в parent_id лежит обьект с типом  `folder`(0). 
- Это значит что данный файл находится в папке, указанной в parent_id.

Как определить принадлежность папки к сайту/странице? 
- У сайта в базе данных есть поле - `filestorage_root_folder_id`. 
- Это рутовая папка данного сайта. К этой папке крепятся все файловые хранилища сайта. 
- Также у обьекта файлового хранилища есть поле site_id по которому можно определить принадлежность обьекта в сайта.

Например, вот пример запроса для получения всех файловых хранилищ сайта c `id='45f1ce96-405a-439a-ad12-92e381e34835'`:

```sql
SELECT child.*
FROM storage_storageobject AS child
INNER JOIN storage_storageobject AS parent ON child.parent_id = parent.id
WHERE parent.site_id = '45f1ce96-405a-439a-ad12-92e381e34835'
    AND parent.type = 0
    AND child.type = 0;
```
Получение всех файлов cайта с `id='45f1ce96-405a-439a-ad12-92e381e34835'`:
```sql
SELECT *
FROM storage_storageobject AS so
WHERE so.site_id = '45f1ce96-405a-439a-ad12-92e381e34835'
    AND so.type = 1;
```
**Важно**

- `storage_storageobject` - представляет собой иерархию, поэтому нужно проходится рекурсивно вниз/вверх чтобы получить все объекты(подпапки/файлы в подпапках)
- Чтобы получить ссылку на файл, нужно приджойнить таблицу `storage_version` и получить поле  `link`

--- 

# 📋 Сервис "Списки"
### 🔹 Таблица `lists_list_row`
Хранит строки списков и данные о создателе и редакторе.
- `created_by_id` (`UUID`) – FK на `users_user.keycloak_id`, может быть NULL
- `updated_by_id` (`UUID`) – FK на `users_user.keycloak_id`, может быть NULL
- `created_at` – Дата создания
- `updated_at` – Дата обновления
### 🔹 Таблица `lists_list_column`
Содержит столбцы списка, включая историю состояний.
- `is_visible` (`Boolean`) – Флаг видимости (default = True)
- `state_history` (`JSONB`) – История состояний (может быть NULL)

---

### 🔹 Таблица `lists_files_file`

Хранит информацию о загруженных файлах.
- `id` – Primary key (автоинкремент)
- `name` – Название файла (обязательное)
- `storage_object_id` (`UUID`) – Уникальный ID объекта хранения (обязателен)
- `file_data` (`JSONB`) – Метаданные (опционально)
- `created_at` – Дата создания (UTC, default = now)
- `updated_at` – Дата обновления (авто)
> Таблица поддерживает расширение структуры благодаря JSONB.