# Publishing jsonbox-postman

Этот файл фиксирует, как обновлять публичную Postman-коллекцию JsonBox и зеркала, чтобы не вспоминать процесс вручную.

## Источник правды

Основная рабочая копия файлов коллекции:

```
www/jsonbox.ru/jsonbox-postman/
```

В ней должны лежать:

```
JsonBox_API_postman_collection.json
README.md
LICENSE
examples/quickstart.md
PUBLISHING.md
```

Публичный файл для скачивания с сайта:

```
www/jsonbox.ru/JsonBox_API_postman_collection.json
```

Он должен совпадать с:

```
www/jsonbox.ru/jsonbox-postman/JsonBox_API_postman_collection.json
```

## Публичные URL

Сайт:

```
https://jsonbox.ru/JsonBox_API_postman_collection.json
```

Внешние репозитории:

```
https://github.com/JsonBox/jsonbox-postman
https://gitflic.ru/project/jsonbox/jsonbox-postman
https://gitverse.ru/jsonbox/jsonbox-postman
```

Git remotes для отдельной рабочей копии репозитория:

```
github  https://github.com/JsonBox/jsonbox-postman.git
gitflic https://gitflic.ru/project/jsonbox/jsonbox-postman.git
gitverse https://gitverse.ru/jsonbox/jsonbox-postman.git
```

## Что хранится не в git-коммитах

На каждой площадке отдельно проверяются настройки репозитория:

- публичная видимость;
- default branch: `main`;
- краткое описание репозитория;
- topics/tags, если используются;
- README отображается корректно;
- лицензия MIT определяется площадкой;
- ссылка на JsonBox.ru в описании или README;
- зеркала GitFlic/GitVerse не отстают от GitHub.

Рекомендуемое описание:

```
Postman collection for JsonBox.ru API: JSON storage, settings, API key management and Pages examples.
```

Русский вариант для площадок, где удобнее по-русски:

```
Postman-коллекция для JsonBox.ru API: хранение JSON, настройки, управление API-ключами и примеры Pages.
```

## Перед публикацией

1. Проверить JSON коллекции:

```
python3 -m json.tool www/jsonbox.ru/jsonbox-postman/JsonBox_API_postman_collection.json >/tmp/jsonbox-postman.json
```

2. Проверить, что коллекция использует заголовки авторизации:

```
rg -n "Authorization|Bearer|api_key" www/jsonbox.ru/jsonbox-postman/JsonBox_API_postman_collection.json
```

3. Проверить, что публичный файл на сайте совпадает с файлом в папке репозитория:

```
cmp www/jsonbox.ru/JsonBox_API_postman_collection.json www/jsonbox.ru/jsonbox-postman/JsonBox_API_postman_collection.json
```

4. Проверить README на мусор от генерации:

```
rg -n "filecite|turn0file|могу сразу собрать zip" www/jsonbox.ru/jsonbox-postman/README.md
```

Команда выше должна ничего не найти.

## Публикация

Публикацию удобнее делать из отдельной нормальной git-копии `jsonbox-postman`, а не из корня всего сайта.

## Доступы для push

Рекомендуемый вариант - SSH с отдельным ключом под публикацию `jsonbox-postman`.

Создать отдельный ключ:

```
ssh-keygen -t ed25519 -C "jsonbox-postman-publish" -f ~/.ssh/jsonbox_postman_ed25519
```

Публичный ключ для добавления на площадки:

```
cat ~/.ssh/jsonbox_postman_ed25519.pub
```

Добавлять нужно именно `.pub`-файл. Приватный ключ `~/.ssh/jsonbox_postman_ed25519` никуда не вставлять и никому не отправлять.

Где добавить публичный ключ:

- GitHub: profile picture -> Settings -> SSH and GPG keys -> New SSH key.
- GitFlic: настройки профиля -> Ключи -> SSH-ключи.
- GitVerse: настройки профиля -> SSH-ключи.

Если площадка предлагает deploy key для конкретного репозитория, можно использовать deploy key с правом записи. Если такой опции нет или неудобно настраивать, добавлять ключ в профиль аккаунта, который имеет write-доступ к репозиторию `jsonbox-postman`.

Чтобы не ломать другие GitHub-ключи на этой машине, лучше использовать SSH host aliases:

```
Host github-jsonbox
  HostName github.com
  User git
  IdentityFile ~/.ssh/jsonbox_postman_ed25519
  IdentitiesOnly yes

Host gitflic-jsonbox
  HostName gitflic.ru
  User git
  IdentityFile ~/.ssh/jsonbox_postman_ed25519
  IdentitiesOnly yes

Host gitverse-jsonbox
  HostName gitverse.ru
  User git
  IdentityFile ~/.ssh/jsonbox_postman_ed25519
  IdentitiesOnly yes
```

Тогда remotes в publish-копии должны быть такими:

```
git remote set-url origin git@github-jsonbox:JsonBox/jsonbox-postman.git
git remote set-url gitflic git@gitflic-jsonbox:jsonbox/jsonbox-postman.git
git remote set-url gitverse git@gitverse-jsonbox:jsonbox/jsonbox-postman.git
```

Проверка доступа перед push:

```
ssh -T git@github-jsonbox
ssh -T git@gitflic-jsonbox
ssh -T git@gitverse-jsonbox
```

GitHub обычно отвечает текстом вида "successfully authenticated" и при этом может вернуть exit code 1, потому что shell-доступ не предоставляется. Это нормально для GitHub; главное, чтобы не было `Permission denied (publickey)`.

HTTPS-токены тоже возможны, но менее удобны для этой задачи: нужно создавать отдельный токен на каждой площадке, давать ему write-доступ к репозиторию и аккуратно хранить его в credential manager. Токены не вставлять в README, команды, историю shell или переписку.

Пример подготовки отдельной копии:

```
git clone https://github.com/JsonBox/jsonbox-postman.git /tmp/jsonbox-postman-publish
cd /tmp/jsonbox-postman-publish
git remote add gitflic https://gitflic.ru/project/jsonbox/jsonbox-postman.git
git remote add gitverse https://gitverse.ru/jsonbox/jsonbox-postman.git
```

Дальше скопировать актуальные файлы из `www/jsonbox.ru/jsonbox-postman/`, сделать один коммит и отправить во все зеркала:

```
git status
git add JsonBox_API_postman_collection.json README.md LICENSE examples/quickstart.md PUBLISHING.md
git commit -m "Update Postman collection auth headers"
git push github main
git push gitflic main
git push gitverse main
```

## Проверка зеркал

После push проверить, что все площадки смотрят на один HEAD:

```
git ls-remote https://github.com/JsonBox/jsonbox-postman.git HEAD
git ls-remote https://gitflic.ru/project/jsonbox/jsonbox-postman.git HEAD
git ls-remote https://gitverse.ru/jsonbox/jsonbox-postman.git HEAD
```

Проверить, что GitHub raw больше не содержит старый способ в коллекции:

```
curl -L -sS https://raw.githubusercontent.com/JsonBox/jsonbox-postman/main/JsonBox_API_postman_collection.json | rg -n "Authorization|Bearer|action=get&api_key|YOUR_FULL_API_KEY"
```

## Zip-архив

`www/jsonbox.ru/jsonbox-postman.zip` не должен быть старой ручной копией.

Если zip нужен, пересобирать его только из актуальной папки `www/jsonbox.ru/jsonbox-postman/`. Если прямой ссылки на zip нет, безопаснее убрать его из webroot, чтобы не раздавать устаревшую коллекцию.
