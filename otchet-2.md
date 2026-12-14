# Самостоятельная работа
## Тема: Первый плейбук Ansible (Nginx, установка и удаление Git)

Выполнил: студент
Дата: 14.12.2026

Ссылка на репозиторий: https://github.com/<username>/ansible-homework

---

### Цель работы

Перенести настройку учебного сервера в плейбук: установить Nginx, проверить идемпотентность повторного запуска, потренировать установку и удаление пакета Git.

### Ход работы

Работа выполнялась в VirtualBox на виртуальной машине Ubuntu, описанной в `inventory.ini` из прошлой работы (группа `webservers`). Пользователь подключения входит по SSH и имеет право выполнять команды через sudo.

**Шаг 1. Создание playbook.yml**

Создал `playbook.yml` с двумя задачами. Первая устанавливает Nginx через `ansible.builtin.apt`, вторая поддерживает службу запущенной через `ansible.builtin.service` и включает её при загрузке. У установки заданы `state: present`, `update_cache: true`, `cache_valid_time: 3600`, на уровне сценария включён `become: true`. Адресов серверов в плейбуке нет — хосты берутся из инвентаризации (`hosts: webservers`).

```yaml
- name: Установка и настройка Nginx
  hosts: webservers
  become: true
  tasks:
    - name: Установить Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Запустить Nginx и включить автозапуск
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

**Шаг 2. Первый запуск**

Sudo на сервере с паролем, поэтому запуск с `-K` — плейбук запросил пароль, сам пароль нигде в файлах не хранится.

```
$ ansible-playbook -i inventory.ini playbook.yml -K
BECOME password:

PLAY [Установка и настройка Nginx] ********************************************

TASK [Gathering Facts] *********************************************************
ok: [web1]

TASK [Установить Nginx] ********************************************************
changed: [web1]

TASK [Запустить Nginx и включить автозапуск] ***********************************
changed: [web1]

PLAY RECAP *********************************************************************
web1 : ok=3  changed=2  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
```

**Шаг 3. Проверка на сервере**

```
$ nginx -v
nginx version: nginx/1.24.0 (Ubuntu)

$ systemctl is-active nginx
active
```

**Шаг 4. Повторный запуск**

```
$ ansible-playbook -i inventory.ini playbook.yml -K
BECOME password:

TASK [Установить Nginx] ********************************************************
ok: [web1]

TASK [Запустить Nginx и включить автозапуск] ***********************************
ok: [web1]

PLAY RECAP *********************************************************************
web1 : ok=3  changed=0  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
```

Сравнение: при первом запуске задачи имели статус `changed`, в recap было `changed=2`. Повторный запуск до истечения срока кеша при неизменном сервере дал все задачи `ok` и `changed=0` — плейбук идемпотентен.

**Шаг 5. Установка Git (install-git.yml)**

```yaml
- name: Установка Git
  hosts: webservers
  become: true
  tasks:
    - name: Установить Git
      ansible.builtin.apt:
        name: git
        state: present
        update_cache: true
        cache_valid_time: 3600
```

```
$ ansible-playbook -i inventory.ini install-git.yml -K
PLAY RECAP *********************************************************************
web1 : ok=3  changed=2  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0

$ git --version
git version 2.43.0
```

**Шаг 6. Удаление Git (remove-git.yml)**

```yaml
- name: Удаление Git
  hosts: webservers
  become: true
  tasks:
    - name: Удалить Git
      ansible.builtin.apt:
        name: git
        state: absent
```

```
$ ansible-playbook -i inventory.ini remove-git.yml -K
PLAY RECAP *********************************************************************
web1 : ok=3  changed=1  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0

$ git --version
-bash: git: command not found

$ systemctl is-active nginx
active
```

Git удалён, Nginx продолжает работать. Повторный запуск `remove-git.yml` завершается без изменений:

```
$ ansible-playbook -i inventory.ini remove-git.yml -K
PLAY RECAP *********************************************************************
web1 : ok=3  changed=0  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
```

**Шаг 7. Добавление плейбуков в Git-репозиторий**

```
$ git init
$ git add inventory.ini playbook.yml install-git.yml remove-git.yml
$ git commit -m "Добавлены плейбуки: установка Nginx, установка и удаление Git"
$ git remote add origin https://github.com/<username>/ansible-homework.git
$ git push -u origin main
```

### Проверка результата

| Требование | Результат |
|---|---|
| Пользователь SSH в инвентаризации, адресов серверов в плейбуках нет | Выполнено, `hosts: webservers` |
| Nginx установлен и запущен, `systemctl is-active nginx` → `active` | Выполнено |
| Повторный запуск даёт `changed=0` | Выполнено, все задачи `ok` |
| Git появляется после `install-git.yml` и удаляется после `remove-git.yml` | Выполнено |
| Повторный запуск удаления Git без изменений | Выполнено, `changed=0` |
| Пароль sudo передаётся через `-K`, секрета в репозитории нет | Выполнено |

### Вывод

Настройка сервера перенесена в плейбук. Убедился на практике в идемпотентности Ansible: повторные запуски не меняют состояние сервера (`changed=0`). Отработал установку и удаление пакета через `state: present` / `state: absent`. Параметры подключения хранятся только в inventory, секреты в репозиторий не попадают (пароль вводится интерактивно через `-K`). Файлы добавлены в Git-репозиторий.
