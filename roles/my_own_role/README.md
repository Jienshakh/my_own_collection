Role Name
=========

Роль для создания текстового файла с заданным содержимым.

Requirements
------------

Ansible версии 2.9 или выше. Целевой хост должен иметь права на запись в указанный путь.

Role Variables
--------------

Доступные переменные определены в `defaults/main.yml`:

```yaml
path: "/home/user/"           # Путь для создания файла
content: "Default content"    # Содержимое файла
name: "default.txt"           # Имя файла
```

Пример запуска
---------------

```
- hosts: localhost
  roles:
    - role: jienshakh.my_own_module.my_own_role
```

Автор
---------------
Jienshakh Odinaev
