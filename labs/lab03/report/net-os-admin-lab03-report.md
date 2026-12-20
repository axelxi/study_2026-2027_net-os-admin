---
## Front matter
title: "Отчёт по лабораторной работе №3"
subtitle: "Настройка DHCP-сервера"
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

Приобретение практических навыков по установке и конфигурированию DHCP-сервера. [@TUIS-lab][@tanenbaum_book_modern-os_ru]

# Задание

1. Установите на виртуальной машине server DHCP-сервер (см. раздел 3.4.1).  

2. Настройте виртуальную машину server в качестве DHCP-сервера для виртуальной внутренней сети (см. раздел 3.4.2).  

3. Проверьте корректность работы DHCP-сервера в виртуальной внутренней сети путём запуска виртуальной машины client и применения соответствующих утилит диагностики (см. раздел 3.4.3).  

4. Настройте обновление DNS-зоны при появлении в виртуальной внутренней сети новых узлов (см. раздел 3.4.4).  

5. Проверьте корректность работы DHCP-сервера и обновления DNS-зоны в виртуальной внутренней сети путём запуска виртуальной машины client и применения соответствующих утилит диагностики (см. раздел 3.4.5).  

6. Напишите скрипт для Vagrant, фиксирующий действия по установке и настройке DHCP-сервера во внутреннем окружении виртуальной машины server. Соответствующим образом внести изменения в Vagrantfile (см. раздел 3.4.6).  

# Выполнение лабораторной работы

**3.4.1. Установка DHCP-сервера**

На нашей ОС Windows переходим в PowerShell в наш рабочий каталог и запускаем виртуальную машину server ([рис. @fig:001]):

```
cd work/aeakunaeva/vagrant
vagrant up server
```

В запустившейся виртуальной машине server переходим под нашим пользователем в терминал как суперпользователь и устанавливаем dhcp [@robbins_book_bash_en]:

```
sudo -i
dnf -y install kea
```

![Установка dhcp](image/1.PNG){#fig:001 width=70%}

**3.4.2. Конфигурирование DHCP-сервера**

Сохраним на всякий случай конфигурационный файл ([рис. @fig:002]):

```
cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf__$(date -I)
```

Откроем файл /etc/kea/kea-dhcp4.conf на редактирование и внесём необходимые изменения (следующие скриншоты, ниже). После внесения изменений проверим правильность конфигурационного файла:

```
kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

И устраним ошибки, если они есть.

![Проверка корректности редактирования конфигурационных файлов](image/2.PNG){#fig:002 width=70%}

В конфигурационном файле /etc/kea/kea-dhcp4.conf заменим шаблон для domain-name, блок с доменными именами и зададим собственную конфигурацию dhcp-сети, удалив остальные примеры задания конфигураций подсетей ([рис. @fig:003]):

```
nano /etc/kea/kea-dhcp4.conf
```

*шаблон domain-name:*

```
{ "code": 15,
"data": "aeakunaeva.net"
},
{
"name": "domain-search",
"data": "aeakunaeva.net"
},
```

*блок с доменными именами:*

```
{ "name": "domain-name-servers",
"data": "192.168.1.1"
},
```

![Редактирование /etc/kea/kea-dhcp4.conf](image/3.PNG){#fig:003 width=70%}

Зададим собственную конфигурацию dhcp-сети, задав адрес подсети, диапазон адресов для распределения клиентам, адрес маршрутизатора и broadcast-адрес ([рис. @fig:004]-[рис. @fig:005])[@zarrelli_book_mastering-bash_en]:

```
"subnet4": [
{
"id": 1,
// specify subnet that DHCP is used
"subnet": "192.168.1.0/24",
// specify the range of IP addresses to be leased
"pools": [ { "pool": "192.168.1.30 - 192.168.1.199" } ],
"option-data": [
{
// specify your gateway
"name": "routers",
"data": "192.168.1.1"
}
]
}
],
```

![Редактирование /etc/kea/kea-dhcp4.conf](image/4.PNG){#fig:004 width=70%}

![Редактирование /etc/kea/kea-dhcp4.conf](image/5.PNG){#fig:005 width=70%}

Настроим привязку dhcpd к интерфейсу eth1 виртуальной машины server ([рис. @fig:006])[@newham_book_learning-bash_en]:

```
"interfaces-config": {
"interfaces": [ "eth1" ]
},
```

![Редактирование /etc/kea/kea-dhcp4.conf](image/6.PNG){#fig:006 width=70%}

Перезагрузим конфигурацию dhcpd и разрешим загрузку DHCP-сервера при запуске виртуальной машины server ([рис. @fig:007]):

```
systemctl --system daemon-reload
systemctl enable kea-dhcp4.service
```

Добавим запись для DHCP-сервера в конце файла прямой DNS-зоны /var/named/master/fz/aeakunaeva.net (следующий скриншот, ниже) и после перезапустим named:

```
nano /var/named/master/fz/aeakunaeva.net
systemctl restart named
```

Проверим, что можно обратиться к DHCP-серверу по имени. Т.к. пингование прошло успешно, то всё выполнено верно и исправлений не требуется:

```
ping dhcp.aeakunaeva.net
```

![Настройка DHCP-сервера](image/7.PNG){#fig:007 width=70%}

В конфигурационном файле /var/named/master/fz/aeakunaeva.net добавим запись для DHCP-сервера в конце файла прямой DNS-зоны ([рис. @fig:008]):

```
dhcp A 192.168.1.1
```

И в конце файла обратной зоны /var/named/master/rz/192.168.1 ([рис. @fig:009]):

```
1 PTR dhcp.aeakunaeva.net.
```

![Редактирование /var/named/master/fz/aeakunaeva.net](image/8.PNG){#fig:008 width=70%}

![Редактирование /var/named/master/rz/192.168.1](image/9.PNG){#fig:009 width=70%}

Внесём изменения в настройки межсетевого экрана узла server, разрешив работу с DHCP ([рис. @fig:010]):

```
firewall-cmd --list-services
firewall-cmd --get-services
firewall-cmd --add-service=dhcp
firewall-cmd --add-service=dhcp --permanent
```

Восстановим контекст безопасности в SELinux:

```
restorecon -vR /etc
restorecon -vR /var/named
restorecon -vR /var/lib/kea/
```

И после запустим DHCP-сервер:

```
systemctl start kea-dhcp4.service
```

![Запуск DHCP-сервера](image/10.PNG){#fig:010 width=70%}

В дополнительном терминале запустим мониторинг происходящих в системе процессов в реальном времени ([рис. @fig:011]):

```
tail -f /var/log/messages
```

![Мониторинг журнала событий](image/11.PNG){#fig:011 width=70%}

**3.4.3. Анализ работы DHCP-сервера**

Перед запуском виртуальной машины client в каталоге с проектом в нашей операционной системе Windows в подкаталоге vagrant/provision/client создадим файл 01-routing.sh. Открыв его на редактирование, пропишем в нём следующий скрипт ([рис. @fig:012]):


```
#!/bin/bash
echo "Provisioning script $0"
nmcli connection modify "eth1" ipv4.gateway "192.168.1.1"
nmcli connection up "eth1"
nmcli connection modify eth0 ipv4.never-default true
nmcli connection modify eth0 ipv6.never-default true
nmcli connection down eth0
nmcli connection up eth0
# systemctl restart NetworkManager
```

В Vagrantfile подключим этот скрипт в разделе конфигурации для клиента:

```
client.vm.provision "client routing",
type: "shell",
preserve_order: true,
run: "always",
path: "provision/client/01-routing.sh"
```

![Редактирование 01-routing.sh и Vagrantfile](image/12.PNG){#fig:012 width=70%}

Зафиксируем внесённые изменения для внутренних настроек виртуальной машины client и запустим её, введя в терминале PowerShell в рабочей директории ([рис. @fig:013]): 

```
vagrant up client --provision
```

Войдём в систему виртуальной машины client под нашим пользователем и откроем терминал. В терминале введём:

```
ifconfig
``` 

И тем самым выведем информацию о сетевых подключениях.

![Просмотр сетевых подключений на client](image/13.PNG){#fig:013 width=70%}

На машине server посмотрим список выданных адресов ([рис. @fig:014]):

```
cat /var/lib/kea/kea-leases4.csv
```

![Просмотр выданных адресов на server](image/14.PNG){#fig:014 width=70%}

**3.4.4. Настройка обновления DNS-зоны**

Создадим ключ на сервере с Bind9 (на виртуальной машине server) ([рис. @fig:015]):

```
mkdir -p /etc/named/keys
tsig-keygen -a HMAC-SHA512 DHCP_UPDATER > /etc/named/keys/dhcp_updater.key 
```

Поправим права доступа:

```
chown -R named:named /etc/named/keys
```

Подключим ключ в файле /etc/named.conf (следующий слайд):

```
nano /etc/named.conf
```

Из файла /etc/named/keys/dhcp_updater.key выведем через cat ключ схожего внешнего вида:

```
cat /etc/named/keys/dhcp_updater.key
```

```
key "DHCP_UPDATER" {
algorithm hmac-sha512;
secret
"psFFSGdUIwK36l1G82LOw15PuIH4W5uB8h/cw7F0XDsjniBbwm/59tM+V3ydcCs15VLpe2pxlUlggWi↪
};
```

Под суперпользователем отредактируем файл /etc/named/aeakunaeva.net:

```
nano /etc/named/aeakunaeva.net
```

Сделаем проверку конфигурационного файла, устраним ошибки, если будут:

```
named-checkconf
```

И перезапустим DNS-сервер:

```
systemctl restart named
```

Сформируем ключ для Kea. Файл ключа назовём /etc/kea/tsig-keys.json ([рис. @fig:018]):

```
touch /etc/kea/tsig-keys.json
```

Перенесём ключ на сервер Kea DHCP и перепишем его в формате json (следующий скриншот):

```
"tsig-keys": [
{
"name": "DHCP_UPDATER",
"algorithm": "hmac-sha512",
"secret": "[наш ключ]
}
],
```

![Создание ключа для DHCP-сервера](image/15.PNG){#fig:015 width=70%}

В файле /etc/named.conf подключим ключ ([рис. @fig:016]):
 
```
include "/etc/named/keys/dhcp_updater.key";
```

![Редактирование /etc/named.conf](image/16.PNG){#fig:016 width=70%}

Под суперпользователем отредактируем файл /etc/named/aeakunaeva.net, разрешив обновление зоны: ([рис. @fig:017]):

```
zone "aeakunaeva.net" IN {
type master;
file "master/fz/aeakunaeva.net";
update-policy {
grant DHCP_UPDATER wildcard *.aeakunaeva.net A DHCID;
};
};
zone "1.168.192.in-addr.arpa" IN {
type master;
file "master/rz/192.168.1";
update-policy {
grant DHCP_UPDATER wildcard *.1.168.192.in-addr.arpa PTR DHCID;
};
};
```

![Редактирование /etc/named/aeakunaeva.net](image/17.PNG){#fig:017 width=70%}

Сменим владельца и поправим права доступа ([рис. @fig:018]):

```
chown kea:kea /etc/kea/tsig-keys.json
chmod 640 /etc/kea/tsig-keys.json
```

Настроим в файле /etc/kea/kea-dhcp-ddns.conf (следующие скриншоты):

```
nano /etc/kea/kea-dhcp-ddns.conf
```

Изменим владельца файла:

```
chown kea:kea /etc/kea/kea-dhcp-ddns.conf
```

![Настройка обновления DNS-зоны](image/18.PNG){#fig:018 width=70%}

Просмотрим наш ключ ([рис. @fig:019]):

![Ключ](image/19.PNG){#fig:019 width=70%}

Отредактируем файл /etc/kea/kea-dhcp-ddns.conf ([рис. @fig:020]):
 
```
{ "DhcpDdns":
{
"ip-address": "127.0.0.1",
"port": 53001,
"control-socket": {
"socket-type": "unix",
"socket-name": "/run/kea/kea-ddns-ctrl-socket"
},
<?include "/etc/kea/tsig-keys.json"?>
"forward-ddns" : {
"ddns-domains" : [
{
"name": "user.net.",
"key-name": "DHCP_UPDATER",
"dns-servers": [
{ "ip-address": "192.168.1.1" }
]
}
]
},
"reverse-ddns" : {
"ddns-domains" : [
{
"name": "1.168.192.in-addr.arpa.",
"key-name": "DHCP_UPDATER",
"dns-servers": [
{ "ip-address": "192.168.1.1" }
]
}
]
},
"loggers": [
{
"name": "kea-dhcp-ddns",
"output_options": [
{
"output": "stdout",
"pattern": "%-5p %m\n"
}
],
"severity": "INFO",
"debuglevel": 0
}
]
}
}
```

![Редактирование /etc/kea/kea-dhcp-ddns.conf](image/20.PNG){#fig:020 width=70%}

Проверим файл на наличие возможных синтаксических ошибок ([рис. @fig:021]):

```
kea-dhcp-ddns -t /etc/kea/kea-dhcp-ddns.conf
```

Запустим службу ddns:

```
systemctl enable --now kea-dhcp-ddns.service
```

Проверим статус работы службы:

```
systemctl status kea-dhcp-ddns.service
```

![Настройка обновления DNS-зоны](image/21.PNG){#fig:021 width=70%}

Внесите изменения в конфигурационный файл /etc/kea/kea-dhcp4.conf, добавив в него разрешение на динамическое обновление DNS-записей с локального узла прямой и обратной зон ([рис. @fig:022]):

```
"dhcp-ddns": {
"enable-updates": true
},
"ddns-qualifying-suffix": "aeakunaeva.net",
"ddns-override-client-update": true,
```

![Редактирование /etc/kea/kea-dhcp4.conf](image/22.PNG){#fig:022 width=70%}

Проверим файл на наличие возможных синтаксических ошибок ([рис. @fig:023]):

```
kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

Перезапустим DHCP-сервер и проверим статус (всё успешно запущено):

```
systemctl restart kea-dhcp4.service
systemctl status kea-dhcp4.service
```

![Настройка обновления DNS-зоны](image/23.PNG){#fig:023 width=70%}

На машине client переполучим адрес ([рис. @fig:024]):

```
nmcli connection down eth1
nmcli connection up eth1
```

В каталоге прямой DNS-зоны /var/named/master/fz появится файл aeakunaeva.net.jnl, в котором в бинарном файле автоматически вносятся изменения записей зоны.

![Переполучение адреса на client](image/24.PNG){#fig:024 width=70%}

**3.4.5. Анализ работы DHCP-сервера после настройки обновления DNS-зоны**

На виртуальной машине client под нашим пользователем aeakunaeva откроем терминал и с помощью утилиты dig убедимся в наличии DNS-записи о клиенте в прямой DNS-зоне ([рис. @fig:025]):

```
dig @192.168.1.1 client.aeakunaeva.net
```

Сервер будет найден и обозначен в выведенной информации.

![Анализ работы DHCP-сервера после настройки обновления DNS-зоны](image/25.PNG){#fig:025 width=70%}

**3.4.6. Внесение изменений в настройки внутреннего окружения виртуальной машины**

На server перейдём в каталог для внесения изменений в настройки внутреннего окружения /vagrant/provision/server/, создадим в нём каталог dhcp, в который поместим в соответствующие подкаталоги конфигурационные файлы DHCP ([рис. @fig:026]):

```
cd /vagrant/provision/server
mkdir -p /vagrant/provision/server/dhcp/etc/kea
cp -R /etc/kea/* /vagrant/provision/server/dhcp/etc/kea/
```

Заменим конфигурационные файлы DNS-сервера:

```
cd /vagrant/provision/server/dns/
cp -R /var/named/* /vagrant/provision/server/dns/var/named/
cp -R /etc/named/* /vagrant/provision/server/dns/etc/named/
```

И создадим исполняемый файл dhcp.sh, отредактируем (следующий скриншот):

```
touch dhcp.sh
chmod +x dhcp.sh
nano dhcp.sh
```

![Внесение изменений в настройки внутреннего окружения server](image/26.PNG){#fig:026 width=70%}

Открыв dhcp.sh на редактирование, пропишем в нём следующий скрипт: ([рис. @fig:027]):
 
```
#!/bin/bash
echo "Provisioning script $0"
echo "Install needed packages"
dnf -y install kea
echo "Copy configuration files"
cp -R /vagrant/provision/server/dhcp/etc/kea/* /etc/kea/
echo "Fix permissions"
chown -R kea:kea /etc/kea
chmod 640 /etc/kea/tsig-keys.json
restorecon -vR /etc
restorecon -vR /var/lib/kea
echo "Configure firewall"
firewall-cmd --add-service dhcp
firewall-cmd --add-service dhcp --permanent
echo "Start dhcpd service"
systemctl --system daemon-reload
```

![Редактирование dhcp.sh](image/27.PNG){#fig:027 width=70%}

Вне виртуальных машин для отработки созданных скриптов во время загрузки server в конфигурационном файле Vagrantfile добавим в соответствующий раздел конфигураций для сервера ([рис. @fig:028]):

```
server.vm.provision "server dhcp",
type: "shell",
preserve_order: true,
path: "provision/server/dhcp.sh"
```

![Редактирование Vagrantfile](image/28.PNG){#fig:028 width=70%}


# Контрольные вопросы

1. В каких файлах хранятся настройки сетевых подключений?  

В современных системах в профилях NetworkManager (/etc/NetworkManager/system-connections/*.nmconnection); также /etc/sysconfig/network-scripts/ifcfg-* (традиционно), /etc/resolv.conf (DNS).  

2. За что отвечает протокол DHCP?  

Автоматическое предоставление узлам сетевых параметров: IP-адреса, маски, шлюза по умолчанию, DNS-серверов, домена и др.; работает по модели "клиент-сервер" через UDP (сервер: порт 67, клиент: 68).  

3. Поясните принцип работы протокола DHCP. Какими сообщениями обмениваются клиент и сервер, используя протокол DHCP?  

DORA: Discover (клиент ищет сервер, broadcast) - Offer (сервер предлагает адрес) - Request (клиент запрашивает предложенный адрес) - Ack (сервер подтверждает выдачу/параметры). Дополнительно: NAK (отказ), Release (освобождение), Inform (запрос параметров без адреса).  

4. В каких файлах обычно находятся настройки DHCP-сервера? За что отвечает каждый из файлов?  

Для Kea: /etc/kea/kea-dhcp4.conf - основная конфигурация (подсети, пулы, опции, интерфейсы), /etc/kea/kea dhcp-ddns.conf - настройки динамического обновления DNS, /etc/kea/tsig-keys.json - TSIG-ключи, /var/lib kea/kea-leases4.csv - база выданных адресов (аренд).  

5. Что такое DDNS? Для чего применяется DDNS?  

Dynamic DNS - автоматическое обновление записей DNS-зоны при изменении IP/появлении нового узла (например, при выдаче адреса DHCP-сервером обновляются A- и PTR-записи через TSIG).  

6. Какую информацию можно получить, используя утилиту ifconfig? Приведите примеры с использованием различных опций.  

Состояние интерфейсов: IP-адрес, маска, MAC, флаги, статистика RX/TX. ([рис. @fig:029]):  

- *ifconfig -a*: Выводит полную подробную информацию обо всех интерфейсах (eth0, eth1, lo).  

- *ifconfig -s*: Выводит краткую сводную таблицу (по одной строке на интерфейс) с колонками: MTU, RX-OK, RX-ERR, TX-OK, TX-ERR и т.д. Удобно для быстрой оценки.  

- *ifconfig -v*: Выводит подробную информацию (в данном случае аналогично -a, видно, что счетчики пакетов немного изменились).  

![Контрольный вопрос №6](image/q6.PNG){#fig:029 width=70%}

7. Какую информацию можно получить, используя утилиту ping? Приведите примеры с использованием различных опций.  

Доступность узла и время отклика (RTT), потери пакетов. ([рис. @fig:030]):  

- *ping -D 192.168.1.1*: Опция -D добавляет вывод меток времени (timestamps) в квадратных скобках (например, [1792277617.040555]) для каждого полученного пакета. По итогам видно: 4 пакета отправлено, 4 получено, потерь 0%, среднее время отклика (avg) - 0.073 ms.  

- *ping -m 192.168.1.1*: Команда выдала ошибку invalid argument: '192.168.1.1'. Опция -m ожидает свой аргумент (например, значение TTL), а не IP-адрес напрямую.  

- *ping -h*: Выводит справку по доступным опциям. Из неё видно, что опция -c <count> позволяет задать количество пакетов, -D - печатать метки времени, -a - звуковой сигнал при ответе.  

![Контрольный вопрос №7](image/q7.PNG){#fig:030 width=70%}


# Выводы

Я приобрела практические навыки по установке и конфигурированию DHCP-сервера.

# Список литературы{.unnumbered} 

::: {#refs}
:::
