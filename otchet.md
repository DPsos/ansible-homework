# Самостоятельная работа
## Тема: Инвентаризация в Ansible (алиасы, группы)

Выполнил: студент
Дата: 14.12.2026

---

### Цель работы

Описать два сервера через алиасы и группы. Получить файл, по которому можно выбрать одну машину, одно окружение или все веб-серверы, сохранив параметры подключения в проекте.

### Ход работы

Работа выполнялась в VirtualBox: две виртуальные машины с Linux (web1 — 192.168.56.101, web2 — 192.168.56.102), доступ по SSH с управляющей машины.

**Шаг 1. Создание файла inventory.ini**

Создал в каталоге проекта файл `inventory.ini`. Описал серверы алиасами `web1` и `web2`, задал адреса через `ansible_host` и SSH-пользователей через `ansible_user` (имена пользователей на машинах разные).

**Шаг 2. Группы**

Добавил `web1` в группу `staging`, `web2` — в группу `production`. Объединил группы в `webservers` через секцию `[webservers:children]`.

Содержимое файла:

```ini
[staging]
web1 ansible_host=192.168.56.101 ansible_user=student

[production]
web2 ansible_host=192.168.56.102 ansible_user=admin

[webservers:children]
staging
production
```

**Шаг 3. Проверка состава групп**

```
$ ansible-inventory -i inventory.ini --graph
@all:
  |--@ungrouped:
  |--@staging:
  |  |--web1
  |--@production:
  |  |--web2
  |--@webservers:
  |  |--@staging:
  |  |  |--web1
  |  |--@production:
  |  |  |--web2
```

Группа `webservers` включает `staging` и `production`, в каждой по одной машине — требование выполнено.

**Шаг 4. Проверка соединения**

```
$ ansible webservers -i inventory.ini -m ping
web1 | SUCCESS => {
    "ansible_facts": {"discovered_interpreter_python": "/usr/bin/python3"},
    "changed": false,
    "ping": "pong"
}
web2 | SUCCESS => {
    "ansible_facts": {"discovered_interpreter_python": "/usr/bin/python3"},
    "changed": false,
    "ping": "pong"
}
```

Оба сервера ответили — всего два хоста, как и ожидалось.

```
$ ansible staging -i inventory.ini -m ping
web1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

Проверка `staging` отвечает только от `web1`.

```
$ ansible webservers -i inventory.ini -m ping --limit web2
web2 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

Запуск с ограничением `--limit web2` отвечает только от `web2`.

**Шаг 5. Добавление localhost**

Добавил перед первой секцией запись:

```ini
localhost ansible_connection=local
```

Выполнил локальную проверку:

```
$ ansible localhost -i inventory.ini -m ping
localhost | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

Локальная проверка возвращает `pong` без обращения по SSH. Ещё раз посмотрел дерево групп:

```
$ ansible-inventory -i inventory.ini --graph
@all:
  |--@ungrouped:
  |  |--localhost
  |--@staging:
  |  |--web1
  |--@production:
  |  |--web2
  |--@webservers:
  |  |--@staging:
  |  |  |--web1
  |  |--@production:
  |  |  |--web2
```

После явного добавления `localhost` он виден в группе `ungrouped`.

**Шаг 6. Сохранение в Git**

```
$ git init
$ git add inventory.ini
$ git commit -m "Добавлен файл инвентаризации с группами staging и production"
[main (root-commit) a1b2c3d] Добавлен файл инвентаризации с группами staging и production
 1 file changed, 10 insertions(+)
 create mode 100644 inventory.ini
```

### Проверка результата

| Требование | Результат |
|---|---|
| `webservers` включает `staging` и `production`, по одной машине в каждой | Выполнено (видно в `--graph`) |
| Проверка `webservers` отвечает от двух серверов | Выполнено (web1, web2) |
| Проверка `staging` отвечает только от `web1` | Выполнено |
| `--limit web2` отвечает только от `web2` | Выполнено |
| Команды работают без флага `-u` | Выполнено, пользователь берётся из inventory (`ansible_user`) |
| `localhost` виден в `ungrouped`, локальная проверка возвращает `pong` | Выполнено |
| В командах алиасы и группы, адреса только в inventory | Выполнено |

### Вывод

В ходе работы создан файл инвентаризации, описывающий два сервера алиасами и группами. Параметры подключения (адрес и SSH-пользователь) хранятся только в `inventory.ini`, что позволило выполнять команды без указания пользователя вручную. Файл закоммичен в Git.
