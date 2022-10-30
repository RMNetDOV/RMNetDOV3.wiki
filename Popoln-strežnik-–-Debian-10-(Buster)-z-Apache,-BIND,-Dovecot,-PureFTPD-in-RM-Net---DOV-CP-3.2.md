Ta vadnica prikazuje, kako pripraviti strežnik Debian 10 (z Apache2, BIND, Dovecot) za namestitev [RM-Net - DOV CP 3.2] in kako namestiti RM-Net - DOV CP. Nadzorna plošča spletnega gostovanja RM-Net - DOV CP vam omogoča konfiguracijo naslednjih storitev prek spletnega brskalnika: spletni strežnik Apache ali nginx, poštni strežnik Postfix, strežnik Courier ali Dovecot IMAP/POP3, imenski strežnik MySQL, BIND ali MyDNS, PureFTPd, SpamAssassin, ClamAV, in še veliko več. Ta nastavitev pokriva Apache (namesto nginx), BIND in Dovecot.

## 1. Predhodna opomba
V tej vadnici bom uporabil ime gostitelja server1.example.com z naslovom IP 192.168.0.100 in prehodom 192.168.0.1 . Te nastavitve se lahko za vas razlikujejo, zato jih morate po potrebi zamenjati. Preden nadaljujete, morate imeti minimalno namestitev Debiana 10. To je lahko minimalna slika Debian od vašega ponudnika gostovanja ali pa uporabite vadnico [Minimal Debian Server](https://www.howtoforge.com/tutorial/debian-10-buster-minimal-server/)  za nastavitev osnovnega sistema.

Vsi spodnji ukazi se izvajajo kot root uporabnik. Neposredno se prijavite kot root uporabnik ali pa se prijavite kot običajni uporabnik in nato uporabite ukaz

`su -`

da postanete root uporabnik na svojem strežniku, preden nadaljujete. **POMEMBNO** : Uporabiti morate 'su -' in ne samo 'su', sicer bo Debian napačno nastavil spremenljivko PATH.

## 1. Namestite strežnik SSH (izbirno)