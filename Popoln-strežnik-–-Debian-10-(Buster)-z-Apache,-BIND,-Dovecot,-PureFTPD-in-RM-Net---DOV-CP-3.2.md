Ta vadnica prikazuje, kako pripraviti strežnik Debian 10 (z Apache2, BIND, Dovecot) za namestitev [RM-Net - DOV CP 3.2] in kako namestiti RM-Net - DOV CP. Nadzorna plošča spletnega gostovanja RM-Net - DOV CP vam omogoča konfiguracijo naslednjih storitev prek spletnega brskalnika: spletni strežnik Apache ali nginx, poštni strežnik Postfix, strežnik Courier ali Dovecot IMAP/POP3, imenski strežnik MySQL, BIND ali MyDNS, PureFTPd, SpamAssassin, ClamAV, in še veliko več. Ta nastavitev pokriva Apache (namesto nginx), BIND in Dovecot.

## 1. Predhodna opomba
V tej vadnici bom uporabil ime gostitelja server1.example.com z naslovom IP 192.168.0.100 in prehodom 192.168.0.1 . Te nastavitve se lahko za vas razlikujejo, zato jih morate po potrebi zamenjati. Preden nadaljujete, morate imeti minimalno namestitev Debiana 10. To je lahko minimalna slika Debian od vašega ponudnika gostovanja ali pa uporabite vadnico [Minimal Debian Server](https://www.howtoforge.com/tutorial/debian-10-buster-minimal-server/)  za nastavitev osnovnega sistema.

Vsi spodnji ukazi se izvajajo kot root uporabnik. Neposredno se prijavite kot root uporabnik ali pa se prijavite kot običajni uporabnik in nato uporabite ukaz
```
su -
```
da postanete root uporabnik na svojem strežniku, preden nadaljujete. **POMEMBNO**: Uporabiti morate 'su -' in ne samo 'su', sicer bo Debian napačno nastavil spremenljivko PATH.

## 2. Namestite strežnik SSH (izbirno)
Če med namestitvijo sistema niste namestili strežnika OpenSSH, lahko to storite zdaj:
```
apt-get install ssh openssh-server
```
Od zdaj naprej lahko uporabljate odjemalca SSH, kot je [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) , in se s svoje delovne postaje povežete s strežnikom Debian 9 ter sledite preostalim korakom iz te vadnice.

## 3. Namestite lupinski urejevalnik besedila (izbirno)
V tej vadnici bomo uporabljali nano urejevalnik besedil. Nekateri uporabniki imajo raje klasični urejevalnik vi, zato bomo tukaj namestili oba urejevalnika. Privzeti program vi se v Debianu in Ubuntuju obnaša čudno; da to popravimo, namestimo vim-nox:
```
apt-get install nano vim-nox
```
Če je vi vaš najljubši urejevalnik, zamenjajte nano z vi v naslednjih ukazih za urejanje datotek.

## 4. Konfigurirajte ime gostitelja
Ime gostitelja vašega strežnika mora biti poddomena, kot je "server1.example.com". Za ime gostitelja ne uporabljajte imena domene brez dela poddomene, kot je »example.com«, saj bo to pozneje povzročilo težave z nastavitvijo vaše pošte. Najprej preverite ime gostitelja v  /etc/hosts  in ga po potrebi spremenite. Vrstica naj bo: "Naslov IP - presledek - polno ime gostitelja vklj. domena - presledek - del poddomene". Za naše ime gostitelja server1.example.com bo datoteka videti takole:
```
nano /etc/hosts
```
```
127.0.0.1       localhost.localdomain   localhost
192.168.0.100   server1.example.com     server1

# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

Nato uredite datoteko /etc/hostname:
```
nano /etc/hostname
```
Vsebovati mora le del poddomene, v našem primeru:
```
server1
```
Na koncu znova zaženite strežnik, da uveljavite spremembo:
```
systemctl reboot
```
Ponovno se prijavite in s temi ukazi preverite, ali je ime gostitelja pravilno:
```
hostname
hostname -f
```
Izhod bo takšen:
```
root@server1:/tmp# hostname
server1
root@server1:/tmp# hostname -f
server1.example.com
```

5. Posodobite svojo namestitev Debian
Najprej se prepričajte, da vaš _/etc/apt/sources.list_ vsebuje repozitorij _buster/updates_ (to zagotavlja, da vedno dobite najnovejše varnostne posodobitve) in da sta contrib in non-free repozitoriji omogočeni, saj nekateri obvezni paketi niso v glavnem repozitoriju.
```
nano /etc/apt/sources.list
```
```
deb http://deb.debian.org/debian/ buster main contrib non-free
deb-src http://deb.debian.org/debian/ buster main contrib non-free

deb http://security.debian.org/debian-security buster/updates main contrib non-free
deb-src http://security.debian.org/debian-security buster/updates main contrib non-free
```
Teči:
```
apt-get update
```
Za posodobitev zbirke podatkov paketa apt
```
apt-get upgrade
```
in za namestitev najnovejših posodobitev (če obstajajo).

6. Spremenite privzeto lupino
_/bin/sh_ je simbolna povezava do _/bin/dash_ , vendar potrebujemo _/bin/bash_ , ne _/bin/dash_ . Zato naredimo tole:
```
dpkg-reconfigure dash
```
Uporabiti pomišljaj kot privzeto sistemsko lupino _(/bin/sh)?_ **<-- Ne**
Če tega ne storite, namestitev RM-Net - DOV CP ne bo uspela.

7. Sinhronizirajte sistemsko uro
**Priporočljivo je, da** sistemsko uro sinhronizirate s strežnikom NTP (omrežni časovni protokol) prek **interneta**. Preprosto teci
```
apt-get -y install ntp
```
in vaš sistemski čas bo vedno sinhroniziran.

## 8. Namestite Postfix, Dovecot, MariaDB, rkhunter in Binutils
Z enim ukazom lahko namestimo Postfix, Dovecot, MariaDB kot alternativo MySQL, rkhunter in Binutils:
```
apt-get -y install postfix postfix-mysql postfix-doc mariadb-client mariadb-server openssl getmail4 rkhunter binutils dovecot-imapd dovecot-pop3d dovecot-mysql dovecot-sieve dovecot-lmtpd sudo curl
```
Zastavili vam bodo naslednja vprašanja:

_Splošna vrsta konfiguracije pošte:_ **<-- Internet Site**
_Sistem poštnega imena:_ **<-- server1.example.com**

Če želite zaščititi namestitev MariaDB in onemogočiti preskusno bazo podatkov, zaženite ta ukaz:
```
mysql_secure_installation
```
Na vprašanja odgovorite takole:
```
Change the root password? [Y/n] **<-- y**
New password: **<-- Enter a new MariaDB root password**
Re-enter new password: **<-- Repeat the MariaDB root password**
Remove anonymous users? [Y/n] **<-- y**
Disallow root login remotely? [Y/n] **<-- y**
Remove test database and access to it? [Y/n] **<-- y**
Reload privilege tables now? [Y/n] **<-- y**
```
Nato odprite TLS/SSL in vrata za oddajo v Postfixu:
```
nano /etc/postfix/master.cf
```
Odkomentirajte razdelke za _predložitev_ in _smtps_ , kot sledi, in dodajte vrstice, kjer je to potrebno, tako da bo ta razdelek datoteke master.cf videti natanko tako kot spodnji. **POMEMBNO:** Odstranite tudi # pred vrsticami, ki se začnejo s smtps in submission, in ne samo iz vrstic -o za temi vrsticami!
```
[...]
submission inet n - - - - smtpd
 -o syslog_name=postfix/submission
 -o smtpd_tls_security_level=encrypt
 -o smtpd_sasl_auth_enable=yes
 -o smtpd_client_restrictions=permit_sasl_authenticated,reject
# -o smtpd_reject_unlisted_recipient=no
# -o smtpd_client_restrictions=$mua_client_restrictions
# -o smtpd_helo_restrictions=$mua_helo_restrictions
# -o smtpd_sender_restrictions=$mua_sender_restrictions
# -o smtpd_recipient_restrictions=
# -o smtpd_relay_restrictions=permit_sasl_authenticated,reject
# -o milter_macro_daemon_name=ORIGINATING
smtps inet n - - - - smtpd
 -o syslog_name=postfix/smtps
 -o smtpd_tls_wrappermode=yes
 -o smtpd_sasl_auth_enable=yes
 -o smtpd_client_restrictions=permit_sasl_authenticated,reject
# -o smtpd_reject_unlisted_recipient=no
# -o smtpd_client_restrictions=$mua_client_restrictions
# -o smtpd_helo_restrictions=$mua_helo_restrictions
# -o smtpd_sender_restrictions=$mua_sender_restrictions
# -o smtpd_recipient_restrictions=
# -o smtpd_relay_restrictions=permit_sasl_authenticated,reject
# -o milter_macro_daemon_name=ORIGINATING
[...]
```
Nato znova zaženite Postfix:
```
systemctl restart postfix
```
Želimo, da MySQL posluša na vseh vmesnikih, ne samo na lokalnem gostitelju. Zato uredimo _/etc/mysql/mariadb.conf.d/50-server.cnf_ in komentiramo vrstico _bind-address = 127.0.0.1_ tako, da pred njo dodamo #.
```
nano /etc/mysql/mariadb.conf.d/50-server.cnf
```
```
[...]
# Instead of skip-networking the default is now to listen only on
# localhost which is more compatible and is not less secure.
#bind-address           = 127.0.0.1

[...]
```
Nastavite metodo preverjanja pristnosti gesla v MariaDB na izvirno, da bomo lahko pozneje uporabili PHPMyAdmin za povezavo kot korenski uporabnik:
```
echo "update mysql.user set plugin = 'mysql_native_password' where user='root';" | mysql -u root
```
Uredite datoteko _/etc/mysql/debian.cnf_ in tam dvakrat nastavite korensko geslo MYSQL / MariaDB v vrsticah, ki se začnejo z besedo geslo.
```
nano /etc/mysql/debian.cnf
```
Geslo root MySQL, ki ga je treba dodati, je prikazano rdeče. V tem primeru je geslo "howtoforge".
```
# Automatically generated for Debian scripts. DO NOT TOUCH!
[client]
host = localhost
user = root
password = howtoforge
socket = /var/run/mysqld/mysqld.sock
[mysql_upgrade]
host = localhost
user = root
password = howtoforge
socket = /var/run/mysqld/mysqld.sock
basedir = /usr
```
Da bi preprečili napako » **Napaka pri sprejemanju: Preveč odprtih datotek** «, bomo zdaj nastavili višje omejitve odprtih datotek za MariaDB.

Odprite datoteko _/etc/security/limits.conf_ z urejevalnikom:
```
nano /etc/security/limits.conf
```
in dodajte te vrstice na konec datoteke.
```
mysql soft nofile 65535
mysql hard nofile 65535
```
Nato ustvarite nov imenik _/etc/systemd/system/mysql.service.d/_ z ukazom mkdir.
```
mkdir -p /etc/systemd/system/mysql.service.d/
```
in dodajte novo datoteko znotraj:
```
nano /etc/systemd/system/mysql.service.d/limits.conf
```
v to datoteko prilepite naslednje vrstice:
```
[Service]
LimitNOFILE=infinity
```
Shranite datoteko in zaprite urejevalnik nano.

Nato znova naložimo systemd in znova zaženemo MariaDB:
```
systemctl daemon-reload
systemctl restart mariadb
```
Zdaj preverite, ali je omrežje omogočeno. Teči
```
netstat -tap | grep mysql
```
Izhod bi moral izgledati takole:
```
root@server1:/home/administrator# netstat -tap | grep mysql
tcp6 0 0 [::]:mysql [::]:* LISTEN 16623/mysqld
```

## 9. Namestite Amavisd-new, SpamAssassin in ClamAV
Za namestitev amavisd-new, SpamAssassin in ClamAV zaženemo