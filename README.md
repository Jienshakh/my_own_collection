# Коллекция Ansible - jienshakh.my_own_module

Коллекция для создания текстового файла с указанным содержимым на удалённом хосте.

## Установка

```bash
ansible-galaxy collection install git+https://github.com/Jienshakh/my_own_collection.git
```
## Содержимое коллекции

### Модуль `my_own_module`
Модуль создаёт текстовый файл по заданному пути с заданным содержимым.

**Параметры:**
- `path` (обязательный) — путь к директории, где будет создан файл.
- `content` (обязательный) — содержимое файла.
- `name` (опциональный, по умолчанию `"default.txt"`) — имя файла.

**Пример использования в playbook:**
```yaml
---
- hosts: localhost
  roles:
    - name: jienshakh.my_own_module.my_own_role
```

### Роль my_own_role

Роль использует модуль ```my_own_module``` с параметрами по умолчанию.
Переменные по умолчанию ```(defaults/main.yml)```:

```yaml
path: "/home/user/"
content: "Содержимое по умолчанию"
name: "default.txt"
```

### Структура файлов роли:

```
my_own_role/
├── defaults/
│   └── main.yml
├── tasks/
│   └── main.yml
├── tests
│   └── test.yml
└── README.md
```

### Тесты

Коллекция включает тестовый playbook ```(roles/my_own_role/tests/test.yml)``` для проверки работы роли.

### Идемпотентность

Модуль проверяет существование файла и его содержимое. Изменение (changed) происходит только если файл не существует или его содержимое отличается.
