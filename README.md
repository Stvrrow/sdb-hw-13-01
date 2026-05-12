# Домашнее задание к занятию «Уязвимости и атаки на информационные системы» - Стрельников Александр

------

### Задание 1

Скачайте и установите виртуальную машину Metasploitable: https://sourceforge.net/projects/metasploitable/.

Это типовая ОС для экспериментов в области информационной безопасности, с которой следует начать при анализе уязвимостей.

Просканируйте эту виртуальную машину, используя **nmap**.

Попробуйте найти уязвимости, которым подвержена эта виртуальная машина.

Сами уязвимости можно поискать на сайте https://www.exploit-db.com/.

Для этого нужно в поиске ввести название сетевой службы, обнаруженной на атакуемой машине, и выбрать подходящие по версии уязвимости.

Ответьте на следующие вопросы:

- Какие сетевые службы в ней разрешены?
- Какие уязвимости были вами обнаружены? (список со ссылками: достаточно трёх уязвимостей)
  
*Приведите ответ в свободной форме.*  

### Решение

#### Сканирование виртуальной машины с помощью nmap

Команда:

```
sudo nmap -sS -sV -O -p- 192.168.1.70
```

Результат выполнения:

```
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-05-12 16:12 MSK
Nmap scan report for 192.168.1.70
Host is up (0.00020s latency).
Not shown: 65505 closed tcp ports (reset)
PORT      STATE SERVICE     VERSION
21/tcp    open  ftp         vsftpd 2.3.4
22/tcp    open  ssh         OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
23/tcp    open  telnet      Linux telnetd
25/tcp    open  smtp        Postfix smtpd
53/tcp    open  domain      ISC BIND 9.4.2
80/tcp    open  http        Apache httpd 2.2.8 ((Ubuntu) DAV/2)
111/tcp   open  rpcbind     2 (RPC #100000)
139/tcp   open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
445/tcp   open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
512/tcp   open  exec        netkit-rsh rexecd
513/tcp   open  login       OpenBSD or Solaris rlogind
514/tcp   open  tcpwrapped
1099/tcp  open  java-rmi    GNU Classpath grmiregistry
1524/tcp  open  bindshell   Metasploitable root shell
2049/tcp  open  nfs         2-4 (RPC #100003)
2121/tcp  open  ftp         ProFTPD 1.3.1
3306/tcp  open  mysql       MySQL 5.0.51a-3ubuntu5
3632/tcp  open  distccd     distccd v1 ((GNU) 4.2.4 (Ubuntu 4.2.4-1ubuntu4))
5432/tcp  open  postgresql  PostgreSQL DB 8.3.0 - 8.3.7
5900/tcp  open  vnc         VNC (protocol 3.3)
6000/tcp  open  X11         (access denied)
6667/tcp  open  irc         UnrealIRCd
6697/tcp  open  irc         UnrealIRCd
8009/tcp  open  ajp13       Apache Jserv (Protocol v1.3)
8180/tcp  open  http        Apache Tomcat/Coyote JSP engine 1.1
8787/tcp  open  drb         Ruby DRb RMI (Ruby 1.8; path /usr/lib/ruby/1.8/drb)
34379/tcp open  mountd      1-3 (RPC #100005)
47463/tcp open  java-rmi    GNU Classpath grmiregistry
48857/tcp open  nlockmgr    1-4 (RPC #100021)
51204/tcp open  status      1 (RPC #100024)
MAC Address: 08:00:27:B0:C2:B8 (Oracle VirtualBox virtual NIC)
Device type: general purpose
Running: Linux 2.6.X
OS CPE: cpe:/o:linux:linux_kernel:2.6
OS details: Linux 2.6.9 - 2.6.33
Network Distance: 1 hop
Service Info: Hosts:  metasploitable.localdomain, irc.Metasploitable.LAN; OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel
```

Скриншот с результатом:

![scan_network](https://github.com/Stvrrow/sdb-hw-13-01/blob/main/img/img1.png)

#### Основываясь на службах в полученных путем сканирования выше можно выявить несколько уязвимостей, например:

1. vsftpd 2.3.4 - Backdoor Command Execution

Служба: FTP (порт 21)

В версии vsftpd 2.3.4 присутствует преднамеренная бэкдор-закладка. При отправке имени пользователя, заканчивающегося на :), на порт 6200 открывается shell с правами root.

https://www.exploit-db.com/exploits/17491

2. UnrealIRCd 3.2.8.1 - Backdoor Command Execution

Служба: IRC (порт 6667)

В некоторых дистрибутивах использовалась скомпрометированная версия UnrealIRCd, содержащая бэкдор. Отправка строки AB; system command позволяет выполнить произвольную команду на сервере.

https://www.exploit-db.com/exploits/16922

3. Samba 3.0.20 - Remote Command Execution (username map script)

Служба: SMB (порты 139, 445)

Уязвимость в механизме username map script. Передавая специально сформированное имя пользователя (например, %0a в username=), можно заставить Samba выполнить произвольный код на сервере с правами root.

https://www.exploit-db.com/exploits/16320

---

### Задание 2

Проведите сканирование Metasploitable в режимах SYN, FIN, Xmas, UDP.

Запишите сеансы сканирования в Wireshark.

Ответьте на следующие вопросы:

- Чем отличаются эти режимы сканирования с точки зрения сетевого трафика?
- Как отвечает сервер?

*Приведите ответ в свободной форме.*

### Решение

#### Отличие режимов сканирования с точки зрения сетевого трафика:

SYN (-sS) - отправляет TCP-пакеты с флагом SYN. Это начало обычного TCP-рукопожатия. Если порт открыт, цель отвечает SYN+ACK; если закрыт — RST+ACK. Хост после SYN+ACK сразу отправляет RST, не завершая соединение (полуоткрытое сканирование).

FIN (-sF) - отправляет TCP-пакеты только с флагом FIN (без SYN). По RFC, закрытый порт должен ответить RST+ACK, открытый - игнорировать (не отвечать).

XMAS (-sX) - отправляет TCP-пакеты с флагами FIN, PSH и URG (все три горят). Логика та же: закрытый порт - RST+ACK, открытый - игнорирование.

UDP (-sU) - отправляет UDP-пакеты (часто пустые или с минимальной нагрузкой). Если UDP-порт закрыт, цель возвращает ICMP Type 3 Code 3 (Port Unreachable). Если открыт - возможен ответ службы, либо отсутствие ответа.


#### Ответы сервера:

1. SYN-скан

SYN - SYN, ACK - RST

![SYN-scan](https://github.com/Stvrrow/sdb-hw-13-01/blob/main/img/img2.png)

![SYN_ACK-scan](https://github.com/Stvrrow/sdb-hw-13-01/blob/main/img/img3.png)

![SYN_RST-scan](https://github.com/Stvrrow/sdb-hw-13-01/blob/main/img/img4.png)

2. FIN-скан

FIN - RST, ACK

![FIN-scan](https://github.com/Stvrrow/sdb-hw-13-01/blob/main/img/img5.png)

![RST_ACK-scan](https://github.com/Stvrrow/sdb-hw-13-01/blob/main/img/img6.png)

3. XMAS-скан

FIN, PSH, URG

![XMAS_FIN](https://github.com/Stvrrow/sdb-hw-13-01/blob/main/img/img7.png)

![RST](https://github.com/Stvrrow/sdb-hw-13-01/blob/main/img/img8.png)

![no_request](https://github.com/Stvrrow/sdb-hw-13-01/blob/main/img/img9.png)



4. UDP-скан

Закрытый порт

![Port_unreachable](https://github.com/Stvrrow/sdb-hw-13-01/blob/main/img/img10.png)

![Port_unreachable_2](https://github.com/Stvrrow/sdb-hw-13-01/blob/main/img/img11.png)

Открытый порт

![Port_open](https://github.com/Stvrrow/sdb-hw-13-01/blob/main/img/img12.png)

Итог:
Metasploitable как Linux-система строго следует RFC: открытые TCP-порты на "неправильные" запросы (FIN/XMAS) игнорирует, закрытые - отвечают RST. UDP-порты в основном закрыты, но открытые службы (RPC, DNS, NetBIOS) активно отвечают.