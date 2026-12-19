---
## Front matter
lang: ru-RU
title: Лабораторная работа №16
subtitle: Базовая защита от атак типа «brute force»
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

- Получить навыки работы с программным средством Fail2ban для обеспечения базовой защиты от атак типа «brute force».  

1. Установите и настройте Fail2ban для отслеживания работы установленных на сервере служб (см. раздел 16.4.1).  

2. Проверьте работу Fail2ban посредством попыток несанкционированного доступа с клиента на сервер через SSH (см. раздел 16.4.2).  

3. Напишите скрипт для Vagrant, фиксирующий действия по установке и настройке Fail2ban (см. раздел 16.4.3)  

# Материалы и методы

- Linux (дистрибутив Rocky 10.2)
- Linux Fedora Workstation (Markdown)
- Oracle VirtualBox 7.2.16
- Vagrant 2.4.9 (Windows amd64)

# Выполнение лабораторной работы

## Установка file2ban

![](image/1.PNG){#fig:001 width=70%}

## Внесение изменений в настройки fail2ban

![](image/2.PNG){#fig:002 width=70%}

## Журнал событий file2ban

![](image/3.PNG){#fig:003 width=70%}

## Конфигурационный файл /etc/fail2ban/jail.d/customisation.local

![](image/4.PNG){#fig:004 width=70%}

## Журнал событий file2ban

![](image/5.PNG){#fig:005 width=70%}

## Конфигурационный файл /etc/fail2ban/jail.d/customisation.local

![](image/6.PNG){#fig:006 width=70%}

## Журнал событий file2ban

![](image/7.PNG){#fig:007 width=70%}

## Конфигурационный файл /etc/fail2ban/jail.d/customisation.local

![](image/8.PNG){#fig:008 width=70%}

## Журнал событий file2ban

![](image/9.PNG){#fig:009 width=70%}

## Настройка защиты SSH в file2ban

![](image/10.PNG){#fig:010 width=70%}

## Неудачная попытка подключения по SSH на сервер

![](image/11.PNG){#fig:011 width=70%}

## Просмотр успешной блокировки адресов fail2ban

![](image/12.PNG){#fig:012 width=70%}

## Конфигурационный файл /etc/fail2ban/jail.d/customisation.local

![](image/13.PNG){#fig:013 width=70%}

## Журнал событий file2ban

![](image/14.PNG){#fig:014 width=70%}

## Повторное неправильное подключение по SSH на server

![](image/15.PNG){#fig:015 width=70%}

## Повторное неправильное подключение по SSH на server

![](image/16.PNG){#fig:016 width=70%}

## Внесение изменений в настройки внутреннего окружения server

![](image/17.PNG){#fig:017 width=70%}

## Редактирование Vagrantfile

![](image/18.PNG){#fig:018 width=70%}


# Выводы

Я получила навыки работы с программным средством Fail2ban для обеспечения базовой защиты от атак типа «brute force».

