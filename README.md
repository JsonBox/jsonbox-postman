# JsonBox — Postman collection

Коллекция Postman для работы с [JsonBox](https://jsonbox.ru) — REST API для хранения JSON и документов JsonBox Memory с поддержкой MCP.

---

## Содержание репозитория

```
jsonbox-postman/
├─ examples/
│  └─ quickstart.md
├─ JsonBox_API_postman_collection.json
├─ LICENSE
├─ PUBLISHING.md
└─ README.md
```

---

## Быстрый старт

1. Скачайте файл `JsonBox_API_postman_collection.json` (в этом репозитории он уже есть).
2. Откройте Postman (или Insomnia / Hoppscotch) → **Import** → выберите файл `JsonBox_API_postman_collection.json`.
3. Создайте локальное окружение и заполните только нужные переменные. Не публикуйте секреты и не экспортируйте их в общие окружения.
4. Отправляйте запросы по одному. В коллекции есть удаление, отзыв доступа и перегенерация основного ключа. Не запускайте её целиком.

## Переменные Postman

| Переменная | Значение |
|---|---|
| `api_key` | Основной ключ: классический API и управление доступом Memory |
| `api_key_read_only` | Только ключ `ro_…` для JsonBox Pages |
| `memory_token` | Дополнительный ключ для документов REST v2 и MCP |
| `key_id` | Числовой id из списка ключей |
| `prefix`, `document_name` | Например, `project/` и `project/status.md` |
| `document_version` | Последняя версия из чтения или записи |
| `recipient_public_id` | Публичный адрес дополнительного ключа другого аккаунта (`jbp_…`) |
| `share_id` | ID разрешения (`sh_…`, без @) |

## JsonBox Memory

Подтвердите email. В папке «Memory · Ключи» выдайте ключ проекта. Сохраните `token` из ответа один раз в `memory_token`. Проверьте доступ через «Memory · Документы» → «Доступ и квоты». При смене прав PATCH сохраняет token, при отзыве отключаются зависимые подключения.

В папке «Memory · Общий доступ» владелец открывает часть документов получателю по его public_id. Запрос списка от имени получателя выполняется **его дополнительным ключом**, остальные запросы в этой папке требуют соответствующего основного ключа.

Папка «Memory · MCP» содержит прямые вызовы инструментов с Bearer. Начните с `memory_help` и `memory_stats`. Адрес для подключения клиента: `https://jsonbox.ru/mcp`.

[Примеры в Postman](examples/quickstart.md) · [Инструкция, OAuth, права доступа и команды curl](https://jsonbox.ru/memory/)

Для API-запросов коллекция передаёт ключ через заголовок `Authorization: Bearer {{api_key}}`.
Старый query-параметр `api_key` для GET-запросов поддерживается сервером для совместимости, но deprecated.

---

## Ключевые запросы (коротко)

### Сохранить данные
```
POST https://jsonbox.ru/api.php?action=store
Content-Type: application/json
Authorization: Bearer {{api_key}}

{
  "data": {"example": true}
}
```

### Получить данные
```
GET https://jsonbox.ru/api.php?action=get
Authorization: Bearer {{api_key}}
```

### Удалить данные
```
DELETE https://jsonbox.ru/api.php?action=delete
Authorization: Bearer {{api_key}}
```

### Настройки
- Получить все настройки:
```
GET https://jsonbox.ru/api.php?action=get_settings
Authorization: Bearer {{api_key}}
```
- Изменить настройку (например, включить/выключить веб-отображение или поставить тему):
```
POST https://jsonbox.ru/api.php?action=set_setting
Content-Type: application/json
Authorization: Bearer {{api_key}}

{
  "setting_name": "web_display_enabled",
  "setting_value": "false"
}
```

### Перегенерировать ключ
```
POST https://jsonbox.ru/api.php?action=regenerate_key
Authorization: Bearer {{api_key}}
```

### Просмотр как веб-страницы (Pages)
```
https://jsonbox.ru/page.php?key=ro_YOUR_READ_ONLY_KEY&page=PAGE_SLUG
```
- `page` — необязательный параметр; если не указан — показывается первая страница из массива `pages`.
- Обязательно используйте ключ `ro_...` (read-only). Полный ключ для этой операции не используется/не поддерживается по соображениям безопасности.

---

## Raw import

Коллекцию можно импортировать напрямую по raw URL:

```
https://raw.githubusercontent.com/JsonBox/jsonbox-postman/main/JsonBox_API_postman_collection.json
```

---

## Как обновлять коллекцию

1. Вносите изменения локально в Postman.
2. Экспортируйте коллекцию в формате JSON.
3. Обновите файл `JsonBox_API_postman_collection.json` в репозитории и сделайте коммит с заметкой, что изменилось (новые endpoints / параметры).
4. По желанию добавьте changelog в README с ссылкой на релиз.

---

## Лицензия

Файлы в этом репозитории можно распространять — в репозитории присутствует лицензия MIT (файл `LICENSE`).
