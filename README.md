# Vector Role

Роль Ansible для установки и настройки Vector на Ubuntu 24.04.

Выполняет установку DEB-пакета, настройку конфигурации
через Jinja2 и запуск службы Vector.

## Параметры

| Переменная | Значение | Назначение |
|---|---|---|
| vector_version | 0.62.0 | Версия Vector |
| vector_arch | amd64 | Архитектура |
| vector_config_dir | /etc/vector | Директория конфигурации |
| vector_config_path | /etc/vector/vector.yaml | Файл конфигурации |
| vector_log_interval | 5 | Интервал генерации логов в секундах |

## Пример использования

```yaml
---
- name: Install Vector
  hosts: vector
  become: true
  roles:
    - vector
```

## Зависимости

Дополнительные роли не требуются.
