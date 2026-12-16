# Практическая работа № 11 — Ansible

Управление конфигурацией `devops-vm` (Ubuntu Server 24.04, `192.168.56.101`) и
развёртывание образа из практической работы № 10.

## Состав

- `ansible.cfg` — inventory по умолчанию (`prod.ini`), `force_handlers = True`.
- `requirements.yml` — коллекции `ansible.posix`, `community.docker`, `community.general`.
- `inventory/bootstrap.ini` — первичный доступ от `student` по паролю.
- `inventory/prod.ini` — последующие запуски от `devops` по ключу `~/.ssh/devops_vm`.
- `group_vars/all.yml` — образ, полный SHA (`app_tag`) и параметры контейнера.
- `site.yml` — роли `base`, `ssh`, `nginx`, `app`.
- `verify.yml` — read-only аудит SSH, контейнера и `/health`.

## Запуск

```bash
cd pr11/ansible
ansible-galaxy collection install -r requirements.yml

# первичная настройка чистой VM
ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass

# повторный запуск: ожидается changed=0
ansible-playbook site.yml

# аудит без изменений
ansible-playbook verify.yml
```

Пароли и закрытые ключи в репозиторий не добавляются: bootstrap-пароль вводится
интерактивно, открытый ключ читается с управляющего узла через `lookup('file', ...)`.

Роль `app` публикует контейнер только на `127.0.0.1:5000`; внешний доступ идёт через
Nginx на порту 80.
