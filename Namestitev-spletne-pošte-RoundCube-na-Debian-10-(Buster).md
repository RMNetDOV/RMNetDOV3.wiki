Ta vadnica prikazuje namestitev najnovejše spletne pošte RoundCube v Debian 10. Roundcube je enostaven za uporabo odjemalec spletne pošte s podporo za IMAP in SMTP, ki ga je mogoče razširiti z vtičniki. V Debianu 7 je bil RoundCube na voljo kot paket .deb, ni bil najnovejša različica, vendar ga je bilo vsaj enostavno namestiti z apt. Za trenutno izdajo Debiana paket RoundCube ni več na voljo, zato bom tukaj opisal namestitev iz izvorne kode. Ta vadnica vsebuje neobvezno poglavje, ki opisuje korake za povezovanje RoundCube z nadzorno ploščo gostovanja RM-Net - DOV CP 3.

### Predpogoji
* Operacijski sistem Debian 10.
* Spletni strežnik Apache z nameščenim mod_php. Če apache še ni nameščen, si oglejte naš [vodnik LAMP](https://www.howtoforge.com/installing-apache2-with-php5-and-mysql-support-on-debian-wheezy)  ali P [erfect Server](https://www.howtoforge.com/tutorial/perfect-server-debian-8-jessie-apache-bind-dovecot-rmnetdov-3/)  setup za namestitev primernega okolja.
* E-poštni strežnik (SMTP + IMAP), s katerim se bo Roundcube povezal. To je lahko lokalni strežnik (npr. če uporabljate eno od popolnih nastavitev strežnika) ali oddaljeni strežnik.
* Ime gostitelja strežnika, ki ga bom uporabil v tej vadnici, je server1.example.com z naslovom IP 192.168.1.100. Zamenjajte to z naslovom IP in imenom gostitelja vašega strežnika.

### Namestitev RoundCube
RoundCube bom namestil v imenik /opt/roundcube, da zagotovim, da ta namestitev ne bo naletela na sistemske pakete Debian. Prvi korak je namestitev wget, ustvarjanje imenika /opt/roundcube in prenos najnovejše različice RoundCube z wgetom v ta imenik. Trenutna različica RoundCube je 1.1.3 v času, ko pišem to vadnico, poglejte na [spletno stran RoundCube](https://roundcube.net/)  in preverite, ali obstaja novejša različica, ki jo lahko uporabite.

Prijavite se kot root uporabnik na lupino vašega strežnika, nato namestite wget in urejevalnik nano:
```
apt-get install wget nano
```
Ustvarite imenik in ga vnesite z ukazom "cd":
```
mkdir /opt/roundcube
cd /opt/roundcube
```
Prenesite datoteko RoundCube tar.gz in jo razpakirajte:
```
wget https://github.com/RMNetDOV/RMNetDOV_RoundCube/archive/refs/tags/v1.6.0.tar.gz -O RMNetDOV_RoundCube.tar.gz
tar xfz RMNetDOV_RoundCube.tar.gz
```
Datoteke RoundCube so zdaj v mapi /opt/roundcube/roundcubemail-1.1.3. Naslednji korak je, da jih premaknete za en imenik navzgor v /opt/roundcube.
```
mv RMNetDOV_RoundCube-1.6.0/* .
mv RMNetDOV_RoundCube-1.6.0/.htaccess .
```
Pika na koncu obeh ukazov je obvezna in del ukaza, ne spreglejte je! Izbrišite prazen imenik in datoteko tar.gz.
```
rm -rf RMNetDOV_RoundCube-1.6.0
rm RMNetDOV_RoundCube.tar.gz
```
In spremenite lastnika vseh datotek v uporabnika, kot se izvaja strežnik Apache.
```
chown -R www-data:www-data /opt/roundcube
```

### Namestite zbirko podatkov RoundCube
Roundcube potrebuje zbirko podatkov za shranjevanje nastavitev nabiralnika, stikov itd. Tukaj bom uporabil MySQL (ali MariaDB) kot zaledje baze podatkov. Zdaj bomo v MySQL ustvarili bazo podatkov z imenom "roundcubemail" in uporabnika z imenom "roundcube".

Prijavite se v strežnik MySQL z naslednjim ukazom:
```
mysql --defaults-file=/etc/mysql/debian.cnf
```
Nato izvedite naslednje ukaze v lupini baze podatkov MySQl, da ustvarite bazo podatkov in uporabnika baze podatkov. Zamenjajte besedo " skrivno geslo" v spodnjih ukazih z geslom po vaši izbiri.
```
CREATE DATABASE roundcubemail;
GRANT ALL PRIVILEGES ON roundcubemail.* TO roundcube@localhost IDENTIFIED BY 'secretpassword';
flush privileges;
quit
```
Sedaj bomo uvozili tabele RoundCube iz datoteke  mysql.initial.sql v našo novo bazo podatkov.

Zaženite naslednji ukaz v lupini Linux:
```
mysql --defaults-file=/etc/mysql/debian.cnf roundcubemail < /opt/roundcube/SQL/mysql.initial.sql
```

### Konfigurirajte RoundCube in Apache
V tem koraku bomo konfigurirali podrobnosti baze podatkov v RoundCube in dodali konfiguracijsko datoteko RoundCube v Apache.

Začel bom s konfiguracijo baze podatkov v RoundCube. Zaženite naslednje ukaze, da ustvarite novo datoteko config.inc.php na podlagi vzorčne konfiguracijske datoteke in jo odprite v urejevalniku nano.
```
cd /opt/roundcube/config
cp -pf config.inc.php.sample config.inc.php
nano config.inc.php
```
Poiščite konfiguracijsko vrstico baze podatkov, ki se začne z  $config['db_dsnw'] in jo zamenjajte z naslednjo vrstico:
```
$config['db_dsnw'] = 'mysql://roundcube:secretpassword@localhost/roundcubemail';
```
Besedo "skrivno geslo" morate zamenjati z geslom, ki ste ga izbrali za bazo podatkov.

Nato poiščite vrstico "smtp_server" in tukaj nastavite ime gostitelja vašega strežnika SMTP. V mojem primeru je poštni strežnik lokalni strežnik, zato bom strežnik nastavil na "localhost".
```
$config['smtp_server'] = 'localhost';
```
Zdaj je čas, da konfigurirate Apache. Ustvaril bom novo konfiguracijsko datoteko roundcube.conf v mapi  /etc/apache2/conf-available/.
```
nano /etc/apache2/conf-available/roundcube.conf
```
V to datoteko dodajte naslednje vrstice in jo shranite.
```
Alias /roundcube /opt/roundcube
Alias /webmail /opt/roundcube

<Directory /opt/roundcube>
 Options +FollowSymLinks
 # AddDefaultCharset UTF-8
 AddType text/x-component .htc
 
 <IfModule mod_php5.c>
 AddType application/x-httpd-php .php
 php_flag display_errors Off
 php_flag log_errors On
 # php_value error_log logs/errors
 php_value upload_max_filesize 10M
 php_value post_max_size 12M
 php_value memory_limit 64M
 php_flag zlib.output_compression Off
 php_flag magic_quotes_gpc Off
 php_flag magic_quotes_runtime Off
 php_flag zend.ze1_compatibility_mode Off
 php_flag suhosin.session.encrypt Off
 #php_value session.cookie_path /
 php_flag session.auto_start Off
 php_value session.gc_maxlifetime 21600
 php_value session.gc_divisor 500
 php_value session.gc_probability 1
 </IfModule>

 <IfModule mod_rewrite.c>
 RewriteEngine On
 RewriteRule ^favicon\.ico$ skins/larry/images/favicon.ico
 # security rules:
 # - deny access to files not containing a dot or starting with a dot
 # in all locations except installer directory
 RewriteRule ^(?!installer)(\.?[^\.]+)$ - [F]
 # - deny access to some locations
 RewriteRule ^/?(\.git|\.tx|SQL|bin|config|logs|temp|tests|program\/(include|lib|localization|steps)) - [F]
 # - deny access to some documentation files
 RewriteRule /?(README\.md|composer\.json-dist|composer\.json|package\.xml)$ - [F]
 </IfModule>

 <IfModule mod_deflate.c>
 SetOutputFilter DEFLATE
 </IfModule>

 <IfModule mod_expires.c>
 ExpiresActive On
 ExpiresDefault "access plus 1 month"
 </IfModule>

 FileETag MTime Size

 <IfModule mod_autoindex.c>
 Options -Indexes
 </ifModule>

 AllowOverride None
 Require all granted
</Directory>

<Directory /opt/roundcube/plugins/enigma/home>
 Options -FollowSymLinks
 AllowOverride None
 Require all denied
</Directory>

<Directory /opt/roundcube/config>
 Options -FollowSymLinks
 AllowOverride None
 Require all denied
</Directory>

<Directory /opt/roundcube/temp>
 Options -FollowSymLinks
 AllowOverride None
 Require all denied
</Directory>

<Directory /opt/roundcube/logs>
 Options -FollowSymLinks
 AllowOverride None
 Require all denied
</Directory>
```
2 vrstici vzdevka v prvih dveh vrsticah omogočata, da je RoundCube na vašem strežniku na voljo kot /roundcube in /webmail.

Omogoči konfiguracijo in znova naloži apache:
```
a2enconf roundcube
service apache2 reload
```
To je to, RoundCube je zdaj v celoti nameščen na vašem strežniku in ga lahko dosežete na naslovu IP strežnika in imenu gostitelja prek vzdevkov /roundcube in /webmail. IP mojega strežnika je 192.168.1.100; za to lahko odprem RoundCube s http://192.168.1.100/webmail

![](https://www.howtoforge.com/images/roundcube-install-on-debian-8-jessie/big/roundcube_login.png)

![](https://www.howtoforge.com/images/roundcube-install-on-debian-8-jessie/big/roundcube_index.png)

### Namestitev vtičnika RM-Net - DOV CP 3 RoundCube (izbirno)
Ko ima vaš strežnik nameščen RM-Net - DOV CP 3, je zelo priporočljivo namestiti vtičnik RM-Net - DOV CP RoundCube. To vašim e-poštnim uporabnikom omogoča, da upravljajo svoje samodejne odzivnike, e-poštne filtre in druge nastavitve nabiralnika znotraj RoundCube.

Vtičnik RM-Net - DOV CP 3 RoundCube je povezan z RM-Net - DOV CP 3 z oddaljenim API-jem RM-Net - DOV CP. Za uporabo tega API-ja potrebujemo oddaljenega uporabnika.


Prijavite se v RM-Net - DOV CP kot uporabnik "admin".

Če želite ustvariti takega uporabnika, pojdite na  _Sistem > Upravljanje uporabnikov > Oddaljeni uporabniki_ in kliknite gumb _Dodaj novega uporabnika_:

![](ds)

Vnesite uporabniško ime in geslo za novega oddaljenega uporabnika. Izbral bom uporabniško ime "roundcube" in geslo "!fdWEacBOG1d".

![](ad)

Nastavitev oddaljenega uporabnika omogoča natančen nadzor dostopa; omogočene morajo biti naslednje funkcije:

* Funkcije strežnika
* Funkcije odjemalca
* Uporabniške funkcije pošte
* Funkcije poštnih vzdevkov
* Uporabniške funkcije filtra neželene pošte
* Funkcije politike filtra neželene pošte
* Funkcije pošte fetchmail
* Funkcije seznama dovoljenih filtrov za vsiljeno pošto
* Funkcije črnega seznama filtra za vsiljeno pošto
* Funkcije filtriranja uporabnikov pošte

Na koncu kliknite _Shrani_.

![](ad)

Naslednji koraki so bili izvedeni na lupini vašega strežnika. Prijavite se kot root uporabnik.

Zdaj bomo potrdilo SSL RM-Net - DOV CP namestili v shrambo potrdil SSL iz Debiana.
```
cp /usr/local/rmnetdov/interface/ssl/rmnetdovserver.crt /usr/local/share/ca-certificates/
update-ca-certificates
```
Odprite datoteko /etc/php5/cgi/php.ini
```
nano /etc/php/7.3/apache2/php.ini
```
Pomaknite se navzdol, dokler ne vidite razdelka [openssl] datoteke in tam dodajte naslednjo vrstico:
```
openssl.cafile=/etc/ssl/certs/ca-certificates.crt
```
Nato znova zaženite apache.
```
service apache2 restart
```
Če želite prenesti dodatek, najprej namestite odjemalca Git.
```
apt-get install git
```
Prenesite najnovejšo različico vtičnika RoundCube RM-Net - DOV CP:
```
cd /tmp
git clone https://github.com/RMNetDOV/RMNetDOV3_Roundcube_plugins.git
cd /tmp/RMNetDOV3_Roundcube_plugins/
```
In premaknite vtičnik v imenik vtičnikov roundcube.
```
mv rmnetdov3_* /opt/roundcube/plugins
cd /opt/roundcube/plugins
```
Ustvarite novo datoteko config.inc.php za vtičnik na podlagi vzorčne konfiguracije in odprite datoteko v urejevalniku nano.
```
mv rmnetdov3_account/config/config.inc.php.dist rmnetdov3_account/config/config.inc.php
nano rmnetdov3_account/config/config.inc.php
```
Izpolnite podatke o oddaljenem uporabniku in shranite datoteko.
```
<?php
$rcmail_config['identity_limit'] = false;
$rcmail_config['remote_soap_user'] = 'roundcube';
$rcmail_config['remote_soap_pass'] = '!fdWEacBOG1d';
$rcmail_config['soap_url'] = 'https://server1.example.com:8080/remote/';
?>
```
Zamenjajte server1.example.com z imenom gostitelja strežnika. Kadar se za povezavo Remote API uporablja SSL (HTTPS), je pomembno, da se ime gostitelja v konfiguraciji RoundCube ujema z imenom gostitelja potrdila SSL vmesnika RM-Net - DOV CP. Ime gostitelja SSL certifikata RM-Net - DOV CP lahko preverite z ukazom:
```
openssl x509 -in /usr/local/share/ca-certificates/rmnetdovserver.crt -text -noout | grep Subject:
```
Rezultat je v mojem primeru:
```
Subject: C=DE, ST=Niedersachsen, L=Lueneburg, O=RMNetDOV UG, OU=IT, CN=server1.example.com/emailAddress=webmaster@server1.example.com
```
Torej se ime gostitelja "server1.example.com" v konfiguracijski datoteki vtičnika ujema z imenom gostitelja v potrdilu SSL.

Zdaj bomo aktivirali nove vtičnike v RoundCube. Odprite konfiguracijsko datoteko v urejevalniku:
```
nano /opt/roundcube/config/config.inc.php
```
in dodajte naslednjo vrstico na konec datoteke:
```
$rcmail_config['plugins'] = array("jqueryui", "rmnetdov3_account", "rmnetdov3_autoreply", "rmnetdov3_pass", "rmnetdov3_spam", "rmnetdov3_fetchmail", "rmnetdov3_filter");
```
Zdaj se lahko prijavite v RoundCube, nove možnosti najdete pod Nastavitve > Račun .

![](as)

Splošni račun.

![](ad)

Nastavitev poštnega filtra.

![](as)

Nastavitev Fetchmaila.