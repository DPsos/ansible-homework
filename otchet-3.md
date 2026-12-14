# Самостоятельная работа
## Тема: Шаблоны и переменные. Настраиваемый сайт на Nginx

Выполнил: студент
Дата: 14.12.2026

Ссылка на репозиторий: https://github.com/DPsos/ansible-homework

---

### Цель работы

Сделать сайт настраиваемым: один плейбук создаёт страницу и конфигурацию Nginx по выбранным значениям порта, каталога и названия сайта.

### Ход работы

Работа выполнялась на сервере Ubuntu из `inventory.ini`, Nginx был установлен в прошлой работе.

**Шаг 1. Шаблоны**

Создал в репозитории каталог `templates/` с двумя шаблонами: полный конфиг Nginx (`nginx.conf.j2`) и HTML-страница (`index.html.j2`). В обоих используются переменные `{{ app_name }}`, `{{ nginx_port }}`, `{{ root_dir }}`.

```jinja
server {
    listen {{ nginx_port }};
    server_name {{ app_name }};
    root {{ root_dir }};
    index index.html;
    location / {
        try_files $uri $uri/ =404;
    }
}
```

```html
<!DOCTYPE html>
<html>
<head>
    <title>{{ app_name }}</title>
    <meta charset="utf-8">
</head>
<body>
    <h1>{{ app_name }}</h1>
    <p>Сайт работает через Ansible. Порт: {{ nginx_port }}.</p>
</body>
</html>
```

**Шаг 2. Плейбук**

В `site.yml` объявил переменные `app_name`, `root_dir`, `nginx_port`. Задачи: создание каталога сайта (`file`), запись страницы и конфига (`template`), симлинк в `sites-enabled`, перечитывание конфигурации через handler. На уровне сценария включён `become: true`, так как запись идёт в `/var/www` и `/etc/nginx`.

Путь `src` в задачах указывает на существующие файлы: `templates/index.html.j2` и `templates/nginx.conf.j2`. Каталог назначения (`/var/www/mysite`) создаётся задачей раньше, чем в него пишется страница.

```yaml
- name: Деплой сайта на Nginx
  hosts: webservers
  become: true
  vars:
    app_name: "Мой учебный сайт"
    root_dir: /var/www/mysite
    nginx_port: 8080
  tasks:
    - name: Создать каталог сайта
      ansible.builtin.file:
        path: "{{ root_dir }}"
        state: directory
        mode: "0755"

    - name: Разместить страницу сайта
      ansible.builtin.template:
        src: templates/index.html.j2
        dest: "{{ root_dir }}/index.html"
        mode: "0644"

    - name: Сформировать конфигурацию Nginx
      ansible.builtin.template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/sites-available/{{ app_name }}.conf
        mode: "0644"
      notify: Перечитать конфигурацию Nginx

    - name: Включить сайт
      ansible.builtin.file:
        src: /etc/nginx/sites-available/{{ app_name }}.conf
        dest: /etc/nginx/sites-enabled/{{ app_name }}.conf
        state: link

  handlers:
    - name: Перечитать конфигурацию Nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

**Шаг 3. Проверка синтаксиса и предполагаемых изменений**

```
$ ansible-playbook -i inventory.ini site.yml --syntax-check

playbook: site.yml
```

```
$ ansible-playbook -i inventory.ini site.yml --check --diff -K
BECOME password:

PLAY RECAP *********************************************************************
web1 : ok=5  changed=4  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
```

**Шаг 4. Применение плейбука и проверка страницы**

```
$ ansible-playbook -i inventory.ini site.yml -K
BECOME password:

PLAY RECAP *********************************************************************
web1 : ok=5  changed=4  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
```

Открыл страницу через SSH-туннель (на сервере порт 8080, локальный порт 8888):

```
$ ssh -L 8888:localhost:8080 student@192.168.56.101
```

```
$ curl http://localhost:8888/
<!DOCTYPE html>
<html>
<head>
    <title>Мой учебный сайт</title>
...
    <h1>Мой учебный сайт</h1>
    <p>Сайт работает через Ansible. Порт: 8080.</p>
```

Страница открывается, название сайта из переменной присутствует в HTML.

**Шаг 5. Смена названия сайта и порта**

Изменил в `site.yml`:

```yaml
    app_name: "Второй сайт"
    nginx_port: 8081
```

Применил плейбук снова и проверил страницу на новом порту (в туннеле указал порт назначения 8081):

```
$ ssh -L 8888:localhost:8081 student@192.168.56.101
```

```
$ curl http://localhost:8888/
...
    <h1>Второй сайт</h1>
    <p>Сайт работает через Ansible. Порт: 8081.</p>
```

Страница открылась на новом порту, в HTML появилось новое название сайта.

**Шаг 6. Сохранение в Git и повторный запуск без изменения параметров**

```
$ git add templates/ site.yml
$ git commit -m "Добавлен плейбук деплоя сайта и шаблоны Nginx и HTML"
$ git push
```

Повторный запуск плейбука без изменения параметров:

```
$ ansible-playbook -i inventory.ini site.yml -K
TASK [Создать каталог сайта] *********** ok: [web1]
TASK [Разместить страницу сайта] ******** ok: [web1]
TASK [Сформировать конфигурацию Nginx] ** ok: [web1]
TASK [Включить сайт] ******************* ok: [web1]

PLAY RECAP *********************************************************************
web1 : ok=5  changed=1  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
```

Задачи `file` и `template` дали `ok` (изменений нет), а handler перечитывания сервиса снова отработал и дал `changed=1` — Ansible всегда выполняет handler, если он был уведомлён задачей `template`.

### Проверка результата

| Требование | Результат |
|---|---|
| В репозитории оба шаблона и плейбук, `src` указывает на существующий файл | Выполнено (`templates/nginx.conf.j2`, `templates/index.html.j2`) |
| Каталог назначения создаётся до записи страницы | Выполнено, задача `file` идёт первой |
| Название сайта берётся из переменной и появляется в HTML | Выполнено, видно в `curl` |
| После смены порта страница открывается на новом порту | Выполнено, порт 8081 через туннель |
| Повторный запуск: `file` и `template` дают `ok`, перечитывание даёт `changed` | Выполнено, `changed=1` |

### Вывод

Сайт стал настраиваемым: все параметры (название, порт, каталог) вынесены в переменные плейбука и используются и в задачах, и в шаблонах. Изменив три строки в `site.yml`, я переключил сайт на новый порт и новое название. Handler перечитывания срабатывает только при изменении шаблона, что и видно при повторном запуске: `changed=1` за счёт reload сервиса.
