---
## Front matter
lang: ru-RU
title: Лабораторная работа №14
subtitle: Настройка файловых служб Samba
author:
  - Акунаева Антонина Эрдниевна
institute:
  - Российский университет дружбы народов, Москва, Россия
  
date: 2026-12-05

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

- Приобретение навыков настройки доступа групп пользователей к общим ресурсам по протоколу SMB.  

1. Установите и настройте сервер Samba (см. раздел 14.4.1).  

2. Настройте на клиенте доступ к разделяемым ресурсам (см. раздел 14.4.2).  

3. Напишите скрипты для Vagrant, фиксирующие действия по установке и настройке сервера Samba для доступа к разделяемым ресурсам во внутреннем окружении виртуальных машин server и client. Соответствующим образом необходимо внести изменения в Vagrantfile (см. раздел 14.4.3).  

# Материалы и методы

- Linux (дистрибутив Rocky 10.2)
- Linux Fedora Workstation (Markdown)
- Oracle VirtualBox 7.2.16
- Vagrant 2.4.9 (Windows amd64)
- Samba

# Выполнение лабораторной работы

## Установка Samba

![](image/1.PNG){#fig:001 width=70%}

## Настройка окружения для Samba

![](image/2.PNG){#fig:002 width=70%}

## Конфигурационный файл /etc/samba/smb.conf

![](image/3.PNG){#fig:003 width=70%}

## Запуск Samba и проверка общего доступа

![](image/4.PNG){#fig:004 width=70%}

## Просмотр файла конфигурации межсетевого экрана Samba

![](image/5.PNG){#fig:005 width=70%}

## Настройка доступа к разделяемым ресурсам

![](image/6.PNG){#fig:006 width=70%}

## Контекст безопасности SELinux

![](image/7.PNG){#fig:007 width=70%}

## Установка Samba-client

![](image/8.PNG){#fig:008 width=70%}

## Настройка окружения для Samba на client

![](image/9.PNG){#fig:009 width=70%}

## Просмотр файла конфигурации межсетевого экрана Samba на client

![](image/10.PNG){#fig:010 width=70%}

## Конфигурационный файл /etc/samba/smb.conf на client

![](image/11.PNG){#fig:011 width=70%}

## Настройка окружения для Samba на client

![](image/12.PNG){#fig:012 width=70%}

## Проверка корректности монтирования

![](image/13.PNG){#fig:013 width=70%}

## Внесение изменений в настройки внутреннего окружения server

![](image/14.PNG){#fig:014 width=70%}

## Файл smb.sh на server

![](image/15.PNG){#fig:015 width=70%}

## Внесение изменений в настройки внутреннего окружения client

![](image/16.PNG){#fig:016 width=70%}

## Файл smb.sh на client

![](image/17.PNG){#fig:017 width=70%}

## Редактирование Vagrantfile

![](image/18.PNG){#fig:018 width=70%}


# Выводы

Я приобрела навыки настройки доступа групп пользователей к общим ресурсам по протоколу SMB.

