---
## Front matter
lang: ru-RU
title: Лабораторная работа №5
subtitle: Расширенная настройка HTTP-сервера Apache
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

- Приобретение практических навыков по расширенному конфигурированию HTTP-сервера Apache в части безопасности и возможности использования PHP.  

1. Сгенерируйте криптографический ключ и самоподписанный сертификат безопасности для возможности перехода веб-сервера от работы через протокол HTTP к работе через протокол HTTPS (см. раздел 5.4.1).  

2. Настройте веб-сервер для работы с PHP (см. раздел 5.4.2).  

3. Напишите (или скорректируйте) скрипт для Vagrant, фиксирующий действия по расширенной настройке HTTP-сервера во внутреннем окружении виртуальной машины server (см. раздел 5.4.3).  

# Материалы и методы

- Linux (дистрибутив Rocky 10.2)
- Linux Fedora Workstation (Markdown)
- Oracle VirtualBox 7.2.16
- Vagrant 2.4.9 (Windows amd64)

# Выполнение лабораторной работы

## Конфигурирование HTTP-сервера для работы через протокол HTTPS

![](image/1.PNG){#fig:001 width=70%}

## Конфигурирование HTTP-сервера для работы через протокол HTTPS

![](image/2.PNG){#fig:002 width=70%}

## Конфигурирование HTTP-сервера для работы через протокол HTTPS

![](image/3.PNG){#fig:003 width=70%}

## Редактирование /etc/httpd/conf.d/www.aeakunaeva.net.conf

![](image/4.PNG){#fig:004 width=70%}

## Браузер с протоколом HTTPS на client

![](image/5.PNG){#fig:005 width=70%}

## Браузер с протоколом HTTPS на client

![](image/6.PNG){#fig:006 width=70%}

## Конфигурирование HTTP-сервера для работы с PHP

![](image/7.PNG){#fig:007 width=70%}

## Страница PHP на client

![](image/8.PNG){#fig:008 width=70%}

## Внесение изменений в настройки внутреннего окружения server

![](image/9.PNG){#fig:009 width=70%}

## Редактирование http.sh

![](image/10.PNG){#fig:010 width=70%}


# Выводы

Я приобрела практические навыки по расширенному конфигурированию HTTP-сервера Apache в части безопасности и возможности использования PHP.

