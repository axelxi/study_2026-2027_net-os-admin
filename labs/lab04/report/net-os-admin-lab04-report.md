---
## Front matter
title: "Отчёт по лабораторной работе №4"
subtitle: "Базовая настройка HTTP-сервера Apache"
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

Приобретение практических навыков по установке и базовому конфигурированию HTTP-сервера Apache. [@TUIS-lab][@tanenbaum_book_modern-os_ru]

# Задание

1. Установите необходимые для работы HTTP-сервера пакеты (см. раздел 4.4.1).  

2. Запустите HTTP-сервер с базовой конфигурацией и проанализируйте его работу (см. разделы 4.4.2 и 4.4.3).  

3. Настройте виртуальный хостинг (см. раздел 4.4.4).  

4. Напишите скрипт для Vagrant, фиксирующий действия по установке и настройке HTTP-сервера во внутреннем окружении виртуальной машины server. Соответствующим образом внесите изменения в Vagrantfile (см. раздел 4.4.5).  

# Выполнение лабораторной работы

**4.4.1. Установка HTTP-сервера**

На нашей ОС Windows переходим в PowerShell в наш рабочий каталог и запускаем виртуальную машину server ([рис. @fig:001]):

```
cd work/aeakunaeva/vagrant
vagrant up server
```

В запустившейся виртуальной машине server переходим под нашим пользователем в терминал как суперпользователь и устанавливаем из репозитория стандартный веб-сервер (HTTP-сервер и утилиты httpd,
криптоутилиты и пр.):

```
LANG=C yum grouplist
dnf -y groupinstall "Basic Web Server"
```

![Установка утилит для HTTP-сервера](image/1.PNG){#fig:001 width=70%}

**4.4.2. Базовое конфигурирование HTTP-сервера**

Внесём изменения в настройки межсетевого экрана узла server, разрешив работу с http ([рис. @fig:002])[@robbins_book_bash_en]:

```
firewall-cmd --list-services
firewall-cmd --get-services
firewall-cmd --add-service=http
firewall-cmd --add-service=http --permanent
```

Активируем и запустим HTTP-сервер, а через лог системных сообщений (следующий скриншот) проверим, что всё успешно запущено:

```
systemctl enable httpd
systemctl start httpd
```

![Базовое конфигурирование HTTP-сервера](image/2.PNG){#fig:002 width=70%}

В дополнительном терминале запустим в режиме реального времени расширенный лог системных сообщений, чтобы проверить корректность работы системы ([рис. @fig:003]):

```
journalctl -x -f
```

![Расширенный лог системных сообщений](image/3.PNG){#fig:003 width=70%}

**4.4.3. Анализ работы HTTP-сервера**

Запустим через PowerShell из рабочей директории виртуальную машину client и в терминале как суперпользователь просмотрим лог ошибок работы веб-сервера ([рис. @fig:004]):

```
tail -f /var/log/httpd/error_log
```

![Лог ошибок веб-сервера на client](image/4.PNG){#fig:004 width=70%}


На виртуальной машине server запустим мониторинг доступа к веб-серверу ([рис. @fig:005])[@zarrelli_book_mastering-bash_en]:

```
tail -f /var/log/httpd/access_log
```

И на ВМ client откроем браузер и в адресной строке введём 192.168.1.1 - на что получим тестовую страницу HTTP-сервера с базовой информацией.

![Мониторинг досутпа к веб-серверу на server](image/5.PNG){#fig:005 width=70%}

**4.4.4. Настройка виртуального хостинга для HTTP-сервера**

Остановим работу DNS-сервера для внесения изменений в файлы описания DNS-зон ([рис. @fig:006])[@newham_book_learning-bash_en]:

```
systemctl stop named
```

Добавим запись для HTTP-сервера в конце файлов прямой DNS-зоны /var/named/master/fz/aeakunaeva.net и в конце файла обратной зоны /var/named/master/rz/192.168.1 (следующие скриншоты).

Перезапустим DNS-сервер:

```
systemctl start named
```

В каталоге /etc/httpd/conf.d создадим файлы server.aeakunaeva.net.conf и www.aeakunaeva.net.conf:

```
cd /etc/httpd/conf.d
touch server.aeakunaeva.net.conf
touch www.aeakunaeva.net.conf
```

Откроем на редактирование файлы server.aeakunaeva.net.conf и www.aeakunaeva.net.conf и отредактируем (следующие скриншоты):

```
nano server.aeakunaeva.net.conf
nano www.aeakunaeva.net.conf
```

![Внесение изменений в файлы описания DNS-зон](image/6.PNG){#fig:006 width=70%}
 
В конфигурационном файле /var/named/master/fz/aeakunaeva.net  ([рис. @fig:007]):

```
www A 192.168.1.1
```

И в конце файла обратной зоны /var/named/master/rz/192.168.1 ([рис. @fig:008]):

```
1 PTR www.aeakunaeva.net.
```

![Редактирование /var/named/master/fz/aeakunaeva.net](image/7.PNG){#fig:007 width=70%}

![Редактирование /var/named/master/rz/192.168.1](image/8.PNG){#fig:008 width=70%}

В конфигурационном файле server.aeakunaeva.net.conf пропишем ([рис. @fig:009]):
 
```
<VirtualHost *:80>
ServerAdmin webmaster@aeakunaeva.net
DocumentRoot /var/www/html/server.aeakunaeva.net
ServerName server.aeakunaeva.net
ErrorLog logs/server.aeakunaeva.net-error_log
CustomLog logs/server.aeakunaeva.net-access_log common
</VirtualHost>
```

![Редактирование server.aeakunaeva.net.conf](image/9.PNG){#fig:009 width=70%}
 
Откроем на редактирование файл www.aeakunaeva.net.conf и внесём следующее содержание ([рис. @fig:010]):

```
<VirtualHost *:80>
ServerAdmin webmaster@aeakunaeva.net
DocumentRoot /var/www/html/www.aeakunaeva.net
ServerName www.aeakunaeva.net
ErrorLog logs/www.aeakunaeva.net-error_log
CustomLog logs/www.aeakunaeva.net-access_log common
</VirtualHost>
```

![Редактирование www.aeakunaeva.net.conf](image/10.PNG){#fig:010 width=70%}

Перейдём в каталог /var/www/html, в котором должны находиться файлы с содержимым (контентом) веб-серверов, и создадим тестовые страницы для виртуальных веб-серверов server.aeakunaeva.net и www.aeakunaeva.net. Для виртуального веб-сервера server.user.net ([рис. @fig:011]):

```
cd /var/www/html
mkdir server.aeakunaeva.net
cd /var/www/html/server.aeakunaeva.net
touch index.html
```

Через echo в файл index.html внесём изменения:

```
echo "Welcome to the server.user.net server." >> index.html
```

И выведем через cat:

```
cat index.html
```

Для виртуального веб-сервера www.aeakunaeva.net:

```
cd /var/www/html
mkdir www.aeakunaeva.net
cd /var/www/html/www.aeakunaeva.net
touch index.html
```

Через echo в файл index.html внесём изменения

```
echo "Welcome to the www.aeakunaeva.net server." >> index.html
```

И выведем через cat:

```
cat index.html
```

Скорректируем права доступа в каталог с веб-контентом:

```
chown -R apache:apache /var/www
```

Восстановим контекст безопасности в SELinux:

```
restorecon -vR /etc
restorecon -vR /var/named
restorecon -vR /var/www
```

И перезапустим HTTP-сервер:

```
systemctl restart httpd
```

![Создание тестовых страниц веб-серверов](image/11.PNG){#fig:011 width=70%}

На виртуальной машине client убедимся в корректном доступе к веб-серверу по адресам server.aeakunaeva.net и www.aeakunaeva.net в адресной строке веб-браузера. Откроются страницы с ранее упомянутым содержимым ([рис. @fig:012]):

![Тестовые страницы адресов](image/12.PNG){#fig:012 width=70%}

**4.4.5. Внесение изменений в настройки внутреннего окружения виртуальной машины**

На виртуальной машине server перейдём в каталог для внесения изменений в настройки внутреннего окружения /vagrant/provision/server/, создадим в нём каталог http, в который поместим в соответствующие подкаталоги конфигурационные файлы HTTP-сервера ([рис. @fig:013]):

```
cd /vagrant/provision/server
mkdir -p /vagrant/provision/server/http/etc/httpd/conf.d
mkdir -p /vagrant/provision/server/http/var/www/html
cp -R /etc/httpd/conf.d/* /vagrant/provision/server/http/etc/httpd/conf.d/
cp -R /var/www/html/* /vagrant/provision/server/http/var/www/html
```

Заменим конфигурационные файлы DNS-сервера:

```
cd /vagrant/provision/server/dns/
cp -R /var/named/* /vagrant/provision/server/dns/var/named/
```

Создадим исполняемый файл http.sh:

```
touch http.sh
chmod +x http.sh
```

И отредактируем его (следующий скриншот):

```
nano http.sh
```

![Внесение изменений в настройки внутреннего окружения server](image/13.PNG){#fig:013 width=70%}

В файле http.sh пропишем следующий скрипт ([рис. @fig:014]):

```
#!/bin/bash
echo "Provisioning script $0"
echo "Install needed packages"
dnf -y groupinstall "Basic Web Server"
echo "Copy configuration files"
cp -R /vagrant/provision/server/http/etc/httpd/* /etc/httpd
cp -R /vagrant/provision/server/http/var/www/* /var/www
chown -R apache:apache /var/www
restorecon -vR /etc
restorecon -vR /var/www
echo "Configure firewall"
firewall-cmd --add-service=http
firewall-cmd --add-service=http --permanent
echo "Start http service"
systemctl enable httpd
systemctl start httpd
```

![Редактирование http.sh](image/14.PNG){#fig:014 width=70%}

Вне виртуальных машин для отработки созданных скриптов во время загрузки server в конфигурационном файле Vagrantfile добавим в раздел конфигураций для сервера ([рис. @fig:015]):

```
server.vm.provision "server http",
type: "shell",
preserve_order: true,
path: "provision/server/http.sh"
```

![Редактирование Vagrantfile](image/15.PNG){#fig:015 width=70%}


# Контрольные вопросы

1. **Через какой порт по умолчанию работает Apache?**  

TCP 80 (HTTP), для HTTPS 443.  

2. **Под каким пользователем запускается Apache и к какой группе относится этот пользователь?**  

Демон httpd работает от пользователя apache и группы apache.  

3. **Где располагаются лог-файлы веб-сервера? Что можно по ним отслеживать?**  

/var/log/httpd/access_log (запросы клиентов: IP, время, метод, URL, код ответа, размер) и /var/log/httpd/error_log (ошибки запуска, проблемы с доступом к файлам, ошибки конфигурации).  

4. **Где по умолчанию содержится контент веб-серверов?**  

/var/www/html (корневой каталог DocumentRoot по умолчанию).  

5. **Каким образом реализуется виртуальный хостинг? Что он даёт?**  

Через директивы <VirtualHost *:80> в отдельных файлах /etc/httpd/conf.d/*.conf с указанием ServerName, DocumentRoot, ErrorLog, CustomLog. Позволяет на одном IP/сервере обслуживать несколько сайтов (доменов) с разным контентом и настройками.  


# Выводы

Я приобрела практические навыки по установке и базовому конфигурированию HTTP-сервера Apache.

# Список литературы{.unnumbered} 

::: {#refs}
:::
