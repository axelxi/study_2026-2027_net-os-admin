---
## Front matter
title: "Отчёт по лабораторной работе №15"
subtitle: "Настройка сетевого журналирования"
author: "Акунаева Антонина Эрдниевна"

## Generic otions
lang: ru-RU
toc-title: "Содержание"

## Bibliography
bibliography: bib/cite.bib
csl: pandoc/csl/gost-r-7-0-5-2008-numeric.csl

## Pdf output format
toc: true # Table of contents
toc-depth: 2
lof: true # List of figures
lot: true # List of tables
fontsize: 12pt
linestretch: 1.5
papersize: a4
documentclass: scrreprt
## I18n polyglossia
polyglossia-lang:
  name: russian
  options:
	- spelling=modern
	- babelshorthands=true
polyglossia-otherlangs:
  name: english
## I18n babel
babel-lang: russian
babel-otherlangs: english
## Fonts
mainfont: IBM Plex Serif
romanfont: IBM Plex Serif
sansfont: IBM Plex Sans
monofont: IBM Plex Mono
mathfont: STIX Two Math
mainfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
romanfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
sansfontoptions: Ligatures=Common,Ligatures=TeX,Scale=MatchLowercase,Scale=0.94
monofontoptions: Scale=MatchLowercase,Scale=0.94,FakeStretch=0.9
mathfontoptions:
## Biblatex
biblatex: true
biblio-style: "gost-numeric"
biblatexoptions:
  - parentracker=true
  - backend=biber
  - hyperref=auto
  - language=auto
  - autolang=other*
  - citestyle=gost-numeric
## Pandoc-crossref LaTeX customization
figureTitle: "Рис."
tableTitle: "Таблица"
listingTitle: "Листинг"
lofTitle: "Список иллюстраций"
lotTitle: "Список таблиц"
lolTitle: "Листинги"
## Misc options
indent: true
header-includes:
  - \usepackage{indentfirst}
  - \usepackage{float} # keep figures where there are in the text
  - \floatplacement{figure}{H} # keep figures where there are in the text
---


# Цель работы

Получение навыков по работе с журналами системных событий. [@TUIS-lab][@tanenbaum_book_modern-os_ru]

# Задание

1. Настройте сервер сетевого журналирования событий (см. раздел 15.4.1).  

2. Настройте клиент для передачи системных сообщений в сетевой журнал на сервере (см. раздел 15.4.2).  

3. Просмотрите журналы системных событий с помощью нескольких программ (см. раздел 15.4.3). При наличии сообщений о некорректной работе сервисов исправьте ошибки в настройках соответствующих служб.  

4. Напишите скрипты для Vagrant, фиксирующие действия по установке и настройке сетевого сервера журналирования (см. раздел 15.4.4).  

# Выполнение лабораторной работы

**15.4.1. Настройка сервера сетевого журнала**

На виртуальной машине server как суперпользователь создадим файл конфигурации netlog-server.conf, перейдя в каталог /etc/rsyslog.d, через ls проверим ([рис. @fig:001]):

```
cd /etc/rsyslog.d
touch netlog-server.conf
ls
```

Откроем через nano файл конфигурации /etc/rsyslog.d/netlog-server.conf и запишем включение приёма записей журнала по TCP-порту 514:

```
nano netlog-server.conf
```

```
$ModLoad imtcp
$InputTCPServerRun 514
```

С помощью cat выведем результат на экран, чтобы убедиться, что всё успешно записано.  

Перезапустим службу rsyslog и посмотрим, какие порты, связанные с ним, прослушиваются (среди длинного списка найдём порт 514):

```
systemctl restart rsyslog
lsof | grep TCP
```

![Настройка сервера сетевого журнала](image/1.PNG){#fig:001 width=70%}

После настроим межсетевой экран для приёма сообщений по  TCP-порту 514 и сделаем его перманентным для работы с включением сервера ([рис. @fig:002])[@robbins_book_bash_en]:

```
firewall-cmd --add-port=514/tcp
firewall-cmd --add-port=514/tcp --permanent
```

![Настройка сервера сетевого журнала](image/2.PNG){#fig:002 width=70%}

**15.4.2. Настройка клиента сетевого журнала**

На вирутальной машине client как суперпользователь создадим файл конфигурации сетевого хранения журналов ([рис. @fig:003]):

```
cd /etc/rsyslog.d
touch netlog-client.conf
```

В файле конфигурации /etc/rsyslog.d/netlog-client.conf включим перенаправление сообщений журнала на 514 TCP-порт сервера через echo и выведем через cat для просмотра:

```
*.* @@server.aeakunaeva.net:514
```

```
echo "*.* @@server.aeakunaeva.net:514" >> /etc/rsyslog.d/netlog-client.conf
cat /etc/rsyslog.d/netlog-client.conf
```

Перезапустим службу rsyslog:

```
systemctl restart rsyslog
```

![Настройка клиента сетевого журнала](image/3.PNG){#fig:003 width=70%}

**15.4.3. Просмотр журнала**

На server просмотрим один из файлов журнала ([рис. @fig:004]):

```
tail -f /var/log/messages
```

![Просмотр журнала на server](image/4.PNG){#fig:004 width=70%}

Установим просмотрщик журналов системных сообщений lnav ([рис. @fig:005]-[рис. @fig:006])[@zarrelli_book_mastering-bash_en][@newham_book_learning-bash_en]:

```
dnf -y install lnav
```

Просмотрим логи с помощью lnav:

```
lnav
```

![Установка и запуск lnav на server](image/5.PNG){#fig:005 width=70%}

![Результат вывода lnav на server](image/6.PNG){#fig:006 width=70%}

Повторим то же самое для client - установим lnav и просмотрим его ([рис. @fig:007]-[рис. @fig:008]):

![Установка и запуск lnav на client](image/7.PNG){#fig:007 width=70%}

![Результат вывода lnav на client](image/8.PNG){#fig:008 width=70%}

**15.4.4. Внесение изменений в настройки внутреннего окружения виртуальных машин**

На виртуальной машине server перейдём в каталог для внесения изменений в настройки внутреннего окружения /vagrant/provision/server/, создадим в нём каталог netlog, в который поместим в соответствующие подкаталоги конфигурационные файлы ([рис. @fig:009]):

```
cd /vagrant/provision/server
mkdir -p /vagrant/provision/server/netlog/etc/rsyslog.d
cp -R /etc/rsyslog.d/netlog-server.conf /vagrant/provision/server/netlog/etc/rsyslog.d
```

В каталоге /vagrant/provision/server создадим исполняемый файл netlog.sh:

```
touch netlog.sh
chmod +x netlog.sh
```

Открыв его на редактирование, пропишем в нём следующий скрипт:

```
#!/bin/bash
echo "Provisioning script $0"
echo "Copy configuration files"
cp -R /vagrant/provision/server/netlog/etc/* /etc
restorecon -vR /etc
echo "Configure firewall"
firewall-cmd --add-port=514/tcp
firewall-cmd --add-port=514/tcp --permanent
echo "Start rsyslog service"
systemctl restart rsyslog
```

```
nano netlog.sh
```

![Внесение изменений в настройки внутреннего окружения server](image/9.PNG){#fig:009 width=70%}
 
На виртуальной машине client перейдём в каталог для внесения изменений в настройки внутреннего окружения /vagrant/provision/client/, создадим в нём каталог nentlog, в который поместим в соответствующие подкаталоги конфигурационные файлы ([рис. @fig:010]):

```
cd /vagrant/provision/client
mkdir -p /vagrant/provision/client/netlog/etc/rsyslog.d
cp -R /etc/rsyslog.d/netlog-client.conf /vagrant/provision/client/netlog/etc/rsyslog.d/
```

В каталоге /vagrant/provision/client создадим исполняемый файл netlog.sh:

```
touch netlog.sh
chmod +x netlog.sh
```

Открыв его на редактирование, пропишем в нём следующий скрипт:

```
#!/bin/bash
echo "Provisioning script $0"
echo "Install needed packages"
dnf -y install lnav
echo "Copy configuration files"
cp -R /vagrant/provision/client/netlog/etc/* /etc
restorecon -vR /etc
echo "Start rsyslog service"
```

![Внесение изменений в настройки внутреннего окружения client](image/10.PNG){#fig:010 width=70%}

Вне виртуальных машин отредактируем Vagrantfile в рабочей директории, добавив в конфигурации сервера и клиента netlog ([рис. @fig:011]):

Для server:

```
server.vm.provision "server netlog",
type: "shell",
preserve_order: true,
path: "provision/server/netlog.sh"
```

Для client:

```
client.vm.provision "client netlog",
type: "shell",
preserve_order: true,
path: "provision/client/netlog.sh"
```

![Редактирование файла Vagrantfile](image/11.PNG){#fig:011 width=70%}


# Контрольные вопросы

1. **Какой модуль rsyslog вы должны использовать для приёма сообщений от journald?**  

```
imjournal
```

Позволяет службе rsyslog читать сообщения напрямую из systemd journal.  

2. **Как называется устаревший модуль, который можно использовать для включения приёма сообщений журнала в rsyslog?**  

```
imuxsock
```

Устаревший компонент для чтения сообщений через Unix сокет /dev/log.  

3. **Чтобы убедиться, что устаревший метод приёма сообщений из journald в rsyslog не используется, какой дополнительный параметр следует использовать?**  

```
$OmitLocalLogging on
```

Параметр указывается в конфигурации imuxsock для предотвращения дублирования записей.  

4. **В каком конфигурационном файле содержатся настройки, которые позволяют вам настраивать работу журнала?**  

```
/etc/rsyslog.conf
```

Основной файл конфигурации, в который также подключаются дополнительные файлы из каталога /etc/rsyslog.d/.  

5. **Каким параметром управляется пересылка сообщений из journald в rsyslog?**  

```
ForwardToSyslog=yes
```

Параметр прописывается в файле /etc/systemd/journald.conf для включения пересылки.  

6. **Какой модуль rsyslog вы можете использовать для включения сообщений из файла журнала, не созданного rsyslog?**  

```
imfile
```

Компонент позволяет rsyslog мониторить и читать произвольные текстовые файлы логов.  

7. **Какой модуль rsyslog вам нужно использовать для пересылки сообщений в базу данных MariaDB?**  

```
ommysql
```

Плагин вывода предназначен для записи логов в базы данных MySQL и MariaDB.  

8. **Какие две строки вам нужно включить в rsyslog.conf, чтобы позволить текущему журнальному серверу получать сообщения через TCP?**  

```
$ModLoad imtcp
```

и

```
$InputTCPServerRun 514
```

Первая строка загружает компонент приема по TCP, а вторая запускает прослушивание порта.  

9. **Как настроить локальный брандмауэр, чтобы разрешить приём сообщений журнала через порт TCP 514?**  

```
firewall-cmd --add-port=514/tcp
```

Открывает порт немедленно, и

```firewall-cmd --add-port=514/tcp --permanent```

Сохраняет правило постоянно.


# Выводы

Я получила навыки по работе с журналами системных событий.

# Список литературы{.unnumbered} 

::: {#refs}
:::
