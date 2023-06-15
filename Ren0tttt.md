**Схема**

![image](https://github.com/diablo22812/SISA/assets/136716866/707afcbb-464b-4bde-99e6-f06994822cc5)
<html xmlns:o="urn:schemas-microsoft-com:office:office"

![image](https://github.com/diablo22812/SISA/assets/136716866/1c04a387-8041-4ba1-9f57-27e6718304e2)

_SRV–deb в самом конце_

Возможность пропускать через себя пакеты

-nano /etc/sysctl.conf

-расскоментировать (удалить #) строку net.ipv4.ip_forward 1

Доступ по ssh для рута

-	apt install openssh-server установка ssh или проверка того что он уже установлен

-	nano /etc/ssh/sshd_config

		расскоментировать (удалить #) строку PerminRootLogin yes

-	systemctl restart ssh sshd

Добавление диска в репозитории

Жмем Edit

![image](https://github.com/diablo22812/SISA/assets/136716866/73a14643-ee62-4cc2-8ad7-024b7d9f7826)

Дальше выбираем диск, для большинства пакетов нужен диск BD 1. (debian………..BD_1.iso)

![image](https://github.com/diablo22812/SISA/assets/136716866/9c79ec45-bea0-43b2-8574-5fdc2c545c49)

Если спросит то йес

![image](https://github.com/diablo22812/SISA/assets/136716866/4f6f6ca5-1636-4960-b4d7-750a6a8ab5f9)

Ещё раз заходим в Edit и проверяем подключен ли диск (стоит галочка = да).

![image](https://github.com/diablo22812/SISA/assets/136716866/f2fac4e7-139c-4e1f-a727-2f3f2ab2d076)

	* apt-cdrom add

	* apt update

**Настройка имени **

_в nmtui _

![image](https://github.com/diablo22812/SISA/assets/136716866/aed7f0da-f34f-4522-94c0-b4e663543dd4)

![image](https://github.com/diablo22812/SISA/assets/136716866/d2c8163a-44e4-41d2-97d4-e1688183c0e3)

После перезагрузки применится и будет показываться в консоли

![image](https://github.com/diablo22812/SISA/assets/136716866/79c10a90-f343-4da1-b66e-4068b68e1b19)


или
•	hostnamectl set-hostname %имя% + поменять в /etc/hosts


**Адресация**

Для начала проверить имена интерфейсов.

Для этого нужно ввести ip a на линуксе.

	• ip a > показывает интерфейсы

Смотрим MAC-адрес интерфейса

Сверяемся с esxi (нажимаем на интерфейс сетевой карты и смотрим мак адрес)

![image](https://github.com/diablo22812/SISA/assets/136716866/874ff49b-8a7e-43c1-85a5-c1a4ca0a8e07)

Сопоставляем мак адреса и смотрим в том же esxi название сегмента локальной сети (left, left-isp и т.д.)

В смотрим в таблицу в задании с ip адресами и запоминаем какому интерфейсу (ens256) дать ip.

Если нет соединений в nmtui, то надо добавить их командой

	• nmcli connection add type Ethernet ifname ens000

Дальше настраиваем соединения

	• nmtui

![image](https://github.com/diablo22812/SISA/assets/136716866/39a7e37e-2c12-4ee9-909c-04b796a78c99)

Выбираем соединение и настраиваем адресацию

![image](https://github.com/diablo22812/SISA/assets/136716866/377d8779-e717-48e6-aaab-e5f1dff14906)

**WEB-L**

![image](https://github.com/diablo22812/SISA/assets/136716866/7b1836a0-5cbb-4eff-ae87-bc33bc030efa)

**WEB-R**

![image](https://github.com/diablo22812/SISA/assets/136716866/12bca7ac-83a8-40df-a21c-f3093d451155)

**RTR-R**

Добавить статический маршрут по умолчанию через 5.5.5.1 в nmtui (то, как это сделать показано в rtr-l)

![image](https://github.com/diablo22812/SISA/assets/136716866/517514d5-a34b-4c1d-ba2c-78564295ebab)

![image](https://github.com/diablo22812/SISA/assets/136716866/960204d6-6f96-4df1-80cf-ed859992e5cf)

**RTR-L**

Добавить статический маршрут по умолчанию через 4.4.4.1 в nmtui

![image](https://github.com/diablo22812/SISA/assets/136716866/0a8fd476-5014-408c-be77-53499541d052)

![image](https://github.com/diablo22812/SISA/assets/136716866/d9c6bb97-fc80-4ff5-afc2-08344c2b0fd2)

![image](https://github.com/diablo22812/SISA/assets/136716866/b49f8a1a-724b-426b-b381-322af0e9628a)

![image](https://github.com/diablo22812/SISA/assets/136716866/996eae40-3790-41b4-9142-4a0bea22a970)

**ISP**

![image](https://github.com/diablo22812/SISA/assets/136716866/5521cb8d-62e9-4afd-a254-c4486f28b849)

![image](https://github.com/diablo22812/SISA/assets/136716866/497e16af-e641-4c46-9011-b8fb890e683e)

![image](https://github.com/diablo22812/SISA/assets/136716866/07d65de0-100f-4dbc-b287-55fd28cd9a0b)

**SRV**

ДНС должен прописаться сам, когда поднимется днс, но лучше самому добавить 192.168.200.200

![image](https://github.com/diablo22812/SISA/assets/136716866/3b542006-25b8-47fc-8127-28bf062dc595)

**Firewalld**

**RTR-L **

![image](https://github.com/diablo22812/SISA/assets/136716866/86f03cd9-79c4-4bc4-af97-453d715ac885)

![image](https://github.com/diablo22812/SISA/assets/136716866/a4eec711-d74b-464d-a2bd-56b9a328b970)

**RTR-R **

![image](https://github.com/diablo22812/SISA/assets/136716866/5c9e6606-8e74-4bc2-a6c9-9970d248690e)

**Wireguard**

**RTR-L**

![image](https://github.com/diablo22812/SISA/assets/136716866/5b8aa9d9-e936-40a0-a88d-f5d293f5214b)

**RTR-R**

![image](https://github.com/diablo22812/SISA/assets/136716866/2fc03c75-e690-4ea9-90e0-f2141badf04c)

![image](https://github.com/diablo22812/SISA/assets/136716866/3a1eb1ef-cd25-46de-a5ff-6945f7ae2d67)

_**DNS**_

**ISP**

![image](https://github.com/diablo22812/SISA/assets/136716866/56389e6b-e1a9-47f7-be00-7e9020cf1f38)

![image](https://github.com/diablo22812/SISA/assets/136716866/2a15a831-a1bd-4640-a909-bf5107fb1244)

![image](https://github.com/diablo22812/SISA/assets/136716866/1c344175-b965-4b03-828c-c5131574b5a4)

	• named-checkconf -z проверка

_**SRV-Win**_

Server Manager > Tools > DNS

Добавить обратные зоны и DNS записи 

![image](https://github.com/diablo22812/SISA/assets/136716866/741ad1dd-318a-4459-b5f1-bbbe82f0a8d4)

Добавление форвардера зон

Удалить все старые, добавить 3.3.3.1

![image](https://github.com/diablo22812/SISA/assets/136716866/52a0fc54-8171-437e-8d35-4cc7104d098d)



