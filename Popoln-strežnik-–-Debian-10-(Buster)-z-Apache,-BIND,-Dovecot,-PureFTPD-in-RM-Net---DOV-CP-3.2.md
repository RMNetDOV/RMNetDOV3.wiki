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