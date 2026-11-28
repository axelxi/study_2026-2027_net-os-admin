---
## Front matter
lang: ru-RU
title: Лабораторная работа №13
subtitle: Настройка NFS
author:
  - Акунаева Антонина Эрдниевна
institute:
  - Российский университет дружбы народов, Москва, Россия
  
date: 2026-11-28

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

- Приобретение навыков настройки сервера NFS для удалённого доступа к ресурсам.  

1. Установите и настройте сервер NFSv4 (см. раздел 13.4.1).  

2. Подмонтируйте удалённый ресурс на клиенте (см. раздел 13.4.2).  

3. Подключите каталог с контентом веб-сервера к дереву NFS (см. раздел 13.4.3).  

4. Подключите каталог для удалённой работы вашего пользователя к дереву NFS (см. раздел 13.4.4).  

5. Напишите скрипты для Vagrant, фиксирующие действия по установке и настройке сервера NFSv4 во внутреннем окружении виртуальных машин server и client. Соответствующим образом внесите изменения в Vagrantfile (см. раздел 13.4.5).  

# Материалы и методы

- Linux (дистрибутив Rocky 10.2)
- Linux Fedora Workstation (Markdown)
- Oracle VirtualBox 7.2.16
- Vagrant 2.4.9 (Windows amd64)
- FAR Manager 3.0 build 6699 x64
- Packer 1.16.0 (Windows amd64)

# Выполнение лабораторной работы

## Установка NFS на server

![](image/1.PNG){#fig:001 width=70%}

## Настройка каталогов и межсетевого экрана дял NFS

![](image/2.PNG){#fig:002 width=70%}

## Установка NFS на client

![](image/3.PNG){#fig:003 width=70%}

## Просмотр подмонтированных удалённыъ ресурсов на client

![](image/4.PNG){#fig:004 width=70%}

## Действия с сервисом межсетевого экрана

![](image/5.PNG){#fig:005 width=70%}

## Просмотр служб удалённого монтирования

![](image/6.PNG){#fig:006 width=70%}

## Добавление служб в настройки межсетевого экрана

![](image/7.PNG){#fig:007 width=70%}

## Монтирование NFS

![](image/8.PNG){#fig:008 width=70%}

## Изменение настроек для удалённого монтирования на client

![](image/9.PNG){#fig:009 width=70%}

## Повторное монтирование

![](image/10.PNG){#fig:010 width=70%}

## Подключение каталогов к дереву NFS

![](image/11.PNG){#fig:011 width=70%}

## Подключение каталогов к дереву NFS

![](image/12.PNG){#fig:012 width=70%}

## Проверка /mnt/nfs на client

![](image/13.PNG){#fig:013 width=70%}

## Создание каталога и файла как aeakunaeva

![](image/14.PNG){#fig:014 width=70%}

## Подключение каталогов для работы пользователей

![](image/15.PNG){#fig:015 width=70%}

## Создание файла aaeakunaeva@client.txt

![](image/16.PNG){#fig:016 width=70%}

## Внесение изменений в настройки внутреннего окружения server

![](image/17.PNG){#fig:017 width=70%}

## Файл nfs.sh

![](image/18.PNG){#fig:018 width=70%}

## Внесение изменений в настройки внутреннего окружения client

![](image/19.PNG){#fig:019 width=70%}

## Файл nfs.sh на client

![](image/20.PNG){#fig:020 width=70%}

## Изменение файла Vagrantfile

![](image/21.PNG){#fig:021 width=70%}


# Выводы

Я приобрела навыки настройки сервера NFS для удалённого доступа к ресурсам.

