Ta vadnica podrobno prikazuje, kako namestiti Debian 10 - Buster - minimalni strežnik s številnimi posnetki zaslona. Namen tega priročnika je zagotoviti minimalno nastavitev, ki jo lahko uporabite kot osnovo za naše druge vadnice za Debian 10 tukaj na howtoforge.com.

## 1. Zahteve
Za namestitev strežniškega sistema Debian 10 boste potrebovali naslednje:
Omrežni namestitveni CD Debian Buster, ki je na voljo tukaj: 64-
bitni: https://cdimage.debian.org/mirror/cdimage/release/current/amd64/iso-cd/debian-10.0.0-amd64-netinst.iso  (x86_64 / amd64)
Hitra internetna povezava.
Uporabil bom namestitveni medij Debian 10.0 64Bit (amd64).

Povezave za prenos Debian se redno spreminjajo. Če zgornje povezave ne delujejo več, pojdite sem in pridobite najnovejšo sliko netinst Debian:  https://www.debian.org/distrib/netinst  ali s  https://cdimage.debian.org/mirror/cdimage/

## 2. Predhodna opomba
V tej vadnici bom uporabil ime gostitelja _server1.example.com_ z naslovom IP _192.168.0.100_ in prehodom _192.168.0.1_ . Te nastavitve se lahko za vas razlikujejo, zato jih morate po potrebi zamenjati.

## 3. Osnovni sistem Debian
V sistem (ali pogon USB, kamor ste namestili datoteko iso) vstavite omrežni namestitveni CD Debian 10 (Buster) in se zaženite z njega. Ko uporabljate programsko opremo za virtualizacijo, kot je VMware ali Virtualbox, nato izberete minimalno iso datoteko Debian 10 kot izvorno datoteko za pogon DVD VM, vam je za to ni treba najprej zapisati na CD ali DVD.


Izberite Namesti (to bo zagnalo besedilni namestitveni program - če imate raje grafični namestitveni program, izberite _Grafična namestitev_ ):

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-1.png)

Izberite svoj jezik:

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-7.png)

Nato izberite svojo lokacijo in izberite razporeditev tipkovnice. naslednji zasloni se bodo razlikovali glede na vaše izbire. Samo izberite, katera država in razporeditev tipkovnice sta pravi za vas, saj določata jezik, ki ga bo vaš sistem Debian uporabljal v lupini, in katera razporeditev tipkovnice se uporablja. V mojem primeru bom imel nemško razporeditev tipkovnice, vendar bom imel raje angleščino kot jezik lupine.

Izberite državo, ozemlje ali območje:

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-8.png)

Ponovno izberite svojo lokacijo, ozemlje ter jezik in tipkovnico:

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-9.png)

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-10.png)

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-11.png)

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-12.png)

Namestitveni program preveri namestitveni CD, vašo strojno opremo in konfigurira omrežje z DHCP, če je v omrežju strežnik DHCP:

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-13.png)

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-14.png)

Vnesite ime gostitelja. V tem primeru se moj sistem imenuje _server1.example.com_, zato vnesem _server1_:

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-2.png)

Vnesite ime svoje domene. V tem primeru je to _example.com_:

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-3.png)

Nato dajte root uporabniku geslo:

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-4.png)

Potrdite to geslo, da se izognete tipkarskim napakam:

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-5.png)

Ustvarite uporabniški račun za Linux, npr. svoje ime ali vzdevek. Za ta primer namestitve bom izbral ime "_administrator_" z uporabniškim imenom _administrator_ (ne uporabljajte uporabniškega imena _admin_, saj je to rezervirano ime v Debian Linux):

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-6.png)

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-15.png)

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-16.png)

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-17.png)

Zdaj morate particionirati trdi disk. Zaradi poenostavitve izberem _Vodeno - uporabi celoten disk_ - to bo ustvarilo veliko particijo za datotečni sistem / in še eno za zamenjavo (seveda je particioniranje popolnoma odvisno od vas - če veste, kaj počnete, particije lahko nastavite tudi ročno). Za sisteme gostovanja, kot so RM-Net - DOV CP 3 popolne vadnice za strežnik, boste morda želeli izbrati npr. 60 GB za / in veliko particijo /var, saj so vsi podatki o spletnih mestih in e-pošti shranjeni v podimenikih /var.

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-18.png)

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-19.png)

Izberite disk, ki ga želite particionirati:

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-20.png)

Nato izberite shemo razdelitve. Kot sem že omenil, sem zaradi enostavnosti izbral _Vse datoteke na eni particiji (priporočeno za nove uporabnike) - odvisno je od vaših želja, kaj boste izbrali tukaj_:

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-21.png)

Ko končate, izberite _Dokončaj particioniranje in zapiši spremembe na disk_:

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-22.png)

Izberite Da , ko vas vpraša: _"Zapisati spremembe na disk?"_:

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-23.png)

Nato se vaše nove particije ustvarijo in formatirajo. Zdaj so particije ustvarjene in osnovni sistem nameščen:

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-24.png)

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-25.png)

Morda se bodo pojavili naslednji zasloni, odvisno od vašega namestitvenega medija. Izvedel bom omrežno namestitev (vsi dodatni namestitveni paketi se prenesejo z interneta), zato se tukaj odločim, da ne bom skeniral dodatnih namestitvenih diskov.

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-26.png)

Nato morate konfigurirati apt. Ker uporabljamo zgoščenko Debian Netinstall, ki vsebuje le minimalen nabor paketov, moramo uporabiti omrežno ogledalo. Izberite državo, v kateri se nahaja omrežno ogledalo, ki ga želite uporabiti (običajno je to država, v kateri se nahaja vaš strežniški sistem):

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-27.png)

Nato izberite ogledalo, ki ga želite uporabiti (npr. _deb.debian.org_):

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-28.png)

Razen če uporabljate proxy HTTP, pustite naslednje polje prazno in pritisnite _Nadaljuj_:

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-29.png)

Apt zdaj posodablja svojo bazo podatkov o paketih:

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-30.png)

Anketo o uporabi paketa lahko preskočite tako, da izberete _Ne_:

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-32.png)

Samo izberemo standardne sistemske pripomočke in  _strežnik SSH_ (tako da se lahko po končani namestitvi takoj povežem s sistemom z odjemalcem SSH, kot 
je [PuTTY ) in pritisnemo ](http://chiark.greenend.org.uk/~sgtatham/putty/) _Nadaljuj_.

Nekateri morda trdijo, da standardnih sistemskih pripomočkov ne bi smeli namestiti na minimalen strežnik, toda po mojem mnenju boste večino standardnih pripomočkov vseeno potrebovali kasneje, zato jih bom namestil na ta strežnik kot del osnovne nastavitve.

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-33.png)

Zahtevani paketi se prenesejo in namestijo v sistem:

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-34.png)

Ko ste pozvani, da _namestite zagonski nalagalnik GRUB v glavni zagonski zapis?_, izberite _Da_:

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-35.png)

Namestitveni program vas bo morda vprašal, na kateri particiji bo Grub nameščen. Ta strežnik ima samo en trdi disk, zato tukaj izberem /dev/sda.

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-36.png)

Pritisnite enter in namestitveni program bo namestil Grub in končal namestitev.

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-37.png)

Namestitev osnovnega sistema je zdaj končana. Odstranite CD Debian Netinstall iz pogona CD in pritisnite _Nadaljuj_ za ponovni zagon sistema:

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-server-38.png)

Prvi zagon na novo nameščenega strežnika Debian 10: najprej boste videli zagonski zaslon Grub Boot Loaderja, pritisnite enter ali počakajte nekaj sekund, postopek zagona se bo samodejno nadaljeval.

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-boot.png)

Nekaj ​​sekund kasneje bi se moral prikazati poziv za prijavo.

![](https://www.howtoforge.com/images/debian_buster_minimal_server/big/debian-10-shell.png)

Prijavite se z uporabniškim imenom "root" in geslom root, ki ste ga izbrali med namestitvijo. Ko se prijavite prek SSH, uporabite uporabniško ime "administrator", saj je root uporabnik onemogočen za oddaljene prijave. Nato zaženite ukaz "su":

```
su
```

Če želite postati root uporabnik.

Na naslednji korak...

## 4. Namestite strežnik SSH (izbirno)
Če strežnika OpenSSH niste namestili med namestitvijo sistema, lahko to storite zdaj:
```
apt-get -y install ssh openssh-server
```
Od zdaj naprej lahko uporabljate odjemalca SSH, kot je [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) , in se s svoje delovne postaje povežete s strežnikom Debian Jessie ter sledite preostalim korakom iz te vadnice.

## 5. Namestite urejevalnik lupine (izbirno)
Uporabil bom nano  kot svoj najljubši lupinski urejevalnik besedil, drugi imajo raje vi, ki ni tako enostaven za uporabo za začetnike. Z naslednjim ukazom bom namestil oba urejevalnika:
```
apt-get -y install vim-nox nano
```
(Tega vam ni treba narediti, če uporabljate drug urejevalnik besedil, kot je joe ali vgrajeni urejevalnik iz mc-ja).

## 6. Konfigurirajte omrežje
Trenutni naslov IP lahko dobite z ukazom:
```
ip a
```
Privzeto nekatera omrežna orodja niso na voljo. Namestite paket z:
```
apt-get install net-tools
```
Ker je namestitveni program za Debian 10 konfiguriral naš sistem za pridobivanje omrežnih nastavitev prek DHCP, moramo to zdaj spremeniti, ker mora imeti strežnik statični naslov IP. Uredite _/etc/network/interfaces_ in ga prilagodite svojim potrebam (v tem primeru nastavitve bom uporabil naslov IP _192.168.0.100_) (upoštevajte, da sem _allow-hotplug ens33_ zamenjal s _auto ens33_; drugače ponovni zagon omrežja ne deluje , in morali bi znova zagnati celoten sistem):
```
nano /etc/network/interfaces
```
Datoteka vmesnikov z omogočenim DHCP, ki jo je ustvaril namestitveni program apt:
```
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).

source /etc/network/interfaces.d/*

# The loopback network interface
auto lo
iface lo inet loopback

# The primary network interface
allow-hotplug ens33
iface ens33 inet dhcp
# This is an autoconfigured IPv6 interface
iface ens33 inet6 auto
```
In tukaj je konfigurirana urejena datoteka vmesnikov s statičnim IP-jem 192.168.0.100.
```
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).

source /etc/network/interfaces.d/*

# The loopback network interface
auto lo
iface lo inet loopback

# The primary network interface
auto ens33
iface ens33 inet static
        address 192.168.0.100
        netmask 255.255.255.0
        network 192.168.0.0
        broadcast 192.168.0.255
        gateway 192.168.0.1

# This is an autoconfigured IPv6 interface
iface ens33 inet6 auto
```
Nato znova zaženite omrežje:
```
systemctl restart networking
```
Nato uredite _/etc/hosts_. Naj bo videti takole:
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
Zdaj uredite ime gostitelja, če v namestitvenem programu niste izbrali končnega imena gostitelja
```
nano /etc/hostname
```
Datoteka /etc/hostname vsebuje ime gostitelja brez domenskega dela, torej v našem primeru samo "server1".

Nato znova zaženite strežnik, da uveljavite spremembo imena gostitelja:
```
systemctl reboot
```
Ko se ponovno prijavite, zaženite:
```
hostname
hostname -f
```
Za preverjanje, ali je novo ime gostitelja pravilno nastavljeno. Izhod mora biti:
```
root@server1:/home/administrator# hostname
server1
root@server1:/home/administrator# hostname -f
server1.example.com
root@server1:/home/administrator#
```

## 7. Posodobite svojo namestitev Debian
Najprej se prepričajte, da vaš /etc/apt/sources.list vsebuje repozitorij buster/updates (to zagotavlja, da vedno dobite najnovejše posodobitve) in da sta repozitoriji za prispevke in neprosti repozitoriji omogočeni.
```
nano /etc/apt/sources.list
```
```
deb http://deb.debian.org/debian/ buster main contrib non-free
deb-src http://deb.debian.org/debian/ buster main contrib non-free

deb http://security.debian.org/debian-security buster/updates main contrib non-free
deb-src http://security.debian.org/debian-security buster/updates main contrib non-free
```
Teči
```
apt-get update
```
za posodobitev baze podatkov paketov apt in
```
apt-get upgrade
```
za namestitev najnovejših posodobitev (če obstajajo).

## 8. Slika strežnika Debian 10 VMWare
Ta vadnica je na voljo kot slika virtualnega stroja, pripravljena za uporabo, v formatu ovf/ova, ki je združljiv z VMWare in Virtualbox. Slika navideznega stroja uporablja naslednje podatke za prijavo:

Prijava v SSH / Shell

Uporabniško ime: skrbniško
geslo: howtoforge

Uporabniško ime: root
Geslo: howtoforge

IP VM je 192.168.0.100, lahko ga spremenite v datoteki /etc/network/interfaces. Spremenite vsa zgornja gesla, da zaščitite virtualni stroj.