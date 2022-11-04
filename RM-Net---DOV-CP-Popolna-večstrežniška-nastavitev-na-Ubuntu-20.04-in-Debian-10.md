Ta vadnica vas bo popeljala skozi namestitev vaše lastne večstrežniške nastavitve RM-Net - DOV CP 3 z namenskimi strežniki za ploščo, splet, DNS, pošto in spletno pošto. Tako DNS kot poštni strežnik bosta imela zrcalni strežnik za redundanco. Kasneje lahko preprosto dodate več strežnikov določene vrste.

## 1. Predhodna opomba
To bodo gostitelji, ki jih nameščamo:

```
host       FQDN                   IP
panel      panel.example.com      10.0.64.11
mx1        mx1.example.com        10.0.64.12
mx2        mx2.example.com        10.0.64.13
ns1        ns1.example.com        10.0.64.14
ns2        ns2.example.com        10.0.64.15
```
Uporabili bomo primere imen gostiteljev, naslovov IP in obsegov IP. Poskrbite, da jih ustrezno spremenite v svojih ukazih/konfiguraciji.

Vsi strežniki so v istem zasebnem omrežju, vendar imajo svoj javni IP. Če vaši strežniki nimajo skupnega lokalnega omrežja, uporabite njihove javne naslove IPv4.

Pred začetkom namestitve strežnika nastavite zapis A in morebitni zapis AAAA, ki kaže na **javni** naslov IP vašega strežnika. Na primer, če je ime gostitelja panel.example.com in je javni IP 11.22.33.44, bi morali nastaviti zapis A za panel.example.com, ki kaže na 11.22.33.44. **Vsak strežnik mora imeti svoj javni IP in ime gostitelja.**

## 2. Namestitev glavnega strežnika
Prijavite se kot root ali zaženite
```
su -
```
da postanete korenski uporabnik na vašem strežniku, preden nadaljujete. **POMEMBNO:** Uporabiti morate 'su -' in ne samo 'su', sicer bo Debian napačno nastavil spremenljivko PATH.

### 2.1. Namestite strežnik SSH (izbirno)
Če med namestitvijo sistema niste namestili strežnika OpenSSH, lahko to storite zdaj:
```
apt-get install ssh openssh-server
```
Od zdaj naprej lahko uporabljate odjemalca SSH, kot je [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) , in se s svoje delovne postaje povežete s strežnikom Debian 9 ter sledite preostalim korakom iz te vadnice.

### 2.2. Namestite lupinski urejevalnik besedila (izbirno)
V tej vadnici bomo uporabljali nano urejevalnik besedil. Nekateri uporabniki imajo raje klasični urejevalnik vi, zato bomo tukaj namestili oba urejevalnika. Privzeti program vi se v Debianu in Ubuntuju obnaša čudno; da to popravimo, namestimo vim-nox:
```
apt-get install nano vim-nox
```
Če je vi vaš najljubši urejevalnik, zamenjajte nano z vi v naslednjih ukazih za urejanje datotek.


### 2.3. Konfigurirajte ime gostitelja in gostitelje
Ime gostitelja vašega strežnika mora biti poddomena, kot je "panel.example.com". Za ime gostitelja ne uporabljajte imena domene brez dela poddomene, kot je »example.com«, saj bo to pozneje povzročilo težave z nastavitvijo vaše pošte. Najprej preverite ime gostitelja v _/etc/hosts_ in ga po potrebi spremenite. Vrstica naj bo: "Naslov IP - presledek - polno ime gostitelja vklj. domena - presledek - del poddomene". Za naše ime gostitelja panel.example.com bo datoteka videti tako (nekatere vrstice so lahko drugačne, lahko se razlikuje glede na ponudnika gostovanja):
```
nano /etc/hosts
```
```
127.0.0.1 localhost.localdomain   localhost
# This line should be changed on every node to the correct servername:
127.0.1.1 panel.example.com panel
# These lines are the same on every node:
10.0.64.11 panel.example.com panel
10.0.64.12 mx1.example.com mx1
10.0.64.13 mx2.example.com mx2
10.0.64.14 ns1.example.com ns1
10.0.64.15 ns2.example.com ns2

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

### 2.4. Posodobite svojo namestitev Debian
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

### 2.5. Spremenite privzeto lupino
_/bin/sh_ je simbolna povezava do _/bin/dash_ , vendar potrebujemo _/bin/bash_ , ne _/bin/dash_ . Zato naredimo tole:
```
dpkg-reconfigure dash
```
Uporabiti pomišljaj kot privzeto sistemsko lupino _(/bin/sh)?_ **<-- Ne**

Če tega ne storite, namestitev RM-Net - DOV CP ne bo uspela.

### 2.6. Sinhronizirajte sistemsko uro
**Priporočljivo je, da** sistemsko uro sinhronizirate s strežnikom NTP (omrežni časovni protokol) prek **interneta**. Preprosto teci
```
apt-get -y install ntp
```
in vaš sistemski čas bo vedno sinhroniziran.

### 2.7. Namestite MySQL, rkhunter
Namestite strežnik MySQL. Primerek strežnika MySQL je potreben na vsakem strežniku, saj ga RM-Net - DOV CP uporablja za sinhronizacijo konfiguracije med strežniki.
```
apt-get -y install mariadb-client mariadb-server sudo curl
```
Če želite zaščititi namestitev MariaDB in onemogočiti preskusno bazo podatkov, zaženite ta ukaz:
```
mysql_secure_installation
```
Na vprašanja odgovorite takole:
```
Change the root password? [Y/n] <-- y
New password: <-- Enter a new MariaDB root password
Re-enter new password: <-- Repeat the MariaDB root password
Remove anonymous users? [Y/n] <-- y
Disallow root login remotely? [Y/n] <-- y
Remove test database and access to it? [Y/n] <-- y
Reload privilege tables now? [Y/n] <-- y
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

### 2.8. Namestite spletni strežnik Apache in PHP
Apache2, PHP, FCGI, suExec, Pear in mcrypt je mogoče namestiti na naslednji način:
```
apt-get -y install apache2 apache2-doc apache2-utils libapache2-mod-php php7.3 php7.3-common php7.3-gd php7.3-mysql php7.3-imap php7.3-cli php7.3-cgi libapache2-mod-fcgid apache2-suexec-pristine php-pear mcrypt  imagemagick libruby libapache2-mod-python php7.3-curl php7.3-intl php7.3-pspell php7.3-recode php7.3-sqlite3 php7.3-tidy php7.3-xmlrpc php7.3-xsl memcached php-memcache php-imagick php-gettext php7.3-zip php7.3-mbstring memcached libapache2-mod-passenger php7.3-soap php7.3-fpm php7.3-opcache php-apcu libapache2-reload-perl
```
Nato zaženite naslednji ukaz, da omogočite module Apache _suexec_, _rewrite_, _ssl_, _actions_ in _include_ (plus _dav_, _dav_fs_ in _auth_digest_, če želite uporabljati WebDAV):
```
a2enmod suexec rewrite ssl actions include dav_fs dav auth_digest cgi headers actions proxy_fcgi alias
```
Da zagotovimo, da strežnika ni mogoče napadeti z [ranljivostjo HTTPOXY](https://github.com/RMNetDOV/RMNetDOV3/wiki/Ranljivost-HTTPOXY:-Kako-za%C5%A1%C4%8Dititi-in-preizkusiti-svoj-spletni-stre%C5%BEnik) , bomo globalno onemogočili glavo HTTP_PROXY v apache z dodajanjem konfiguracijske datoteke /etc/apache2/conf-available/httpoxy.conf.

**Opomba:** ranljivost se imenuje httpoxy (brez 'r'), zato se datoteka, v katero dodamo konfiguracijo za preprečevanje, imenuje httpoxy.conf in ne httproxy.conf, tako da v imenu datoteke ne manjka 'r'.
```
nano /etc/apache2/conf-available/httpoxy.conf
```
V datoteko prilepite naslednjo vsebino:
```
<IfModule mod_headers.c>
    RequestHeader unset Proxy early
</IfModule>
```
In omogočite modul tako, da zaženete:
```
a2enconf httpoxy
systemctl restart apache2
```

### 2.9. Namestite Let's Encrypt
RM-Net - DOV CP zdaj uporablja acme.sh kot odjemalca Let's Encrypt. Namestite acme.sh z naslednjim ukazom:
```
curl https://get.acme.sh | sh -s
```
## 2.10. Namestite PureFTPd in ​​Quota
PureFTPd in ​​kvoto lahko namestite z naslednjim ukazom:
```
apt-get install pure-ftpd-common pure-ftpd-mysql quota quotatool
```
Ustvarite datoteko dhparam za pure-ftpd:
```
openssl dhparam -out /etc/ssl/private/pure-ftpd-dhparams.pem 2048
```
Uredite datoteko _/etc/default/pure-ftpd-common_...
```
nano /etc/default/pure-ftpd-common
```
...in se prepričajte, da je način zagona nastavljen na _samostojen_ in nastavite _VIRTUALCHROOT=true_:
```
[...]
STANDALONE_OR_INETD=standalone
[...]
VIRTUALCHROOT=true
[...]
```
Zdaj konfiguriramo PureFTPd, da omogoči seje FTP in TLS. FTP je zelo nevaren protokol, ker se vsa gesla in vsi podatki prenašajo v čistem besedilu. Z uporabo TLS je lahko celotna komunikacija šifrirana, zaradi česar je FTP veliko varnejši.

Če želite dovoliti seje FTP in TLS, zaženite
```
echo 1 > /etc/pure-ftpd/conf/TLS
```
Za uporabo TLS moramo ustvariti SSL certifikat. Ustvarim ga v _/etc/ssl/private/_, zato najprej ustvarim ta imenik:
```
mkdir -p /etc/ssl/private/
```
Nato lahko SSL certifikat ustvarimo na naslednji način:
```
openssl req -x509 -nodes -days 7300 -newkey rsa:2048 -keyout /etc/ssl/private/pure-ftpd.pem -out /etc/ssl/private/pure-ftpd.pem
```
```
Country Name (2 letter code) [AU]: <-- Enter your Country Name (e.g., "DE").
State or Province Name (full name) [Some-State]: <-- Enter your State or Province Name.
Locality Name (eg, city) []: <-- Enter your City.
Organization Name (eg, company) [Internet Widgits Pty Ltd]: <-- Enter your Organization Name (e.g., the name of your company).
Organizational Unit Name (eg, section) []: <-- Enter your Organizational Unit Name (e.g. "IT Department").
Common Name (eg, YOUR name) []: <-- Enter the Fully Qualified Domain Name of the system (e.g. "server1.example.com").
Email Address []: <-- Enter your Email Address.
```
Spremenite dovoljenja potrdila SSL:
```
chmod 600 /etc/ssl/private/pure-ftpd.pem
```
Nato znova zaženite PureFTPd:
```
systemctl restart pure-ftpd-mysql
```
Uredite _/etc/fstab_. Moj je videti tako (dodal sem,_ usrjquota=quota.user,grpjquota=quota.group,jqfmt=vfsv0_ na particijo s točko priklopa/):
```
nano /etc/fstab
```
```
,usrjquota=quota.user,grpjquota=quota.group,jqfmt=vfsv0
```
```
# /etc/fstab: static file system information.
#
# Use 'blkid' to print the universally unique identifier for a
# device; this may be used with UUID= as a more robust way to name devices
# that works even if disks are added and removed. See fstab(5).
#
# <file system> <mount point> <type> <options> <dump> <pass>
# / was on /dev/sda1 during installation
UUID=45576b38-39e8-4994-b8c1-ea4870e2e614 / ext4 errors=remount-ro,usrjquota=quota.user,grpjquota=quota.group,jqfmt=vfsv0 0 1
# swap was on /dev/sda5 during installation
UUID=8bea0d1e-ec37-4b20-9976-4b7daaa3eb69 none swap sw 0 0
/dev/sr0 /media/cdrom0 udf,iso9660 user,noauto 0 0
```
Če želite omogočiti kvoto, zaženite te ukaze:
```
mount -o remount /
```
```
quotacheck -avugm
quotaon -avug
```