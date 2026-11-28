---
## Front matter
title: "Отчёт по лабораторной работе №13"
subtitle: "Настройка NFS"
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

Приобретение навыков настройки сервера NFS для удалённого доступа к ресурсам. [@TUIS-lab][@tanenbaum_book_modern-os_ru]

# Задание

1. Установите и настройте сервер NFSv4 (см. раздел 13.4.1).  

2. Подмонтируйте удалённый ресурс на клиенте (см. раздел 13.4.2).  

3. Подключите каталог с контентом веб-сервера к дереву NFS (см. раздел 13.4.3).  

4. Подключите каталог для удалённой работы вашего пользователя к дереву NFS (см. раздел 13.4.4).  

5. Напишите скрипты для Vagrant, фиксирующие действия по установке и настройке сервера NFSv4 во внутреннем окружении виртуальных машин server и client. Соответствующим образом внесите изменения в Vagrantfile (см. раздел 13.4.5).  

# Выполнение лабораторной работы

**13.4.1. Настройка сервера NFSv4**

На виртуальной машине server в терминале как суперпользователь установим нужное ПО для работы с NFS ([рис. @fig:001]):

```
dnf -y install nfs-utils
```

![Установка NFS на server](image/1.PNG){#fig:001 width=70%}

Далее создадим корневой каталог для работы с NFS, доступный всем пользователям нашей сети ([рис. @fig:002])[@robbins_book_bash_en]:

```
mkdir -p /srv/nfs
```

В файле /etc/exports через команду echo пропишем в конец подключаемый через NFS общий каталог с доступом на чтение:

```
echo "/srv/nfs *(ro)" >> /etc/exports
```

Зададим для этого общего каталога контекст безопасности NFS и применим настройку SELinux к файловой системе:

```
semanage fcontext -a -t nfs_t "/srv/nfs(/.*)?"
restorecon -vR /srv/nfs
```

Запустим сервер NFS:

```
systemctl start nfs-server.service
systemctl enable nfs-server.service
```

И настроим межсетевой экран (фаерволл) для работы сервера NFS:

```
firewall-cmd --add-service=nfs
firewall-cmd --add-service=nfs --permanent
firewall-cmd --reload
```

![Настройка каталогов и межсетевого экрана дял NFS](image/2.PNG){#fig:002 width=70%}

На виртуальной машине client в терминале под суперпользователем также установим ПО для работы с NFS ([рис. @fig:003]):

```
dnf -y install nfs-utils
```

![Установка NFS на client](image/3.PNG){#fig:003 width=70%}

Также на client попробуем посмотреть имеющиеся подмонтированные удалённые
ресурсы ([рис. @fig:004]):

```
showmount -e server.aeakunaeva.net
```

При выполнении команды возникает ошибка clnt_create: RPC: Unable to receive. Это связано с тем, что на сервере в межсетевом экране открыт только сервис nfs, но не открыты сервисы rpc-bind и mountd, необходимые для работы RPC-запросов.  

После остановки сервиса firewalld на server успешно выполняется и выводит список экспортированных каталогов: /srv/nfs *. Это подтверждает, что проблема была связана с настройками межсетевого экрана. После добавления сервисов rpc-bind и mountd в firewall команда работает корректно при включенном фаерволе.

![Просмотр подмонтированных удалённыъ ресурсов на client](image/4.PNG){#fig:004 width=70%}

В начале команды по отклчюению и вклчюению сервиса межсетевого экрана на server для проверки работоспособности удалённого просмотра подмонтированных ресурсов на client ([рис. @fig:005])[@zarrelli_book_mastering-bash_en]:

```
systemctl stop firewalld.service
systemctl start firewalld
```

Также на servre посмотрим, какие службы задействованы при удалённом монтировании ([рис. @fig:006])[@newham_book_learning-bash_en]:

```
lsof | grep TCP
lsof | grep UDP
```

И добавим службы rpc-bind и mountd в настройки межсетевого экрана ([рис. @fig:007]):

```
firewall-cmd --get-services
firewall-cmd --add-service=mountd --add-service=rpc-bind
firewall-cmd --add-service=mountd --add-service=rpc-bind --permanent
firewall-cmd --reload
```

![Действия с сервисом межсетевого экрана](image/5.PNG){#fig:005 width=70%}

![Просмотр служб удалённого монтирования](image/6.PNG){#fig:006 width=70%}

![Добавление служб в настройки межсетевого экрана](image/7.PNG){#fig:007 width=70%}

**13.4.2. Монтирование NFS на клиенте**

На client создадим каталог, в который будет монтироваться удалённый ресурс, и подмонтируем дерево NFS  ([рис. @fig:008]):

```
mkdir -p /mnt/nfs
mount server.aeakunaeva.net:/srv/nfs /mnt/nfs
```

Проверим, что общий ресурс NFS подключён правильно:

```
mount
```

В выводе команды mount присутствует запись server.aeakunaeva.net:/srv/nfs on /mnt/nfs type nfs4 (rw,relatime,vers=4.2,...), что означает, что удалённый ресурс /srv/nfs с сервера server.aeakunaeva.net успешно смонтирован в локальный каталог /mnt/nfs с правами чтения и записи (rw).

![Монтирование NFS](image/8.PNG){#fig:008 width=70%}

Также на client через echo добавим в конец файла /etc/fstab запись ([рис. @fig:009]):

```
server.aeakunaeva.net:/srv/nfs /mnt/nfs nfs _netdev 0 0
```

Здесь: server.aeakunaeva.net:/srv/nfs - экспортируемый ресурс, /mnt/nfs - точка монтирования, nfs - тип файловой системы, _netdev - опция, указывающая системе дождаться поднятия сети перед монтированием, 0 0 - отключение проверки dump и fsck.  

И проверим наличие автоматического монтирования удалённых ресурсов при запуске операционной системы (успешно, все службы активны):

```
systemctl status remote-fs.target
```

После перезапустим client:

```
reboot
```

![Изменение настроек для удалённого монтирования на client](image/9.PNG){#fig:009 width=70%}

После перезапуска зайдём как суперпользователь и снова промонтируем для проверки автоматического подключения удалённого ресурса (успешно) ([рис. @fig:010]):

![Повторное монтирование](image/10.PNG){#fig:010 width=70%}

**13.4.3. Подключение каталогов к дереву NFS**
 
На server создадим общий каталог, в который затем будет подмонтирован каталог с контентом веб-сервера ([рис. @fig:011]-[рис. @fig:012]):

```
mkdir -p /srv/nfs/www
```

Подмонтируем каталог web-сервера:

```
mount -o bind /var/www/ /srv/nfs/www/
```

Проверим, что отображается в каталоге /srv/nfs:

```
ls -la /srv/fs
```

Теперь в каталоге /srv/nfs два каталога: home и www.  

В файл /etc/exports через echo в конец добавим экспорт каталога веб-сервера с удалённого ресурса:

```
echo "/srv/nfs/www 192.168.0.0/16(rw)" >> /etc/exports
```
Экспортируем все каталоги, упомянутые в файле /etc/exports:

```
exportfs -r
```

Через echo в конце файла /etc/fstab добавим следующую запись:

```
echo "/var/www /srv/nfs/www none bind 0 0" >> /etc/fstab
```

Повторно экспортируем каталоги, указанные в файле /etc/exports:

```
exportfs -r
```

![Подключение каталогов к дереву NFS](image/11.PNG){#fig:011 width=70%}

![Подключение каталогов к дереву NFS](image/12.PNG){#fig:012 width=70%}

Параллельно предыдущим скриншотам, на ВМ client проверяем после всех действий каталог /mnt/nfs: в нём будут постепенно происходить изменения (судя по времени) соответственно нашей работе на server ([рис. @fig:013]):

![Проверка /mnt/nfs на client](image/13.PNG){#fig:013 width=70%}

**13.4.4. Подключение каталогов для работы пользователей**

Как пользователь aeakunaeva во втором терминале на server создадим каталог с полными правами доступа только для этого пользователя, а в нём файл aeakunaeva@server.txt ([рис. @fig:014]):

```
mkdir -p -m 700 ~/common
cd ~/common
touch aeakunaeva@server.txt
```

![Создание каталога и файла как aeakunaeva](image/14.PNG){#fig:014 width=70%}

На server как суперпользователь в основном терминале создадим общий каталог для работы пользователя aeakunaeva по сети ([рис. @fig:015]):

```
mkdir -p /srv/nfs/home/aeakunaeva
```

И подмонтируем каталог common того же пользователя в NFS:

```
mount -o bind /home/aeakunaeva/common /srv/nfs/home/aeakunaeva
```

Через ls -la просмотрим права доступа на каталог /home/aeakunaeva/common. Установлены права drwx------ (700): полный доступ (чтение, запись, выполнение) имеет только владелец, т.е. пользователь aeakunaeva. Группа и остальные пользователи не имеют никаких прав доступа.  

Подключим каталог пользователя aeakunaeva в /etc/exports, добавив через echo в конец:

```
srv/nfs/home/aeakunaeva 192.168.0.0/16(rw)
```

В файл /etc/fstab также добавим:

```
/home/aeakunaeva/common /srv/nfs/home/aeakunaeva none bind 0 0
```

И повторно экспортируем каталоги:

```
exportfs -r
```

После действий на client (следующие скриншоты) посмотрим, появились ли изменения в каталоге пользователя
/home/user/common - добавился файл aeakunaeva@client.txt:

```
la -la /home/aeakunaeva/common
```

![Подключение каталогов для работы пользователей](image/15.PNG){#fig:015 width=70%}

На client просмотрим каталог /mnt/nfs ([рис. @fig:016]):

```
ls -la /mnt/nfs
```

![Просмотр /mnt/nfs](image/16.PNG){#fig:016 width=70%}

Под пользователем aeakunaeva на client перейдём в каталог /mnt/nfs/home/aeakunaeva и создадим в нём файл aeakunaeva@client.txt и внесём в него какие-либо изменения (успешно). Однако, если мы попробуем от суперпользователя повторить действия, в досутпе будет отказано, т.к. каталог открыт только для пользователя aaekunaeva ([рис. @fig:017]):

```
cd /mnt/nfs/home/aeakunaeva
touch aeakunaeva@client.txt
```

![Создание файла aaeakunaeva@client.txt](image/17.PNG){#fig:017 width=70%}

**13.4.5. Внесение изменений в настройки внутреннего окружения виртуальных машин**

На ВМ server внесём изменения в настройки внутреннего окружения Vagrant, перейдя в соответствующий рабочий каталог, создав каталог nfs в нём и поместив нужные подкаталоги и конфигурационные файлы ([рис. @fig:018]):

```
cd /vagrant/provision/server
mkdir -p /vagrant/provision/server/nfs/etc
cp -R /etc/exports /vagrant/provision/server/nfs/etc/
touch nfs.sh
chmod +x nfs.sh
```

Откроем файл nfs.sh на редактирование и добавим в него скрипт (следующий слайд):

```
nano nfs.sh
```

![Внесение изменений в настройки внутреннего окружения server](image/18.PNG){#fig:018 width=70%}

В файле nfs.sh пропишем ([рис. @fig:019]):
 
```
#!/bin/bash
echo "Provisioning script $0"
echo "Install needed packages"
dnf -y install nfs-utils
echo "Copy configuration files"
cp -R /vagrant/provision/server/nfs/etc/* /etc
restorecon -vR /etc
echo "Configure firewall"
firewall-cmd --add-service nfs --permanent
firewall-cmd --add-service mountd --add-service rpc-bind --permanent
firewall-cmd --reload
echo "Tuning SELinux"
mkdir -p /srv/nfs
semanage fcontext -a -t nfs_t "/srv/nfs(/.*)?"
restorecon -vR /srv/nfs
echo "Mounting dirs"
mkdir -p /srv/nfs/www
mount -o bind /var/www /srv/nfs/www
echo "/var/www /srv/nfs/www none bind 0 0" >> /etc/fstab
mkdir -p /srv/nfs/home/aeakunaeva
mkdir -p -m 700 /home/aeakunaeva/common
chown aeakunaeva:aeakunaeva /home/aeakunaeva/common
mount -o bind /home/aeakunaeva/common /srv/nfs/home/aeakunaeva
echo "/home/aeakunaeva/common /srv/nfs/home/aeakunaeva none bind 0 0" >> /etc/fstab
echo "Start nfs service"
systemctl enable nfs-server
systemctl start nfs-server
systemctl restart firewalld
```

![Файл nfs.sh](image/19.PNG){#fig:019 width=70%}

На ВМ client перейдём в каталог для внесения изменений в настройки внутреннего окружения Vagrant и в соответствующем рабочем подкаталоге cleint создадим конфигурационный файл nfs.sh и пропишем в него скрипт (следующий скриншот) ([рис. @fig:020]):

```
cd /vagrant/provision/client
cd /vagrant/provision/client
touch nfs.sh
chmod +x nfs.sh
```

![Внесение изменений в настройки внутреннего окружения client](image/20.PNG){#fig:020 width=70%}

В файлe nfs.sh на client пропишем скрипт ([рис. @fig:021]):

```
#!/bin/bash
echo "Provisioning script $0"
echo "Install needed packages"
dnf -y install nfs-utils
echo "Mounting dirs"
mkdir -p /mnt/nfs
mount server.aeakunaeva.net:/srv/nfs /mnt/nfs
echo "server.aeakunaeva.net:/srv/nfs /mnt/nfs nfs _netdev 0 0" >> /etc/fstab
restorecon -vR /etc
```

![Файл nfs.sh на client](image/21.PNG){#fig:021 width=70%}

В файле Vagrantfile вне ВМ добавим в конфигурацию сервера и клиента соответственно скрипты ([рис. @fig:022]):

Для server:

```
server.vm.provision "server nfs",
type: "shell",
preserve_order: true,
path: "provision/server/nfs.sh"
```

Для client:

```
client.vm.provision "client nfs",
type: "shell",
preserve_order: true,
path: "provision/client/nfs.sh"
```

![Изменение файла Vagrantfile](image/22.PNG){#fig:022 width=70%}


# Контрольные вопросы

1. **Как называется файл конфигурации, содержащий общие ресурсы NFS?**  

Файл называется /etc/exports. В нем прописываются пути к каталогам, сетям/хостам, которым разрешен доступ, и опции экспорта.  

2. **Какие порты должны быть открыты в брандмауэре, чтобы обеспечить полный доступ к серверу NFS?**  

nfs (TCP 2049), mountd (динамические порты TCP/UDP) и rpc-bind (TCP/UDP 111).  

3. **Какую опцию следует использовать в /etc/fstab, чтобы убедиться, что общие ресурсы NFS могут быть установлены автоматически при перезагрузке?**  

Следует использовать опцию _netdev. Она указывает системе, что для монтирования этой файловой системы требуется работающая сеть, и заставляет ОС ждать инициализации сетевых интерфейсов перед попыткой монтирования.  


# Выводы

Я приобрела навыки настройки сервера NFS для удалённого доступа к ресурсам.

# Список литературы{.unnumbered} 

::: {#refs}
:::
