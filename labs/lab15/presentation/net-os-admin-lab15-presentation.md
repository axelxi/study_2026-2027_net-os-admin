---
## Front matter
lang: ru-RU
title: Лабораторная работа №15
subtitle: Настройка сетевого журналирования
author:
  - Акунаева Антонина Эрдниевна
institute:
  - Российский университет дружбы народов, Москва, Россия
  
date: 2026-12-12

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

- Получение навыков по работе с журналами системных событий.  

1. Настройте сервер сетевого журналирования событий (см. раздел 15.4.1).  

2. Настройте клиент для передачи системных сообщений в сетевой журнал на сервере (см. раздел 15.4.2).  

3. Просмотрите журналы системных событий с помощью нескольких программ (см. раздел 15.4.3). При наличии сообщений о некорректной работе сервисов исправьте ошибки в настройках соответствующих служб.  

4. Напишите скрипты для Vagrant, фиксирующие действия по установке и настройке сетевого сервера журналирования (см. раздел 15.4.4).  

# Материалы и методы

- Linux (дистрибутив Rocky 10.2)
- Linux Fedora Workstation (Markdown)
- Oracle VirtualBox 7.2.16
- Vagrant 2.4.9 (Windows amd64)

# Выполнение лабораторной работы

## Настройка сервера сетевого журнала

![](image/1.PNG){#fig:001 width=70%}

## Настройка сервера сетевого журнала

![](image/2.PNG){#fig:002 width=70%}

## Настройка клиента сетевого журнала

![](image/3.PNG){#fig:003 width=70%}

## Просмотр журнала на server

![](image/4.PNG){#fig:004 width=70%}

## Установка и запуск lnav на server

![](image/5.PNG){#fig:005 width=70%}

## Результат вывода lnav на server

![](image/6.PNG){#fig:006 width=70%}

## Установка и запуск lnav на client

![](image/7.PNG){#fig:007 width=70%}

## Результат вывода lnav на client

![](image/8.PNG){#fig:008 width=70%}

## Внесение изменений в настройки внутреннего окружения server

![](image/9.PNG){#fig:009 width=70%}

## Внесение изменений в настройки внутреннего окружения client

![](image/10.PNG){#fig:010 width=70%}

## Редактирование файла Vagrantfile

![](image/11.PNG){#fig:011 width=70%}


# Выводы

Я получила навыки по работе с журналами системных событий.

