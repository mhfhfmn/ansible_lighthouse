# Домашнее задание к занятию 3 «Использование Ansible»

## Подготовка к выполнению

1. Подготовьте в Yandex Cloud три хоста: для `clickhouse`, для `vector` и для `lighthouse`.
2. Репозиторий LightHouse находится [по ссылке](https://github.com/VKCOM/lighthouse).

## Основная часть

1. Допишите playbook: нужно сделать ещё один play, который устанавливает и настраивает LightHouse.
2. При создании tasks рекомендую использовать модули: `get_url`, `template`, `yum`, `apt`.
3. Tasks должны: скачать статику LightHouse, установить Nginx или любой другой веб-сервер, настроить его конфиг для открытия LightHouse, запустить веб-сервер.
4. Подготовьте свой inventory-файл `prod.yml`.
5. Запустите `ansible-lint site.yml` и исправьте ошибки, если они есть.
6. Попробуйте запустить playbook на этом окружении с флагом `--check`.
7. Запустите playbook на `prod.yml` окружении с флагом `--diff`. Убедитесь, что изменения на системе произведены.
8. Повторно запустите playbook с флагом `--diff` и убедитесь, что playbook идемпотентен.
9. Подготовьте README.md-файл по своему playbook. В нём должно быть описано: что делает playbook, какие у него есть параметры и теги.
10. Готовый playbook выложите в свой репозиторий, поставьте тег `08-ansible-03-yandex` на фиксирующий коммит, в ответ предоставьте ссылку на него.

---

### Как оформить решение задания

Выполненное домашнее задание пришлите в виде ссылки на .md-файл в вашем репозитории.

---


### Решение

1. [inventory файл](https://github.com/mhfhfmn/ansible_lightehouse/blob/master/playbook/inventory/prod.yml)

2. Результат выполнения `ansible-playbook -i inventory/prod.yml site.yml --tag lighthouse`

![screen1](https://github.com/mhfhfmn/ansible_lighthouse/blob/master/img/screen1.jpg)


5. Результат выполнения `ansible-lint site.yml`

![screen3](https://github.com/mhfhfmn/ansible_lighthouse/blob/master/img/screen2.jpg)


6. Результат выполнения `ansible-playbook -i inventory/prod.yml site.yml --check`

![screen4](https://github.com/mhfhfmn/ansible_lighthouse/blob/master/img/screen3.jpg)

7. Результат выполнения `ansible-playbook -i inventory/prod.yml site.yml --diff`

![diff](https://github.com/mhfhfmn/ansible_lighthouse/blob/master/img/screen4.jpg)

8. Повторное выполнение с ключом `--diff`

![diff](https://github.com/mhfhfmn/ansible_lighthouse/blob/master/img/screen5.jpg)

При повторном выполнении playbook все статусы остаются в состоянии "ok".

[Описание playbook](https://github.com/mhfhfmn/ansible_lighthouse/blob/master/README.md)