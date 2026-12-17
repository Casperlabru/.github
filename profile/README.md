# CasperLab для разработчиков

Управляйте VPS, хостингом, доменами и DNS через [API CasperLab](https://lk.casperlab.ru/docs/api). Начните с [готовой утилиты для терминала](https://github.com/Casperlabru/casperlab-go/releases/latest) или выберите библиотеку для своего приложения.

[Сайт](https://casperlab.ru) · [Документация API](https://lk.casperlab.ru/docs/api) · [Примеры автоматизации](https://github.com/Casperlabru/casperlab-examples/blob/main/README.ru.md) · [English](https://github.com/Casperlabru/.github/blob/main/profile/README.en.md)

## Первый запрос

Скачайте CLI для своей ОС, создайте в кабинете токен с правом `vps:read` и запросите список серверов. В Bash команда `read -s` скрывает ввод токена.

```bash
read -rsp 'CasperLab API token: ' CASPERLAB_API_TOKEN
export CASPERLAB_API_TOKEN
casperlab vps list --json
unset CASPERLAB_API_TOKEN
```

Команда предполагает, что исполняемый файл доступен в PATH под именем `casperlab`. [Инструкция для PowerShell](https://github.com/Casperlabru/casperlab-go/blob/main/README.ru.md)

## Инструменты

| Проект | Для чего использовать |
| --- | --- |
| [CLI и Go SDK](https://github.com/Casperlabru/casperlab-go) | Проверять состояние услуг и управлять серверами из терминала или Go |
| [Python SDK](https://github.com/Casperlabru/casperlab-python) | Писать скрипты мониторинга и собирать отчёты о расходах |
| [TypeScript и JavaScript SDK](https://github.com/Casperlabru/casperlab-js) | Подключать API к приложениям на Node.js |
| [PHP SDK](https://github.com/Casperlabru/casperlab-php) | Работать с API из PHP-приложений через cURL |
| [Terraform Provider](https://github.com/Casperlabru/terraform-provider-casperlab) | Описывать инфраструктуру, DNS-записи и настройки хостинга в HCL |
| [Ansible Collection](https://github.com/Casperlabru/casperlab-ansible) | Получать динамический список серверов и выполнять плейбуки |
| [MCP Server](https://github.com/Casperlabru/casperlab-mcp) | Подключать AI-ассистентов к кабинету с доступом по умолчанию только на чтение |
| [CasperLab Examples](https://github.com/Casperlabru/casperlab-examples) | Запускать готовые сценарии автоматизации и изучать запросы без обращения к API |

## Примеры из репозиториев

- [Получить уведомление о низком балансе или скором продлении](https://github.com/Casperlabru/casperlab-examples/blob/main/examples/monitor.py)
- [Проверить нагрузку на VPS из Node.js](https://github.com/Casperlabru/casperlab-examples/blob/main/node/vps.mjs)
- [Настроить переадресацию домена и мониторинг сайта через Terraform](https://github.com/Casperlabru/terraform-provider-casperlab/blob/main/examples/portal/main.tf)

## Поддержка и безопасность

Для каждой интеграции создавайте отдельный токен с минимальными правами. Об ошибках в инструментах сообщайте через Issues соответствующего проекта. Уязвимости и вопросы по аккаунту отправляйте в поддержку через [личный кабинет](https://lk.casperlab.ru/). Не публикуйте токены, пароли и подписанные ссылки.
