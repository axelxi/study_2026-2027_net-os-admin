---
## Front matter
lang: ru-RU
title: Лабораторная работа №12
subtitle: Синхронизация времени
author:
  - Акунаева Антонина Эрдниевна
institute:
  - Российский университет дружбы народов, Москва, Россия
  
date: 2026-12-19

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

- Получение навыков по управлению системным временем и настройке синхронизации времени.  

1. Изучите команды по настройке параметров времени (см. раздел 12.4.1).  

2. Настройте сервер в качестве сервера синхронизации времени для локальной сети (см. раздел 12.4.2).  

3. Напишите скрипты для Vagrant, фиксирующие действия по установке и настройке NTP-сервера и клиента (см. раздел 12.4.3).  

# Материалы и методы

- Linux (дистрибутив Rocky 10.2)
- Linux Fedora Workstation (Markdown)
- Oracle VirtualBox 7.2.16
- Vagrant 2.4.9 (Windows amd64)

# Выполнение лабораторной работы

## Проверка параметров времени на server

![](image/1.PNG){#fig:001 width=70%}

## Разные параметры команд timedatectl и date

![](image/2.PNG){#fig:002 width=70%}

## Разные параметры команд timedatectl и date

![](image/3.PNG){#fig:003 width=70%}

## Проверка параметров времени на client

![](image/4.PNG){#fig:004 width=70%}

## Управление синхронизацией времени на server

![](image/5.PNG){#fig:005 width=70%}

## Управление синхронизацией времени на client

![](image/6.PNG){#fig:006 width=70%}

## Внесение изменений в настройки внутреннего окружения server

![](image/7.PNG){#fig:007 width=70%}

## Внесение изменений в настройки внутреннего окружения client

![](image/8.PNG){#fig:008 width=70%}

## Редактирование Vagrantfile

![](image/9.PNG){#fig:009 width=70%}


# Выводы

Я получила навыки по управлению системным временем и настройке синхронизации времени.

