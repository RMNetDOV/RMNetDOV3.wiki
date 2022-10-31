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

## 5. Posodobite svojo namestitev Debian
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

## 6. Spremenite privzeto lupino
_/bin/sh_ je simbolna povezava do _/bin/dash_ , vendar potrebujemo _/bin/bash_ , ne _/bin/dash_ . Zato naredimo tole:
```
dpkg-reconfigure dash
```
Uporabiti pomišljaj kot privzeto sistemsko lupino _(/bin/sh)?_ **<-- Ne**
Če tega ne storite, namestitev RM-Net - DOV CP ne bo uspela.

## 7. Sinhronizirajte sistemsko uro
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
```
apt-get install amavisd-new spamassassin clamav clamav-daemon unzip bzip2 arj nomarch lzop cabextract p7zip p7zip-full unrar lrzip apt-listchanges libnet-ldap-perl libauthen-sasl-perl clamav-docs daemon libio-string-perl libio-socket-ssl-perl libnet-ident-perl zip libnet-dns-perl libdbd-mysql-perl postgrey
```
Nastavitev RM-Net - DOV CP 3 uporablja amavisd, ki interno naloži knjižnico filtrov SpamAssassin, tako da lahko zaustavimo SpamAssassin, da sprostimo nekaj RAM-a:
```
systemctl stop spamassassin
systemctl disable spamassassin
```

## 10. Namestite spletni strežnik Apache in PHP
Apache2, PHP, FCGI, suExec, Pear in mcrypt je mogoče namestiti na naslednji način:
```
apt-get -y install apache2 apache2-doc apache2-utils libapache2-mod-php php7.3 php7.3-common php7.3-gd php7.3-mysql php7.3-imap php7.3-cli php7.3-cgi libapache2-mod-fcgid apache2-suexec-pristine php-pear mcrypt  imagemagick libruby libapache2-mod-python php7.3-curl php7.3-intl php7.3-pspell php7.3-recode php7.3-sqlite3 php7.3-tidy php7.3-xmlrpc php7.3-xsl memcached php-memcache php-imagick php-gettext php7.3-zip php7.3-mbstring memcached libapache2-mod-passenger php7.3-soap php7.3-fpm php7.3-opcache php-apcu libapache2-reload-perl
```
Nato zaženite naslednji ukaz, da omogočite module Apache _suexec_, _rewrite_, _ssl_, _actions_ in _include_ (plus _dav_, _dav_fs_ in _auth_digest_, če želite uporabljati WebDAV):
```
a2enmod suexec rewrite ssl actions include dav_fs dav auth_digest cgi headers actions proxy_fcgi alias
```
Da zagotovimo, da strežnika ni mogoče napadeti z [ranljivostjo HTTPOXY](https://www.howtoforge.com/tutorial/httpoxy-protect-your-server/) , bomo globalno onemogočili glavo HTTP_PROXY v apache z dodajanjem konfiguracijske datoteke /etc/apache2/conf-available/httpoxy.conf.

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

**11. Namestite Let's Encrypt**
RM-Net - DOV CP zdaj uporablja acme.sh kot odjemalca Let's Encrypt. Namestite acme.sh z naslednjim ukazom:
```
curl https://get.acme.sh | sh -s
```

**12. Namestite Mailman**
RM-Net - DOV CP vam omogoča upravljanje (ustvarjanje/spreminjanje/brisanje) poštnih seznamov Mailman. Če želite uporabiti to funkcijo, namestite Mailman na naslednji način:
```
apt-get install mailman
```
Izberite vsaj en jezik, npr.
```
Languages to support: <-- en (English)
Missing site list <-- Ok
```
Preden lahko zaženemo Mailman, je treba ustvariti prvi poštni seznam z imenom _mailman_:
```
newlist mailman
```
```
root@server1:~# newlist mailman
Enter the email of the person running the list: <-- admin email address, e.g. listadmin@example.com
Initial mailman password: <-- admin password for the mailman list
To finish creating your mailing list, you must edit your /etc/aliases (or
equivalent) file by adding the following lines, and possibly running the
`newaliases' program:

## mailman mailing list
mailman:              "|/var/lib/mailman/mail/mailman post mailman"
mailman-admin:        "|/var/lib/mailman/mail/mailman admin mailman"
mailman-bounces:      "|/var/lib/mailman/mail/mailman bounces mailman"
mailman-confirm:      "|/var/lib/mailman/mail/mailman confirm mailman"
mailman-join:         "|/var/lib/mailman/mail/mailman join mailman"
mailman-leave:        "|/var/lib/mailman/mail/mailman leave mailman"
mailman-owner:        "|/var/lib/mailman/mail/mailman owner mailman"
mailman-request:      "|/var/lib/mailman/mail/mailman request mailman"
mailman-subscribe:    "|/var/lib/mailman/mail/mailman subscribe mailman"
mailman-unsubscribe:  "|/var/lib/mailman/mail/mailman unsubscribe mailman"

Hit enter to notify mailman owner... <-- ENTER

root@server1:~#
```
Nato odpri _/etc/aliases_...
```
nano /etc/aliases
```
...in dodajte naslednje vrstice:
```
[...]
## mailman mailing list
mailman:              "|/var/lib/mailman/mail/mailman post mailman"
mailman-admin:        "|/var/lib/mailman/mail/mailman admin mailman"
mailman-bounces:      "|/var/lib/mailman/mail/mailman bounces mailman"
mailman-confirm:      "|/var/lib/mailman/mail/mailman confirm mailman"
mailman-join:         "|/var/lib/mailman/mail/mailman join mailman"
mailman-leave:        "|/var/lib/mailman/mail/mailman leave mailman"
mailman-owner:        "|/var/lib/mailman/mail/mailman owner mailman"
mailman-request:      "|/var/lib/mailman/mail/mailman request mailman"
mailman-subscribe:    "|/var/lib/mailman/mail/mailman subscribe mailman"
mailman-unsubscribe:  "|/var/lib/mailman/mail/mailman unsubscribe mailman"
```
Teči:
```
newaliases
```
in znova zaženite Postfix:
```
systemctl restart postfix
```
Nazadnje moramo omogočiti konfiguracijo Mailman Apache:
```
ln -s /etc/mailman/apache.conf /etc/apache2/conf-enabled/mailman.conf
```
To definira vzdevek _/cgi-bin/mailman/_ za vse vgostitelje Apache, kar pomeni, da lahko dostopate do skrbniškega vmesnika Mailman za seznam na _http://server1.example.com/cgi-bin/mailman/admin/_ in spletno stran za uporabnike poštnega seznama najdete na _http://server1.example.com/cgi-bin/mailman/listinfo/_.

Pod _http://server1.example.com/pipermail_ najdete arhive poštnih seznamov.

Nato znova zaženite Apache:
```
systemctl restart apache2
```
Nato zaženite demon Mailman:
```
systemctl restart mailman
```

**13. Namestite PureFTPd in ​​Quota**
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
Country Name (2 letter code) [AU]: **<-- Enter your Country Name (e.g., "DE").**
State or Province Name (full name) [Some-State]: **<-- Enter your State or Province Name.**
Locality Name (eg, city) []: **<-- Enter your City.**
Organization Name (eg, company) [Internet Widgits Pty Ltd]: **<-- Enter your Organization Name (e.g., the name of your company).**
Organizational Unit Name (eg, section) []: **<-- Enter your Organizational Unit Name (e.g. "IT Department").**
Common Name (eg, YOUR name) []: **<-- Enter the Fully Qualified Domain Name of the system (e.g. "server1.example.com").**
Email Address []: **<-- Enter your Email Address.**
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

**14. Namestite strežnik BIND DNS**
BIND lahko namestite na naslednji način:
```
apt-get install bind9 dnsutils
```
Če je vaš strežnik navidezni stroj, je zelo priporočljivo namestiti demon hasged, da dobite večjo entropijo za podpisovanje DNSSEC. Haged lahko namestite tudi na nevirtualne strežnike, ne bi smelo škoditi.
```
apt-get install haveged
```

