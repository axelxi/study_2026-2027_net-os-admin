---
## Front matter
lang: ru-RU
title: Лабораторная работа №4
subtitle: Базовая настройка HTTP-сервера Apache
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

- Приобретение практических навыков по установке и базовому конфигурированию HTTP-сервера Apache.  

1. Установите необходимые для работы HTTP-сервера пакеты (см. раздел 4.4.1).  

2. Запустите HTTP-сервер с базовой конфигурацией и проанализируйте его работу (см. разделы 4.4.2 и 4.4.3).  

3. Настройте виртуальный хостинг (см. раздел 4.4.4).  

4. Напишите скрипт для Vagrant, фиксирующий действия по установке и настройке HTTP-сервера во внутреннем окружении виртуальной машины server. Соответствующим образом внесите изменения в Vagrantfile (см. раздел 4.4.5).  

# Материалы и методы

- Linux (дистрибутив Rocky 10.2)
- Linux Fedora Workstation (Markdown)
- Oracle VirtualBox 7.2.16
- Vagrant 2.4.9 (Windows amd64)

# Выполнение лабораторной работы

## Установка утилит для HTTP-сервера

![](image/1.PNG){#fig:001 width=70%}

## Базовое конфигурирование HTTP-сервера

![](image/2.PNG){#fig:002 width=70%}

## Расширенный лог системных сообщений

![](image/3.PNG){#fig:003 width=70%}

## Лог ошибок веб-сервера на client

![](image/4.PNG){#fig:004 width=70%}

## Мониторинг досутпа к веб-серверу на server

![](image/5.PNG){#fig:005 width=70%}

## Внесение изменений в файлы описания DNS-зон

![](image/6.PNG){#fig:006 width=70%}

## Редактирование /var/named/master/fz/aeakunaeva.net

![](image/7.PNG){#fig:007 width=70%}

## Редактирование /var/named/master/rz/192.168.1

![](image/8.PNG){#fig:008 width=70%}

## Редактирование server.aeakunaeva.net.conf

![](image/9.PNG){#fig:009 width=70%}

## Редактирование www.aeakunaeva.net.conf

![](image/10.PNG){#fig:010 width=70%}

## Создание тестовых страниц веб-серверов

![](image/11.PNG){#fig:011 width=70%}

## Тестовые страницы адресов

![](image/12.PNG){#fig:012 width=70%}

## Внесение изменений в настройки внутреннего окружения server

![](image/13.PNG){#fig:013 width=70%}

## Редактирование http.sh

![](image/14.PNG){#fig:014 width=70%}

## Редактирование Vagrantfile

![](image/15.PNG){#fig:015 width=70%}


# Выводы

Я приобрела практические навыки по установке и базовому конфигурированию HTTP-сервера Apache.

