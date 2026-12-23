# Автоматизация настройки Linux-серверов с Ansible

Учебный проект для автоматизации развёртывания сайта на двух виртуальных машинах Ubuntu в VirtualBox. Ansible запускается на хосте и управляет VM по SSH.

## Архитектура

- **Хост Ubuntu** — управляющий узел Ansible.
- **`proxy`** — виртуальная машина с Nginx, принимает HTTP-запросы и проксирует их на веб-сервер.
- **`web`** — виртуальная машина с Docker и контейнером учебного сайта.

### Учебная сеть

У каждой VM два сетевых адаптера:

1. **NAT** — исходящий доступ в интернет для установки обновлений и пакетов.
2. **Host-only** — связь между хостом и VM, а также между VM; входящие соединения из внешней сети не требуются.

Host-only-сеть VirtualBox: `vboxnet0`, подсеть `192.168.56.0/24`.

| Узел | Host-only IP | Роль |
|---|---:|---|
| Хост | `192.168.56.1` | Ansible, SSH-клиент, HTTP-проверка |
| `proxy` | `192.168.56.10` | Nginx |
| `web` | `192.168.56.11` | Docker и сайт |

На Host-only-интерфейсах VM не назначается шлюз по умолчанию: интернет-трафик идёт через NAT. На обеих VM NAT-интерфейс `enp0s3` получил адрес `10.0.2.15` по DHCP, Host-only-интерфейс `enp0s8` настроен статически через Netplan (`/etc/netplan/60-hostonly.yaml`), права на файл ограничены (`chmod 600`). С хоста проверена связь с обоими Host-only IP.

### План ресурсов VM

| Имя VM в VirtualBox | Hostname Ubuntu | Пользователь Ubuntu для SSH | Имя в Ansible inventory | CPU | RAM | Диск |
|---|---|---|---|---:|---:|---:|
| `proxy` | `proxy-vm` | `proxy_vm` | `proxy` | 2 vCPU | 2 GB | 20 GB, динамический |
| `web` | `web` | `web` | `web` | 2 vCPU | 2 GB | 20 GB, динамический |

Имя VM в интерфейсе VirtualBox, hostname Ubuntu, имя пользователя и имя узла в Ansible — независимые значения. Для первой VM используем `proxy` в VirtualBox, `proxy-vm` как hostname, `proxy_vm` для SSH-входа и `proxy` как имя узла в inventory. Ansible подключится к IP-адресу, поэтому hostname не обязан совпадать с именем узла. Пользователь должен иметь права `sudo`.

Гостевая ОС: Ubuntu Server 24.04.5 LTS (ISO `ubuntu-24.04.5-live-server-amd64.iso`).

## Доступ по SSH и Ansible

Ansible установлен на хосте. Для учебного стенда создан отдельный SSH-ключ `~/.ssh/ansible_lab`; публичная часть установлена на обе VM, приватный ключ остаётся на хосте и не добавляется в Git. SSH-вход без пароля проверен для пользователей `proxy_vm` и `web`.

На обеих VM установлен `openssh-sftp-server`, а SFTP-подключение проверено отдельно. Это нужно Ansible для передачи временных файлов и модулей на управляемые узлы.

В локальном inventory `inventories/lab.ini` описаны группы `proxy` и `web`, их адреса и SSH-пользователи. Этот файл содержит локальную конфигурацию стенда и исключён из Git. В репозитории будет храниться только `inventories/lab.ini.example`; после клонирования его можно скопировать:

```bash
cp inventories/lab.ini.example inventories/lab.ini
```

В `ansible.cfg` заданы путь к локальному inventory и приватному SSH-ключу. Проверить распознанные группы и узлы можно командами:

```bash
ansible-inventory --graph
ansible all -m ping
```

Модуль Ansible `ping` проверяет SSH-доступ и возможность выполнить Python-модуль на узле; это не ICMP ping. Для проверки выполнения команды с правами root запускайте проверку отдельно для каждой VM, поскольку у пользователей разные sudo-пароли:

```bash
ansible web-node -m command -a 'id' -b -K
ansible proxy-node -m command -a 'id' -b -K
```

Параметр `-b` включает повышение привилегий через sudo, а `-K` интерактивно запрашивает sudo-пароль. Пароли не хранятся в файлах проекта.

## Структура проекта

```text
.
├── ansible.cfg
├── inventories/
│   ├── lab.ini.example      # пример inventory для групп proxy и web
│   └── lab.ini              # локальный inventory, не хранится в Git
├── playbooks/
│   ├── group_vars/
│   │   └── all.yml          # общие переменные: версия, порты
│   └── site.yml             # общий playbook для web, proxy и проверки
└── roles/
    ├── web/
    │   ├── defaults/main.yml
    │   ├── tasks/main.yml
    │   └── templates/index.html.j2
    └── proxy/
        ├── defaults/main.yml
        ├── handlers/main.yml
        ├── tasks/main.yml
        └── templates/lab-site.conf.j2
```

## Роли и playbook

`playbooks/site.yml` содержит три play:

1. **Configure web server** (`hosts: web`) — применяет роль `web`.
2. **Configure proxy server** (`hosts: proxy`) — применяет роль `proxy`.
3. **Verify site through proxy** (`hosts: proxy`) — выполняет GET-запрос на `127.0.0.1` через Nginx и проверяет код ответа `200` и наличие на странице строки `Версия: <strong>{{ site_version }}</strong>`.

Каждый play с `become: true` содержит свой `vars_prompt` для переменной `ansible_become_password`, поэтому Ansible запрашивает sudo-пароль отдельно для `web` и для `proxy` — это нужно, потому что пароли пользователей `web` и `proxy_vm` разные. При запуске не используется `-K`: он запрашивает один пароль на все хосты.

### Роль `web`

- Устанавливает пакеты `docker.io` и `python3-docker` (Docker SDK для модуля `community.docker.docker_container`).
- Включает и запускает службу `docker`.
- Создаёт каталог `/opt/lab-site` и генерирует в нём `index.html` из шаблона `index.html.j2`: версия сайта (`site_version`) и имя сервера (`ansible_facts['hostname']`).
- Запускает контейнер `nginx:1.28-alpine` с политикой `unless-stopped`, портом `8080:80` и каталогом `/opt/lab-site`, смонтированным в `/usr/share/nginx/html` только на чтение.

Каталог монтируется целиком, а не отдельный файл: при обновлении `index.html` Ansible заменяет файл (другой inode), и контейнер видит новый файл без пересоздания.

### Роль `proxy`

- Устанавливает пакет `nginx`.
- Включает и запускает службу `nginx`.
- Генерирует `/etc/nginx/sites-available/lab-site.conf` из шаблона `lab-site.conf.j2`: в конфиг подставляются порт прокси (`proxy_http_port`), адрес и порт бэкенда (`proxy_backend_host`, `proxy_backend_port` → `site_port`).
- Создаёт симлинк в `/etc/nginx/sites-enabled/lab-site.conf` и удаляет `/etc/nginx/sites-enabled/default`.
- На изменения конфига вызывает handler `Validate Nginx configuration` (`nginx -t`), который только при успехе уведомляет handler `Reload Nginx` (`state: reloaded`). Если проверка не прошла, playbook падает, а работающий Nginx не перезагружается.

### Переменные

Общие переменные лежат в `playbooks/group_vars/all.yml`:

```yaml
site_version: "1.0.0"
site_port: 8080
proxy_http_port: 80
```

Версию можно изменить на один запуск без правки файлов:

```bash
ansible-playbook playbooks/site.yml -e "site_version=1.1.0"
```

Чтобы версия сохранилась, измени `site_version` в `playbooks/group_vars/all.yml`.

## Запуск

Из корня проекта:

```bash
ansible-playbook playbooks/site.yml --syntax-check
ansible-playbook playbooks/site.yml
```

При запуске Ansible запросит sudo-пароль для `web`, затем для `proxy_vm`. Ожидаемый результат на уже настроенном стенде: `changed=0` на обоих узлах и успешная HTTP-проверка через прокси.

Проверка вручную:

```bash
curl http://192.168.56.10/
```

## Результаты проверок

- **Первый запуск:** на `web-node` установлены Docker и `python3-docker`, создан контейнер `lab-site`; на `proxy-node` установлен Nginx, создан конфиг и симлинк, удалён `default`. Handler'ы `Validate Nginx configuration` и `Reload Nginx` выполнены. HTTP-проверка через прокси прошла: HTTP 200, версия `1.0.0`, сервер `web`.
- **Повторный запуск:** `changed=0` на `web-node` и `proxy-node`, handlers не запускались, HTTP-проверка прошла.
- **Смена версии** (`-e "site_version=1.1.0"`): на `web-node` изменился только `Render site page` (`changed=1`), на `proxy-node` — `changed=0`, то есть конфиг Nginx не менялся; `curl http://192.168.56.10/` вернул страницу с версией `1.1.0` и сервером `web`.
- **Запуск без `-e`:** страница вернулась к версии `1.0.0` из `group_vars/all.yml`; `proxy-node` — `changed=0`, HTTP-проверка прошла.
- **Проверка `nginx -t` до reload:** при ошибке в шаблоне (например, `listen [::]80` вместо `listen [::]:80`) handler валидации падал до перезагрузки, а старый Nginx продолжал работать.

## Цели и критерии готовности

- [x] Хост подключается по SSH к обеим VM.
- [x] В inventory Ansible определены группы `proxy` и `web`.
- [x] Роль `web` устанавливает Docker и запускает сайт в контейнере.
- [x] Версия сайта задаётся переменной и отображается на странице вместе с именем сервера.
- [x] Роль `proxy` устанавливает Nginx и формирует его конфигурацию из Jinja2-шаблона.
- [x] Конфигурация Nginx проверяется до применения; reload выполняется только при изменении конфигурации.
- [x] Playbook выполняет HTTP-проверку через прокси: проверяет код ответа и ожидаемую версию сайта.
- [x] Повторный запуск без изменений идемпотентен: `changed=0` на обоих узлах.
- [x] README содержит инструкции по подготовке, запуску и проверке стенда.
- [x] В репозитории нет секретов, приватных ключей и локальных файлов виртуальных машин.

## План работ

1. Зафиксировать требования и подготовить Git-репозиторий.
2. Создать две Ubuntu Server VM в VirtualBox и настроить учебную сеть.
3. Настроить SSH и Ansible на хосте.
4. Создать структуру проекта, inventory и роли.
5. Реализовать роль `web`.
6. Реализовать роль `proxy`.
7. Собрать playbook и HTTP-проверку.
8. Проверить идемпотентность, обновление версии и исправление конфигурации.
9. Оформить инструкции, результаты проверок и материалы для отчёта.

## Статус

- [x] Зафиксированы требования, архитектура и критерии готовности.
- [x] Создана Host-only-сеть `vboxnet0` (`192.168.56.1/24`) на хосте.
- [x] Созданы две VM Ubuntu Server 24.04.5 LTS; настроены NAT и Host-only адреса `192.168.56.10/24` (`proxy`) и `192.168.56.11/24` (`web`).
- [x] Установлен отдельный SSH-ключ стенда и проверен вход на обе VM.
- [x] Ansible установлен на хосте; inventory и проверка Ansible-доступа к обеим VM работают.
- [x] Проверено повышение привилегий через sudo отдельно на обеих VM.
- [x] Создана структура проекта и реализованы роли `web` и `proxy`.
- [x] Playbook `playbooks/site.yml` настроил оба узла и прошёл HTTP-проверку через прокси.
- [x] Повторный запуск дал `changed=0` на обоих узлах.
- [x] Проверено изменение версии сайта через `site_version`: страница обновляется, конфиг Nginx не меняется.
- [x] README дополнен инструкциями по запуску и результатами проверок.
