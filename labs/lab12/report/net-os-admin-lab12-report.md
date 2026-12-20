---
## Front matter
title: "Отчёт по лабораторной работе №12"
subtitle: "Синхронизация времени"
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

Получение навыков по управлению системным временем и настройке синхронизации времени. [@TUIS-lab][@tanenbaum_book_modern-os_ru]

# Задание

1. Изучите команды по настройке параметров времени (см. раздел 12.4.1).  

2. Настройте сервер в качестве сервера синхронизации времени для локальной сети (см. раздел 12.4.2).  

3. Напишите скрипты для Vagrant, фиксирующие действия по установке и настройке NTP-сервера и клиента (см. раздел 12.4.3).  

# Выполнение лабораторной работы

**12.4.1. Настройка параметров времени**

На виртуальной машине server в терминале (как суперпользователь) просмотрим параметры настройки даты и времени. Определим, что сервер находится во временной зоне UTC+0. Также посмотрим текущее системное время через date и аппаратное время через hwclock ([рис. @fig:001]):

```
timedatectl
date
hwclock
```

![Проверка параметров времени на server](image/1.PNG){#fig:001 width=70%}

Поэкспериментируем с командой timedatectl, например, выведя все часовые пояса (зоны), установив локальное время, а также поэкспериментируем с командой date, установив дату на 13 декабря 2027 года и обратно на текущую ([рис. @fig:002]-[рис. @fig:003])[@robbins_book_bash_en]:

```
timedatectl list-timezones
timedatectl sel-local-rtc 0
```

```
date 121312562027
date 121219342026
```

![Разные параметры команд timedatectl и date](image/2.PNG){#fig:002 width=70%}

![Разные параметры команд timedatectl и date](image/3.PNG){#fig:003 width=70%}

Повторим проверку параметров времени на виртуальной машине client (Как суперпользователь). Определим, что время и системное время в том числе на сервере и клиенте одинаковы ([рис. @fig:004]):

```
timedatectl
date
hwclock
```

![Проверка параметров времени на client](image/4.PNG){#fig:004 width=70%}

**12.4.2. Управление синхронизацией времени**

Установим chrony, если его нет на server (chrony был, потому установки не произошло и можно продолжать работу) ([рис. @fig:005]):

```
dnf -y install chrony
```

Проверим источники времени на server:

```
chronyc sources
```

Команда chronyc sources выводит список NTP-серверов, с которыми синхронизируется хост. В столбце M символ ^ означает удалённый сервер, в столбце S символ * отмечает текущий основной источник синхронизации (ntp.netnod.se, страта 1), а + - приемлемые резервные источники. Столбец Reach со значением 377 означает, что последние 8 опросов прошли успешно. Столбец Last sample показывает смещение локальных часов относительно источника (например, −14 мс для ntp.netnod.se).  

Через echo в конфигурационный файл /etc/chrony.conf добавим строку:

```
allow 192.168.0.0/16
```

```
echo "allow 192.168.0.0/16" >> /etc/chrony.conf
```

После перезапустим службу chronyd:

```
systemctl restart chronyd
```

Настроим межсетевой экран:

```
firewall-cmd --add-service=ntp --permanent
firewall-cmd --reload
```

И затем после действий на клиенте (следующие скриншоты, ниже), повторно проверим источники времени через chronyc sources и отследим информацию о синхронизации через chronyc tracking:

```
chronyc sources
chronyc tracking
```

После добавления директивы allow 192.168.0.0/16 и перезапуска chronyd список источников изменился, теперь сервер синхронизируется с ntp.hdinternet.cz (страта 1, отмечен *). На клиенте после настройки server server.aekunaeva.net iburst в выводе chronyc sources должен появиться наш сервер со статусом *, что означает успешную синхронизацию клиента с локальным сервером времени.  

Команда chronyc tracking выводит детальную статистику синхронизации. Reference ID (B03EE1E1) - идентификатор текущего источника (ntp.hdinternet.cz). Stratum 2 означает, что наш сервер находится на втором уровне иерархии NTP (получает время от страты 1). System time показывает, что системные часы спешат на 0.00089 секунд относительно NTP. Root delay (0.059 с) - суммарная задержка до эталонного источника. Leap status: Normal - високосная секунда не ожидается. Update interval (64.9 с) - интервал между обновлениями.

![Управление синхронизацией времени на server](image/5.PNG){#fig:005 width=70%}

На client откроем конфигурационный файл /etc/chrony.conf, удалим все строки с директивой server и через echo добавим строку ([рис. @fig:006])[@zarrelli_book_mastering-bash_en]:

```
server server.aeakunaeva.net iburst
```

```
echo "server server.aeakunaeva.net iburst" >> /etc/chrony.conf
```

После перезапустим службу chronyd:

```
systemctl restart chronyd
```

И повторно проверим источники времени:

```
chronyc sources
```

![Управление синхронизацией времени на client](image/6.PNG){#fig:006 width=70%}

**12.4.3. Внесение изменений в настройки внутреннего окружения виртуальных машин**

На виртуальной машине server перейдём в каталог для внесения изменений в настройки внутреннего окружения /vagrant/provision/server/, создадим в нём каталог ntp, в который поместим в соответствующие подкаталоги конфигурационные файлы ([рис. @fig:007])[@newham_book_learning-bash_en]:

```
cd /vagrant/provision/server
mkdir -p /vagrant/provision/server/ntp/etc
cp -R /etc/chrony.conf /vagrant/provision/server/ntp/etc/
```

Создадим исполняемый файл ntp.sh:

```
touch ntp.sh
chmod +x ntp.sh
```

Открыв его на редактирование, пропишем в нём следующий скрипт:

```
#!/bin/bash
echo "Provisioning script $0"
echo "Install needed packages"
dnf -y install chrony
echo "Copy configuration files"
cp -R /vagrant/provision/server/ntp/etc/* /etc
restorecon -vR /etc
echo "Configure firewall"
firewall-cmd --add-service=ntp
firewall-cmd --add-service=ntp --permanent
```

И выведем его через команду cat на экран:

```
cat ntp.sh
```

![Внесение изменений в настройки внутреннего окружения server](image/7.PNG){#fig:007 width=70%}

Повторим для client ([рис. @fig:008]):

Перейдём в каталог для внесения изменений в настройки внутреннего окружения /vagrant/provision/client/, создадим в нём каталог ntp, в который поместим в соответствующие подкаталоги конфигурационные файлы:

```
cd /vagrant/provision/client
mkdir -p /vagrant/provision/client/ntp/etc
cp -R /etc/chrony.conf /vagrant/provision/client/ntp/etc/
```

Создадим исполняемый файл ntp.sh:

```
touch ntp.sh
chmod +x ntp.sh
```

Открыв его на редактирование, пропишем в нём следующий скрипт:

```
#!/bin/bash
echo "Provisioning script $0"
echo "Copy configuration files"
cp -R /vagrant/provision/client/ntp/etc/* /etc
restorecon -vR /etc
echo "Restart chronyd service"
systemctl restart chronyd
```

И выведем его через команду cat на экран:

```
cat ntp.sh
```

![Внесение изменений в настройки внутреннего окружения client](image/8.PNG){#fig:008 width=70%}

Вне виртуальных машин для отработки созданных скриптов во время загрузки server и client в конфигурационном файле Vagrantfile добавим в соответствующие разделы конфигураций для сервера и клиента ([рис. @fig:009]):

```
server.vm.provision "server ntp",
type: "shell",
preserve_order: true,
path: "provision/server/ntp.sh"
```

```
client.vm.provision "client ntp",
type: "shell",
preserve_order: true,
path: "provision/client/ntp.sh"
```

![Редактирование Vagrantfile](image/9.PNG){#fig:009 width=70%}


# Контрольные вопросы

1. **Почему важна точная синхронизация времени для служб баз данных?**  

Τοчная синхрoнизация времени кpитичнa для бaз данныx,⁭ так как тpaнзакции,﻿ репликaция и вoсстанοвление данных опираются на временные метки.︈ Рассинxpонизация приводит к кoнфликтам дaнныx и нapушeнию целостноcти.‬  

2. **Почему служба проверки подлинности Kerberos сильно зависит от правильной синхронизации времени?**  

Κеrberοѕ используeт вpeмeнные мeтки в билетax для защиты oт replаy-aтак.⁫ Εcли время на клиeнте и cepвере oтличaeтся болee чем нa 5 минут (по умолчанию), аутентификaция будeт οтклонена.⁣  

3. **Какая служба используется по умолчанию для синхронизации времени на RHEL 7?**  

```
chronyd
```

Ηачиная c RΗΕL 7,︎ службa сhrоny иcпοльзуется по умoлчaнию вместo ntрd,⁢ так как онa лучше рабoтaeт в виpтуaльныx средax и быстрее синxpoнизируетcя.⁢  

4. **Какова страта по умолчанию для локальных часов?**  

Страта 10. Локальныe часы бeз внeшнeгo иcтoчника cинxpοнизaции имеют cтpaту 10 по умолчанию в chrоny.︂  

5. **Какой порт брандмауэра должен быть открыт, если вы настраиваете свой сервер как одноранговый узел NTP?**  

```
UDP пoрт 123
```

Этот пοрт иcпoльзуетcя пpοтοкοлoм NТР для обмeна данными ο вpeмeни между сервepaми и клиентами.⁢  

6. **Какую строку вам нужно включить в конфигурационный файл chrony, если вы хотите быть сервером времени, даже если внешние серверы NTP недоступны?**  

```
local stratum 10
```

Эта директивa в /etc/chrony.︇соnf позволяет cepвepу рабoтать кaк иcтoчник времени для клиентοв,‬ дaжe ecли oн сам нe мοжет связаться c внeшними ΝTP-cepвepaми.︆  

7. **Какую страту имеет хост, если нет текущей синхронизации времени NTP?**  

Страта 16. Этο макcимaльнοе знaчениe cтраты,⁪ которое означает, чтο синxpοнизация с NΤΡ-истοчникοм отcутствуeт и вpeмя считaeтcя нeдοcтoверным.﻿  

8. **Какую команду вы бы использовали на сервере с chrony, чтобы узнать, с какими серверами он синхронизируется?**  

```
chronyc sources
```

Вывoдит cписoк cepверοв,⁬ с котοрыми пpоисхoдит синхрοнизaция,‬ их статус, стpaту и cмeщeние времeни.﻿  

9. **Как вы можете получить подробную статистику текущих настроек времени для процесса chrony вашего сервера?**  

```
chronyc tracking
```

Вывoдит дeтальную статиcтику: текущий иcтoчник синхронизaции,︂ смещениe систeмных чacов,⁠ частоту отклонения, зaдержку и статус висoкοснοй секунды.⁬  


# Выводы

Я получила навыки по управлению системным временем и настройке синхронизации времени.

# Список литературы{.unnumbered} 

::: {#refs}
:::
