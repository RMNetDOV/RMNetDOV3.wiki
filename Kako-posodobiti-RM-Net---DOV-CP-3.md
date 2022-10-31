Skript za posodobitev RM Net - DOV CP je preprost način za posodobitev namestitve RM Net - DOV CP 3. Če želite narediti ročno varnostno kopijo RM Net - DOV CP, glejte navodila na koncu članka. Ta vadnica velja za RM Net - DOV CP 3.0, RM Net - DOV CP 3.1 in tudi RM Net - DOV CP 3.2.

Če želite posodobiti RM Net - DOV CP 3, se prijavite kot root uporabnik v lupino vašega strežnika in zaženite ukaz:
```
rmnetdov_update.sh
```
Če želite vsiliti posodobitev, če je vaša trenutna različica enaka, uporabite možnost --force.
```
rmnetdov_update.sh --force
```
Pri večstrežniških nastavitvah je priporočljivo omogočiti vzdrževalni način pod Sistem > Vmesnik > Glavna konfiguracija v RM Net - DOV CP, da se izognete spreminjanju drugih uporabnikov v RM Net - DOV CP, medtem ko vozlišča večstrežniške nastavitve niso sinhronizirana.

V primeru nastavitve z več strežniki najprej posodobite glavni strežnik in nato podrejene strežnike.

Postopek posodobitve v podrobnostih
rmnetdov_update.sh
_update.sh

> Posodobi
Izberite način posodobitve. Za proizvodne sisteme izberite 'stabilen'. Posodobitev svn je samo za razvojne sisteme in lahko pokvari vašo trenutno nastavitev.

Izberite način posodobitve (stabilen,svn) [stabilen]:

> Posodobi
Izberite način posodobitve. Za proizvodne sisteme izberite 'stabilen'. Posodobitev svn je samo za razvojne sisteme in lahko pokvari vašo trenutno nastavitev.

Izberite način posodobitve (stabilen,svn) [stabilen]:

V proizvodnem sistemu morate vedno izbrati "stabilno". Različica "svn" je primerna samo za razvoj RM Net - DOV CP 3. Program za posodabljanje bo nato preveril različico vašega sistema, prenesel najnovejšo posodobitev in začel postopek posodabljanja.

Ta aplikacija bo posodobila RM Net - DOV CP 3 na vašem strežniku.

Ali naj skript zdaj ustvari varnostno kopijo RM Net - DOV CP v /var/backup/? (da, ne) [da]:

Tukaj morate izbrati "da". To bo ustvarilo varnostno kopijo skriptov RM Net - DOV CP ( /usr/local/rmnetdov ), imenika /etc in baze podatkov ISPC0nfig MySQL v imeniku /var/backup/

Ustvarjanje varnostne kopije imenika "/usr/local/rmnetdov" ... Ustvarjanje varnostne kopije imenika "/etc" ... Preverjanje baze podatkov RM Net - DOV CP .. V redu Zagon inkrementalne posodobitve baze podatkov.

Posodobitveni skript bo nato začel nameščati postopne posodobitve baze podatkov za RM Net - DOV CP, če je potrebno.

Ponovno konfigurirati dovoljenja v glavni zbirki podatkov? (da, ne) [ne]:

Če je to podrejeni strežnik v nastavitvi z več strežniki, potem tukaj izberite "da" na vsaj enem od podrejenih strežnikov. Za namestitve z enim strežnikom izberite »ne«. Potem ste bili vprašani, ali je treba storitve znova konfigurirati:

Ponovno konfigurirati storitve? (da, ne) [da]:

Tukaj bi morali izbrati "da", le če ste konfiguracijo sistema spremenili ročno, je morda bolje izbrati ne. Toda v tem primeru nove funkcije v RM Net - DOV CP morda ne bodo delovale ali pa bodo funkcije prenehale delovati, dokler ročno ne prilagodite konfiguracijskih datotek. Zato je vedno dobra izbira, če tukaj izberete »da«. V naslednjem koraku izberite vrata RM Net - DOV CP:

Vrata RM Net - DOV CP [8090]:

Vrata 8080 so privzeta, če jih niste spremenili, pritisnite enter. V nasprotnem primeru vnesite številko vrat in nato pritisnite enter. V zadnjem koraku ste bili vprašani, ali naj se crontab znova konfigurira, tukaj lahko izberete da tako, da preprosto pritisnete tipko return.

Ustvari novo potrdilo RM Net - DOV CP SSL (da, ne) [ne]:

Če je vaše potrdilo SSL za vmesnik RM Net - DOV CP poteklo in ga želite obnoviti ali če želite omogočiti šifriranje SSL za vmesnik RM Net - DOV CP, izberite "da". Če ne potrebujete novega potrdila SSL, izberite privzeto (ne).

Ponovno konfigurirati Crontab? (da, ne) [da]:

Posodabljalnik RM Net - DOV CP bo nato posodobil datoteke RM Net - DOV CP in znova zagnal storitve, če je bila konfiguracija spremenjena.

Varnostno kopiranje pred posodobitvami
(Ta postopek varnostnega kopiranja je zdaj integriran v program za posodabljanje RM Net - DOV CP in se bo izvedel samodejno, če želite med posodabljanjem ustvariti varnostno kopijo).

Preden posodobite programsko opremo, je vedno dobro varnostno kopirati vse ustrezne podatke. Tako lahko v primeru napake obnovite prejšnjo različico programske opreme. Kako ustvariti varnostno kopijo programske opreme in nastavitev RM Net - DOV CP:

Ustvarite varnostno kopijo mape:
```
mkdir /home/backup
chmod 700 /home/backup
cd /home/backup
```
Varnostno kopirajte bazo podatkov
```
mysqldump -u root -p dbrmnetdov > dbrmnetdov.sql
```
Varnostno kopirajte programsko opremo RM Net - DOV CP
```
tar pcfz rmnetdov_software.tar.gz /usr/local/rmnetdov
```
Varnostno kopirajte konfiguracijske datoteke v /etc
```
tar pcfz etc.tar.gz /etc
```
Ta varnostna kopija ne vključuje E-Mail in podatkov spletnega mesta.