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

### 2.1. Konfigurirajte ime gostitelja in gostitelje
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