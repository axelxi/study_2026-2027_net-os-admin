---
## Front matter
lang: ru-RU
title: Лабораторная работа №3
subtitle: Настройка DHCP-сервера
author:
  - Акунаева Антонина Эрдниевна
institute:
  - Российский университет дружбы народов, Москва, Россия
  
date: 2026-10-25

## i18n babel
babel-lang: russian
babel-otherlangs: english

## Formatting pdf
toc: false
toc-title: Содержание
slide_level: 2
aspectratio: 169
section-titles: true
theme: metropolis
header-includes:
 - \metroset{progressbar=frametitle,sectionpage=progressbar,numbering=fraction}
---

# Информация

## Докладчик

:::::::::::::: {.columns align=center}
::: {.column width="70%"}

  * Акунаева Антонина Эрдниевна
  * студент ФФМиЕН, НПИбд-02-24
  * Российский университет дружбы народов
  * [1032240492@rudn.ru](mailto:1032240492@rudn.ru)
  * <https://github.com/Akuxee>

:::
::: {.column width="30%"}

![](./image/aeakunaeva.PNG)

:::
::::::::::::::

# Цели и задачи

- Приобретение практических навыков по установке и конфигурированию DHCP-сервера.  

1. Установите на виртуальной машине server DHCP-сервер (см. раздел 3.4.1).  

2. Настройте виртуальную машину server в качестве DHCP-сервера для виртуальной внутренней сети (см. раздел 3.4.2).  

3. Проверьте корректность работы DHCP-сервера в виртуальной внутренней сети путём запуска виртуальной машины client и применения соответствующих утилит диагностики (см. раздел 3.4.3).  

4. Настройте обновление DNS-зоны при появлении в виртуальной внутренней сети новых узлов (см. раздел 3.4.4).  

5. Проверьте корректность работы DHCP-сервера и обновления DNS-зоны в виртуальной внутренней сети путём запуска виртуальной машины client и применения соответствующих утилит диагностики (см. раздел 3.4.5).  

6. Напишите скрипт для Vagrant, фиксирующий действия по установке и настройке DHCP-сервера во внутреннем окружении виртуальной машины server. Соответствующим образом внести изменения в Vagrantfile (см. раздел 3.4.6).  

# Материалы и методы

- Linux (дистрибутив Rocky 10.2)
- Linux Fedora Workstation (Markdown)
- Oracle VirtualBox 7.2.16
- Vagrant 2.4.9 (Windows amd64)
- FAR Manager 3.0 build 6699 x64
- Packer 1.16.0 (Windows amd64)

# Выполнение лабораторной работы

## Установка dhcp

![](image/1.PNG){#fig:001 width=70%}

## Проверка корректности редактирования конфигурационных файлов

![](image/2.PNG){#fig:002 width=70%}

## Редактирование /etc/kea/kea-dhcp4.conf

![](image/3.PNG){#fig:003 width=70%}

## Редактирование /etc/kea/kea-dhcp4.conf

![](image/4.PNG){#fig:004 width=70%}

## Редактирование /etc/kea/kea-dhcp4.conf

![](image/5.PNG){#fig:005 width=70%}

## Редактирование /etc/kea/kea-dhcp4.conf

![](image/6.PNG){#fig:006 width=70%}

## Настройка DHCP-сервера

![](image/7.PNG){#fig:007 width=70%}

## Редактирование /var/named/master/fz/aeakunaeva.net

![](image/8.PNG){#fig:008 width=70%}

## Редактирование /var/named/master/rz/192.168.1

![](image/9.PNG){#fig:009 width=70%}

## Запуск DHCP-сервера

![](image/10.PNG){#fig:010 width=70%}

## Мониторинг журнала событий

![](image/11.PNG){#fig:011 width=70%}

## Редактирование 01-routing.sh и Vagrantfile

![](image/12.PNG){#fig:012 width=70%}

## Просмотр сетевых подключений на client

![](image/13.PNG){#fig:013 width=70%}

## Просмотр выданных адресов на server

![](image/14.PNG){#fig:014 width=70%}

## Создание ключа для DHCP-сервера

![](image/15.PNG){#fig:015 width=70%}

## Редактирование /etc/named.conf

![](image/16.PNG){#fig:016 width=70%}

## Редактирование /etc/named/aeakunaeva.net

![](image/17.PNG){#fig:017 width=70%}

## Настройка обновления DNS-зоны

![](image/18.PNG){#fig:018 width=70%}

## Ключ

![](image/19.PNG){#fig:019 width=70%}

## Редактирование /etc/kea/kea-dhcp-ddns.conf

![](image/20.PNG){#fig:020 width=70%}

## Настройка обновления DNS-зоны

![](image/21.PNG){#fig:021 width=70%}

## Редактирование /etc/kea/kea-dhcp4.conf

![](image/22.PNG){#fig:022 width=70%}

## Настройка обновления DNS-зоны

![](image/23.PNG){#fig:023 width=70%}

## Переполучение адреса на client

![](image/24.PNG){#fig:024 width=70%}

## Анализ работы DHCP-сервера после настройки обновления DNS-зоны

![](image/25.PNG){#fig:025 width=70%}

## Внесение изменений в настройки внутреннего окружения server

![](image/26.PNG){#fig:026 width=70%}

## Редактирование dhcp.sh

![](image/27.PNG){#fig:027 width=70%}

## Редактирование Vagrantfile

![](image/28.PNG){#fig:028 width=70%}


# Выводы

Я приобрела практические навыки по установке и конфигурированию DHCP-сервера.

