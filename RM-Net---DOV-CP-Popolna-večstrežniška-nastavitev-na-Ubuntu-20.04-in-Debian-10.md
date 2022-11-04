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

### 2.10. Namestite PureFTPd in ​​Quota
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
### 2.11. Namestite Webalizer, AWStats in GoAccess
Webalizer in AWStats lahko namestite na naslednji način:
```
apt-get install webalizer awstats geoip-database libclass-dbi-mysql-perl libtimedate-perl
```
Nato odprite _/etc/cron.d/awstats_...
```
nano /etc/cron.d/awstats
```
...in komentirajte vse v tej datoteki:
```
#MAILTO=root

#*/10 * * * * www-data [ -x /usr/share/awstats/tools/update.sh ] && /usr/share/awstats/tools/update.sh

# Generate static reports:
#10 03 * * * www-data [ -x /usr/share/awstats/tools/buildstatic.sh ] && /usr/share/awstats/tools/buildstatic.sh
```
Namestitev najnovejše različice GoAccess neposredno iz repozitorija GoAccess:
```
echo "deb https://deb.goaccess.io/ $(lsb_release -cs) main" | sudo tee -a /etc/apt/sources.list.d/goaccess.list
wget -O - https://deb.goaccess.io/gnugpg.key | sudo apt-key --keyring /etc/apt/trusted.gpg.d/goaccess.gpg add -
apt-get update
apt-get install goaccess
```

### 2.12. Namestite Jailkit
Jailkit je potreben samo, če želite chroot uporabnike SSH. Namestite ga lahko na naslednji način:
```
apt-get install build-essential autoconf automake libtool flex bison debhelper binutils
```
```
cd /tmp
wget http://olivier.sessink.nl/jailkit/jailkit-2.23.tar.gz
tar xvfz jailkit-2.23.tar.gz
cd jailkit-2.23
echo 5 > debian/compat
./debian/rules binary
```
Zdaj lahko namestite paket .deb Jailkit na naslednji način:
```
cd ..
dpkg -i jailkit_2.23-1_*.deb
rm -rf jailkit-2.23*
```

### 2.13. Namestite fail2ban in požarni zid UFW
To ni obvezno, vendar priporočljivo, ker nadzornik RM-Net - DOV CP poskuša prikazati dnevnik:
```
apt-get install fail2ban
```
Če želite fail2ban nadzorovati PureFTPd in ​​Dovecot, ustvarite datoteko _/etc/fail2ban/jail.local_:
```
nano /etc/fail2ban/jail.local
```
In mu dodajte naslednjo konfiguracijo.
```
[pure-ftpd]
enabled = true
port = ftp
filter = pure-ftpd
logpath = /var/log/syslog
maxretry = 3

[dovecot]
enabled = true
filter = dovecot
logpath = /var/log/mail.log
maxretry = 5

[postfix-sasl]
enabled = true
port = smtp
filter = postfix[mode=auth]
logpath = /var/log/mail.log
maxretry = 3
```
Nato znova zaženite fail2ban:
```
systemctl restart fail2ban
```
Če želite namestiti požarni zid UFW, zaženite ta ustrezni ukaz:
```
apt-get install ufw
```

### 2.14. Namestite skrbniško orodje za bazo podatkov PHPMyAdmin
Od Debiana 10 PHPMyAdmin ni več na voljo kot paket .deb. Zato ga bomo namestili iz izvorne kode.

Ustvarite mape za PHPMyadmin:
```
mkdir /usr/share/phpmyadmin
mkdir /etc/phpmyadmin
mkdir -p /var/lib/phpmyadmin/tmp
chown -R www-data:www-data /var/lib/phpmyadmin
touch /etc/phpmyadmin/htpasswd.setup
```
Pojdite v imenik /tmp in prenesite vire PHPMyAdmin:
```
cd /tmp
wget https://github.com/RMNetDOV/RMNetDOV_phpMyAdmin/archive/refs/tags/v5.2.0.tar.gz  -O RMNetDOV_phpMyAdmin.tar.gz
```
Razpakirajte preneseno arhivsko datoteko in premaknite datoteke v mapo /usr/share/phpmyadmin ter počistite imenik /tmp.
```
tar xfz RMNetDOV_phpMyAdmin.tar.gz
mv RMNetDOV_phpMyAdmin-5.2.0/* /usr/share/phpmyadmin/
rm RMNetDOV_phpMyAdmin.tar.gz
rm -rf RMNetDOV_phpMyAdmin-5.2.0
```
Ustvarite novo konfiguracijsko datoteko za PHPMyaAdmin na podlagi predložene vzorčne datoteke:
```
cp /usr/share/phpmyadmin/config.sample.inc.php  /usr/share/phpmyadmin/config.inc.php
```
Odprite konfiguracijsko datoteko z urejevalnikom nano:
```
nano /usr/share/phpmyadmin/config.inc.php
```
Nastavite varno geslo (blowfish secret), ki mora biti dolgo 32 znakov:
```
$cfg['blowfish_secret'] = 'bD3e6wva9fnd93jVsb7SDgeiBCd452Dh'; /* YOU MUST FILL IN THIS FOR COOKIE AUTH! */
```
[PASSWORD GENERATOR](https://www.passwordsgenerators.net/)

Ne uporabljajte moje skrivnosti za napihovalke, nastavite svojo!

Nato dodajte vrstico za nastavitev imenika, ki ga bo PHPMyAdmin uporabljal za shranjevanje začasnih datotek:
```
$cfg['TempDir'] = '/var/lib/phpmyadmin/tmp';
```
Nato ustvarimo konfiguracijsko datoteko Apache za PHPMyAdmin tako, da odpremo novo datoteko v urejevalniku nano:
```
nano /etc/apache2/conf-available/phpmyadmin.conf
```
Prilepite naslednjo konfiguracijo v datoteko in jo shranite.
```
# phpMyAdmin default Apache configuration

Alias /phpmyadmin /usr/share/phpmyadmin

<Directory /usr/share/phpmyadmin>
 Options FollowSymLinks
 DirectoryIndex index.php

 <IfModule mod_php7.c>
 AddType application/x-httpd-php .php

 php_flag magic_quotes_gpc Off
 php_flag track_vars On
 php_flag register_globals Off
 php_value include_path .
 </IfModule>

</Directory>

# Authorize for setup
<Directory /usr/share/phpmyadmin/setup>
 <IfModule mod_authn_file.c>
 AuthType Basic
 AuthName "phpMyAdmin Setup"
 AuthUserFile /etc/phpmyadmin/htpasswd.setup
 </IfModule>
 Require valid-user
</Directory>

# Disallow web access to directories that don't need it
<Directory /usr/share/phpmyadmin/libraries>
 Order Deny,Allow
 Deny from All
</Directory>
<Directory /usr/share/phpmyadmin/setup/lib>
 Order Deny,Allow
 Deny from All
</Directory>
```
Aktivirajte konfiguracijo in znova zaženite Apache.
```
a2enconf phpmyadmin
systemctl restart apache2
```
V naslednjem koraku bomo konfigurirali konfiguracijsko shrambo (bazo podatkov) phpMyadmin.

Prijavite se v MariaDB kot root uporabnik:
```
mysql -u root -p
```
V lupini MariaDB ustvarite novo bazo podatkov za PHPMyAdmin:
```
MariaDB [(none)]> CREATE DATABASE phpmyadmin;
```
Nato ustvarite novega uporabnika:
```
MariaDB [(none)]> CREATE USER 'pma'@'localhost' IDENTIFIED BY 'mypassword';
```
Zamenjajte besedo mypassword z varnim geslom po vaši izbiri v zgornjih in spodnjih ukazih, obakrat uporabite isto geslo. Nato uporabniku dodelite dostop do te baze podatkov in znova naložite dovoljenja za bazo podatkov.
```
MariaDB [(none)]> GRANT ALL PRIVILEGES ON phpmyadmin.* TO 'pma'@'localhost' IDENTIFIED BY 'mypassword' WITH GRANT OPTION;
MariaDB [(none)]> FLUSH PRIVILEGES;
MariaDB [(none)]> EXIT;
```
Končno naložite tabele SQL v bazo podatkov:
```
mysql -u root -p phpmyadmin < /usr/share/phpmyadmin/sql/create_tables.sql
```
Na zahtevo vnesite korensko geslo MariaDB.

Vse, kar moramo zdaj storiti, je, da nastavimo uporabniške podrobnosti phpmyadmin v konfiguracijski datoteki. Ponovno odprite datoteko v urejevalniku nano:
```
nano /usr/share/phpmyadmin/config.inc.php
```
Pomaknite se navzdol, dokler ne vidite spodnjih vrstic in jih uredite:
```
/* User used to manipulate with storage */
$cfg['Servers'][$i]['controlhost'] = 'localhost';
$cfg['Servers'][$i]['controlport'] = '';
$cfg['Servers'][$i]['controluser'] = 'pma';
$cfg['Servers'][$i]['controlpass'] = 'mypassword';

/* Storage database and tables */
$cfg['Servers'][$i]['pmadb'] = 'phpmyadmin';
$cfg['Servers'][$i]['bookmarktable'] = 'pma__bookmark';
$cfg['Servers'][$i]['relation'] = 'pma__relation';
$cfg['Servers'][$i]['table_info'] = 'pma__table_info';
$cfg['Servers'][$i]['table_coords'] = 'pma__table_coords';
$cfg['Servers'][$i]['pdf_pages'] = 'pma__pdf_pages';
$cfg['Servers'][$i]['column_info'] = 'pma__column_info';
$cfg['Servers'][$i]['history'] = 'pma__history';
$cfg['Servers'][$i]['table_uiprefs'] = 'pma__table_uiprefs';
$cfg['Servers'][$i]['tracking'] = 'pma__tracking';
$cfg['Servers'][$i]['userconfig'] = 'pma__userconfig';
$cfg['Servers'][$i]['recent'] = 'pma__recent';
$cfg['Servers'][$i]['favorite'] = 'pma__favorite';
$cfg['Servers'][$i]['users'] = 'pma__users';
$cfg['Servers'][$i]['usergroups'] = 'pma__usergroups';
$cfg['Servers'][$i]['navigationhiding'] = 'pma__navigationhiding';
$cfg['Servers'][$i]['savedsearches'] = 'pma__savedsearches';
$cfg['Servers'][$i]['central_columns'] = 'pma__central_columns';
$cfg['Servers'][$i]['designer_settings'] = 'pma__designer_settings';
$cfg['Servers'][$i]['export_templates'] = 'pma__export_templates';
```
Z rdečo sem označil vrstice, ki sem jih uredil. Zamenjajte mypassword z geslom, ki ste ga izbrali za uporabnika phpmyadmin. Upoštevajte, da je bil odstranjen tudi // pred vrsticami!

### 2.15. Namestite spletno pošto RoundCube (neobvezno)
V tem poglavju bomo namestili odjemalca spletne pošte RoundCube. Najprej moramo ročno ustvariti zbirko podatkov za Roundcube, saj trenutno obstaja težava v namestitvenem programu RoundCube Debian, zaradi katere ne uspe samodejno ustvariti baze podatkov. Zaženite ta ukaz, da ustvarite bazo podatkov:
```
echo "CREATE DATABASE roundcube;" | mysql --defaults-file=/etc/mysql/debian.cnf
```
Nato namestite RoundCube s tem ukazom:
```
apt-get install roundcube roundcube-core roundcube-mysql roundcube-plugins
```
Namestitveni program bo postavil naslednja vprašanja:
```
Configure database for roundcube with dbconfig.common? <-- yes
MySQL application password for roundcube: <-- press enter
```
Nato uredite datoteko RoundCube /etc/roundcube/config.inc.php in prilagodite nekaj nastavitev:
```
nano /etc/roundcube/config.inc.php
```
Nastavite default_host na localhost in smtp_server.
```
$config['default_host'] = 'localhost';
$config['smtp_server'] = 'localhost';
$config['smtp_port']  = 25;
```
Nato uredite konfiguracijsko datoteko Apache RoundCube /etc/apache2/conf-enabled/roundcube.conf:
```
nano /etc/apache2/conf-enabled/roundcube.conf
```
In dodajte vrstico vzdevka za vzdevek apache /webmail in eno za /roundcube, vrstico lahko dodate takoj na začetku datoteke. OPOMBA: Ne uporabljajte /mail kot vzdevek, sicer bo e-poštni modul rmnetdov prenehal delovati!
```
Alias /roundcube /var/lib/roundcube
Alias /webmail /var/lib/roundcube
```
Nato znova naložite Apache:
```
systemctl reload apache2
```
Zdaj lahko do RoundCube dostopate na naslednji način:

* **_http(s)://192.168.0.100/webmail_**
* **_http(s)://www.example.com/webmail_**
* **_http(s)://server1.example.com:8080/webmail_** (po namestitvi RM-Net - DOV CP glejte naslednje poglavje)

![RoundCube](https://www.howtoforge.com/images/perfect_server_debian_8_4_apache_dovecot/big/roundcube_webmail.png)

Obstaja nekaj vtičnikov za integracijo spletne pošte RoundCube z RM-Net - DOV CP, tukaj si oglejte navodila za [namestitev vtičnika RM-Net - DOV CP RoundCube](https://github.com/RMNetDOV/RMNetDOV3/wiki/Namestite-vti%C4%8Dnike-RM-Net---DOV-CP-3---Roundcube-na-Debian-10).

[Namestitev spletne pošte RoundCube na Debian 10 (Buster)](https://github.com/RMNetDOV/RMNetDOV3/wiki/Namestitev-spletne-po%C5%A1te-RoundCube-na-Debian-10-(Buster))

### 2.16. Namestite RM-Net - DOV CP

## 3. Namestitev primarnega strežnika DNS
Prijavite se kot root ali zaženite
```
su -
```
da postanete korenski uporabnik na vašem strežniku, preden nadaljujete. **POMEMBNO:** Uporabiti morate 'su -' in ne samo 'su', sicer bo Debian napačno nastavil spremenljivko PATH.

### 3.1. Namestite strežnik SSH (izbirno)
Če med namestitvijo sistema niste namestili strežnika OpenSSH, lahko to storite zdaj:
```
apt-get install ssh openssh-server
```
Od zdaj naprej lahko uporabljate odjemalca SSH, kot je [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) , in se s svoje delovne postaje povežete s strežnikom Debian 9 ter sledite preostalim korakom iz te vadnice.

### 3.2. Namestite lupinski urejevalnik besedila (izbirno)
V tej vadnici bomo uporabljali nano urejevalnik besedil. Nekateri uporabniki imajo raje klasični urejevalnik vi, zato bomo tukaj namestili oba urejevalnika. Privzeti program vi se v Debianu in Ubuntuju obnaša čudno; da to popravimo, namestimo vim-nox:
```
apt-get install nano vim-nox
```
Če je vi vaš najljubši urejevalnik, zamenjajte nano z vi v naslednjih ukazih za urejanje datotek.


### 3.3. Konfigurirajte ime gostitelja in gostitelje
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

### 3.4. Posodobite svojo namestitev Debian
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

### 3.5. Spremenite privzeto lupino
_/bin/sh_ je simbolna povezava do _/bin/dash_ , vendar potrebujemo _/bin/bash_ , ne _/bin/dash_ . Zato naredimo tole:
```
dpkg-reconfigure dash
```
Uporabiti pomišljaj kot privzeto sistemsko lupino _(/bin/sh)?_ **<-- Ne**

Če tega ne storite, namestitev RM-Net - DOV CP ne bo uspela.

### 3.6. Sinhronizirajte sistemsko uro
**Priporočljivo je, da** sistemsko uro sinhronizirate s strežnikom NTP (omrežni časovni protokol) prek **interneta**. Preprosto teci
```
apt-get -y install ntp
```
in vaš sistemski čas bo vedno sinhroniziran.

### 3.7. Namestite MySQL, rkhunter
Namestite strežnik MySQL. Primerek strežnika MySQL je potreben na vsakem strežniku, saj ga RM-Net - DOV CP uporablja za sinhronizacijo konfiguracije med strežniki.
```
apt-get -y install mariadb-client mariadb-server
```

### 3.8. Namestite PHP
PHP in mcrypt je mogoče namestiti na naslednji način:
```
apt-get install php7.3-mysql php7.3-cli php7.3-mbstring php7.3-curl mcrypt sudo curl
```

### 3.9. Namestite fail2ban in požarni zid UFW
To ni obvezno, vendar priporočljivo, ker nadzornik RM-Net - DOV CP poskuša prikazati dnevnik:
```
apt-get install fail2ban
```
Če želite fail2ban nadzorovati PureFTPd in ​​Dovecot, ustvarite datoteko _/etc/fail2ban/jail.local_:
```
nano /etc/fail2ban/jail.local
```
In mu dodajte naslednjo konfiguracijo.
```
[pure-ftpd]
enabled = true
port = ftp
filter = pure-ftpd
logpath = /var/log/syslog
maxretry = 3

[dovecot]
enabled = true
filter = dovecot
logpath = /var/log/mail.log
maxretry = 5

[postfix-sasl]
enabled = true
port = smtp
filter = postfix[mode=auth]
logpath = /var/log/mail.log
maxretry = 3
```
Nato znova zaženite fail2ban:
```
systemctl restart fail2ban
```
Če želite namestiti požarni zid UFW, zaženite ta ustrezni ukaz:
```
apt-get install ufw
```

### 3.10. Namestite strežnik BIND DNS
BIND lahko namestite na naslednji način:
```
apt-get install bind9 dnsutils
```
Če je vaš strežnik navidezni stroj, je zelo priporočljivo namestiti demon hasged, da dobite večjo entropijo za podpisovanje DNSSEC. Haged lahko namestite tudi na nevirtualne strežnike, ne bi smelo škoditi.
```
apt-get install haveged
```

### 3.11 Namestite RM-Net - DOV CP

## 4. Namestitev sekundarnega strežnika DNS
Prijavite se kot root ali zaženite
```
su -
```
da postanete korenski uporabnik na vašem strežniku, preden nadaljujete. **POMEMBNO:** Uporabiti morate 'su -' in ne samo 'su', sicer bo Debian napačno nastavil spremenljivko PATH.

### 4.1. Namestite strežnik SSH (izbirno)
Če med namestitvijo sistema niste namestili strežnika OpenSSH, lahko to storite zdaj:
```
apt-get install ssh openssh-server
```
Od zdaj naprej lahko uporabljate odjemalca SSH, kot je [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) , in se s svoje delovne postaje povežete s strežnikom Debian 9 ter sledite preostalim korakom iz te vadnice.

### 4.2. Namestite lupinski urejevalnik besedila (izbirno)
V tej vadnici bomo uporabljali nano urejevalnik besedil. Nekateri uporabniki imajo raje klasični urejevalnik vi, zato bomo tukaj namestili oba urejevalnika. Privzeti program vi se v Debianu in Ubuntuju obnaša čudno; da to popravimo, namestimo vim-nox:
```
apt-get install nano vim-nox
```
Če je vi vaš najljubši urejevalnik, zamenjajte nano z vi v naslednjih ukazih za urejanje datotek.


### 4.3. Konfigurirajte ime gostitelja in gostitelje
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

### 4.4. Posodobite svojo namestitev Debian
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

### 4.5. Spremenite privzeto lupino
_/bin/sh_ je simbolna povezava do _/bin/dash_ , vendar potrebujemo _/bin/bash_ , ne _/bin/dash_ . Zato naredimo tole:
```
dpkg-reconfigure dash
```
Uporabiti pomišljaj kot privzeto sistemsko lupino _(/bin/sh)?_ **<-- Ne**

Če tega ne storite, namestitev RM-Net - DOV CP ne bo uspela.

### 4.6. Sinhronizirajte sistemsko uro
**Priporočljivo je, da** sistemsko uro sinhronizirate s strežnikom NTP (omrežni časovni protokol) prek **interneta**. Preprosto teci
```
apt-get -y install ntp
```
in vaš sistemski čas bo vedno sinhroniziran.

### 4.7. Namestite MySQL, rkhunter
Namestite strežnik MySQL. Primerek strežnika MySQL je potreben na vsakem strežniku, saj ga RM-Net - DOV CP uporablja za sinhronizacijo konfiguracije med strežniki.
```
apt-get -y install mariadb-client mariadb-server
```

### 4.8. Namestite PHP
PHP in mcrypt je mogoče namestiti na naslednji način:
```
apt-get install php7.3-mysql php7.3-cli php7.3-mbstring php7.3-curl mcrypt sudo curl
```

### 4.9. Namestite fail2ban in požarni zid UFW
To ni obvezno, vendar priporočljivo, ker nadzornik RM-Net - DOV CP poskuša prikazati dnevnik:
```
apt-get install fail2ban
```
Če želite fail2ban nadzorovati PureFTPd in ​​Dovecot, ustvarite datoteko _/etc/fail2ban/jail.local_:
```
nano /etc/fail2ban/jail.local
```
In mu dodajte naslednjo konfiguracijo.
```
[pure-ftpd]
enabled = true
port = ftp
filter = pure-ftpd
logpath = /var/log/syslog
maxretry = 3

[dovecot]
enabled = true
filter = dovecot
logpath = /var/log/mail.log
maxretry = 5

[postfix-sasl]
enabled = true
port = smtp
filter = postfix[mode=auth]
logpath = /var/log/mail.log
maxretry = 3
```
Nato znova zaženite fail2ban:
```
systemctl restart fail2ban
```
Če želite namestiti požarni zid UFW, zaženite ta ustrezni ukaz:
```
apt-get install ufw
```

### 4.10. Namestite strežnik BIND DNS
BIND lahko namestite na naslednji način:
```
apt-get install bind9 dnsutils
```
Če je vaš strežnik navidezni stroj, je zelo priporočljivo namestiti demon hasged, da dobite večjo entropijo za podpisovanje DNSSEC. Haged lahko namestite tudi na nevirtualne strežnike, ne bi smelo škoditi.
```
apt-get install haveged
```

### 4.11 Namestite RM-Net - DOV CP