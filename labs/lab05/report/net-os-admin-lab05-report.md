---
## Front matter
title: "Отчёт по лабораторной работе №5"
subtitle: "Расширенная настройка HTTP-сервера Apache"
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

Приобретение практических навыков по расширенному конфигурированию HTTP-сервера Apache в части безопасности и возможности использования PHP. [@TUIS-lab][@tanenbaum_book_modern-os_ru]

# Задание

1. Сгенерируйте криптографический ключ и самоподписанный сертификат безопасности для возможности перехода веб-сервера от работы через протокол HTTP к работе через протокол HTTPS (см. раздел 5.4.1).  

2. Настройте веб-сервер для работы с PHP (см. раздел 5.4.2).  

3. Напишите (или скорректируйте) скрипт для Vagrant, фиксирующий действия по расширенной настройке HTTP-сервера во внутреннем окружении виртуальной машины server (см. раздел 5.4.3).  

# Выполнение лабораторной работы

**5.4.1. Конфигурирование HTTP-сервера для работы через протокол HTTPS**

На нашей ОС Windows переходим в PowerShell в наш рабочий каталог и запускаем виртуальную машину server ([рис. @fig:001]-[рис. @fig:002]-[рис. @fig:003]):

```
cd work/aeakunaeva/vagrant
vagrant up server
```

На виртуальной машине server войдём под нашим пользователем и откроем терминал. Перейдём в режим суперпользователя:

```
sudo -i
```

В каталоге /etc/ssl создадим каталог private:

```
mkdir -p /etc/pki/tls/private
ln -s /etc/pki/tls/private /etc/ssl/private
cd /etc/pki/tls/private
```

Сгенерируем ключ и сертификат:

```
openssl req -x509 -nodes -newkey rsa:2048 -keyout www.aeakunaeva.net.key -out
www.aeakunaeva.net.crt mv www.aeakunaeva.net.crt /etc/pki/tls/certs
```

После заполняем сертификат и перейдём в каталог с конфигурационными файлами:

```
cd /etc/httpd/conf.d
```

Откроем на редактирование файл /etc/httpd/conf.d/www.aeakunaeva.net.conf и заменим его содержимое (на следующем скриншоте):

```
nano /etc/httpd/conf.d/www.aeakunaeva.net.conf
```

Внесём изменения в настройки межсетевого экрана на сервере, разрешив работу с https:

```
firewall-cmd --list-services
firewall-cmd --get-services
firewall-cmd --add-service=https
firewall-cmd --add-service=https --permanent
firewall-cmd --reload
```

Перезапустим веб-сервер:

```
systemctl restart httpd
```

![Конфигурирование HTTP-сервера для работы через протокол HTTPS](image/1.PNG){#fig:001 width=70%}

![Конфигурирование HTTP-сервера для работы через протокол HTTPS](image/2.PNG){#fig:002 width=70%}

![Конфигурирование HTTP-сервера для работы через протокол HTTPS](image/3.PNG){#fig:003 width=70%}

В файл /etc/httpd/conf.d/www.aeakunaeva.net.conf добавим ([рис. @fig:004])[@robbins_book_bash_en]:
 
```
<VirtualHost *:80>
ServerAdmin webmaster@aeakunaeva.net
DocumentRoot /var/www/html/www.aeakunaeva.net
ServerName www.aeakunaeva.net
ServerAlias www.aeakunaeva.net
ErrorLog logs/www.aeakunaeva.net-error_log
CustomLog logs/www.aeakunaeva.net-access_log common
RewriteEngine on
RewriteRule ^(.*)$ https://%{HTTP_HOST}$1 [R=301,L]
</VirtualHost>
<IfModule mod_ssl.c>
<VirtualHost *:443>
SSLEngine on
ServerAdmin webmaster@aeakunaeva.net
DocumentRoot /var/www/html/www.aeakunaeva.net
ServerName www.aeakunaeva.net
ServerAlias www.aeakunaeva.net
ErrorLog logs/www.aeakunaeva.net-error_log
CustomLog logs/www.aeakunaeva.net-access_log common
SSLCertificateFile /etc/ssl/certs/www.aeakunaeva.net.crt
SSLCertificateKeyFile /etc/ssl/private/www.aeakunaeva.net.key
</VirtualHost>
</IfModule>
```

![Редактирование /etc/httpd/conf.d/www.aeakunaeva.net.conf](image/4.PNG){#fig:004 width=70%}

На виртуальной машине client в строке браузера введите название веб-сервера www.aeakunaeva.net и убедимся, что произойдёт автоматическое переключение на работу по протоколу HTTPS. На открывшейся странице с сообщением о незащищённости соединения нажмём кнопку «Дополнительно», затем добавим адрес нашего сервера в постоянные исключения. Затем просмотрим содержание сертификата (нажмём на значок с замком в адресной строке и кнопку «Подробнее») ([рис. @fig:005]-[рис. @fig:006]):

![Браузер с протоколом HTTPS на client](image/5.PNG){#fig:005 width=70%}

![Браузер с протоколом HTTPS на client](image/6.PNG){#fig:006 width=70%}

**5.4.2. Конфигурирование HTTP-сервера для работы с PHP**

На server установим пакеты для работы с PHP ([рис. @fig:007])[@zarrelli_book_mastering-bash_en]:

```
dnf -y install php
```

В каталоге /var/www/html/www.aeakunaeva.net заменим файл index.html на index.php следующего содержания:

```
<?php
phpinfo();
?>
```

```
cd /var/www/html/www.aeakunaeva.net
mv index.html index.php
nano index.php
cat index.php
```

Скорректируем права доступа в каталог с веб-контентом:

```
chown -R apache:apache /var/www
```

Восстановим контекст безопасности в SELinux:

```
restorecon -vR /etc
restorecon -vR /var/www
```

Перезапустим HTTP-сервер:

```
systemctl restart httpd
```

![Конфигурирование HTTP-сервера для работы с PHP](image/7.PNG){#fig:007 width=70%}

На виртуальной машине client в строке браузера введём название веб-сервера www.aeakunaeva.net и убедимся, что будет выведена страница с информацией об используемой на веб-сервере версии PHP ([рис. @fig:008])[@newham_book_learning-bash_en]:

![Страница PHP на client](image/8.PNG){#fig:008 width=70%}

**5.4.3. Внесение изменений в настройки внутреннего окружения виртуальной машины**

На виртуальной машине server перейдём в каталог для внесения изменений в настройки внутреннего окружения /vagrant/provision/server/http и в соответствующие каталоги скопируйте конфигурационные файлы ([рис. @fig:009]):

```
cp -R /etc/httpd/conf.d/* /vagrant/provision/server/http/etc/httpd/conf.d
cp -R /var/www/html/* /vagrant/provision/server/http/var/www/html
mkdir -p /vagrant/provision/server/http/etc/pki/tls/private
mkdir -p /vagrant/provision/server/http/etc/pki/tls/certs
cp -R /etc/pki/tls/private/www.user.net.key /vagrant/provision/server/http/etc/pki/tls/private
cp -R /etc/pki/tls/certs/www.user.net.crt /vagrant/provision/server/http/etc/pki/tls/certs
```

![Внесение изменений в настройки внутреннего окружения server](image/9.PNG){#fig:009 width=70%}

В имеющийся скрипт /vagrant/provision/server/http.sh внесите изменения, до-
бавив установку PHP и настройку межсетевого экрана, разрешающую работать
с https ([рис. @fig:010]):

![Редактирование http.sh](image/10.PNG){#fig:010 width=70%}


# Контрольные вопросы

1. **В чём отличие HTTP от HTTPS?**  

HTTPS - это HTTP поверх TLS/SSL: весь трафик шифруется, обеспечивается аутентификация сервера сертификатом и целостность сообщений. HTTP передаёт данные открытым текстом.  

2. **Каким образом обеспечивается безопасность контента веб-сервера при работе через HTTPS?**  

Асимметричное шифрование для аутентификации и обмена ключами (сертификат открытого ключа, подписанный CA), симметричное шифрование сессионным ключом для конфиденциальности, коды аутентичности сообщений (MAC) для целостности.  

3. **Что такое сертификационный центр? Приведите пример.**  

CA (Certification authority) - компонент, который выпускает, подписывает и управляет сертификатами открытых ключей, подтверждая принадлежность ключа владельцу ([рис. @fig:011]):

![Контрольный вопрос №3](image/q3.PNG){#fig:011 width=70%}


# Выводы

Я приобрела практические навыки по расширенному конфигурированию HTTP-сервера Apache в части безопасности и возможности использования PHP.

# Список литературы{.unnumbered} 

::: {#refs}
:::
