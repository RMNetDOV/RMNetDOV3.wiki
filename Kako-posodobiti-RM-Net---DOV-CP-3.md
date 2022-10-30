Skript za posodobitev ISPConfig je preprost način za posodobitev namestitve ISPConfig 3. Če želite narediti ročno varnostno kopijo ISPConfig, glejte navodila na koncu članka. Ta vadnica velja za ISPConfig 3.0, ISPConfig 3.1 in tudi ISPConfig 3.2.

Če želite posodobiti ISPConfig 3, se prijavite kot root uporabnik v lupino vašega strežnika in zaženite ukaz:

`ispconfig_update.sh`

Če želite vsiliti posodobitev, če je vaša trenutna različica enaka, uporabite možnost --force.

`ispconfig_update.sh --force`

Pri večstrežniških nastavitvah je priporočljivo omogočiti vzdrževalni način pod Sistem > Vmesnik > Glavna konfiguracija v ISPConfig, da se izognete spreminjanju drugih uporabnikov v ISPConfig, medtem ko vozlišča večstrežniške nastavitve niso sinhronizirana.

V primeru nastavitve z več strežniki najprej posodobite glavni strežnik in nato podrejene strežnike.

Postopek posodobitve v podrobnostih
ispconfig_update.sh

> Posodobi

Izberite način posodobitve. Za proizvodne sisteme izberite 'stabilen'. Posodobitev svn je samo za razvojne sisteme in lahko pokvari vašo trenutno nastavitev.

Izberite način posodobitve (stabilen,svn) [stabilen]:

V proizvodnem sistemu morate vedno izbrati "stabilno". Različica "svn" je primerna samo za razvoj ISPConfig 3. Program za posodabljanje bo nato preveril različico vašega sistema, prenesel najnovejšo posodobitev in začel postopek posodabljanja.

Ta aplikacija bo posodobila ISPConfig 3 na vašem strežniku.

Ali naj skript zdaj ustvari varnostno kopijo ISPConfig v /var/backup/? (da, ne) [da]:

Tukaj morate izbrati "da". To bo ustvarilo varnostno kopijo skriptov ISPConfig ( /usr/local/ispconfig ), imenika /etc in baze podatkov ISPC0nfig MySQL v imeniku /var/backup/

Ustvarjanje varnostne kopije imenika "/usr/local/ispconfig" ... Ustvarjanje varnostne kopije imenika "/etc" ... Preverjanje baze podatkov ISPConfig .. V redu Zagon inkrementalne posodobitve baze podatkov.

Posodobitveni skript bo nato začel nameščati postopne posodobitve baze podatkov za ISPConfig, če je potrebno.

Ponovno konfigurirati dovoljenja v glavni zbirki podatkov? (da, ne) [ne]:

Če je to podrejeni strežnik v nastavitvi z več strežniki, potem tukaj izberite "da" na vsaj enem od podrejenih strežnikov. Za namestitve z enim strežnikom izberite »ne«. Potem ste bili vprašani, ali je treba storitve znova konfigurirati:

Ponovno konfigurirati storitve? (da, ne) [da]:

Tukaj bi morali izbrati "da", le če ste konfiguracijo sistema spremenili ročno, je morda bolje izbrati ne. Toda v tem primeru nove funkcije v ISPConfig morda ne bodo delovale ali pa bodo funkcije prenehale delovati, dokler ročno ne prilagodite konfiguracijskih datotek. Zato je vedno dobra izbira, če tukaj izberete »da«. V naslednjem koraku izberite vrata ispconfig:

Vrata ISPConfig [8080]:

Vrata 8080 so privzeta, če jih niste spremenili, pritisnite enter. V nasprotnem primeru vnesite številko vrat in nato pritisnite enter. V zadnjem koraku ste bili vprašani, ali naj se crontab znova konfigurira, tukaj lahko izberete da tako, da preprosto pritisnete tipko return.

Ustvari novo potrdilo ISPConfig SSL (da, ne) [ne]:

Če je vaše potrdilo SSL za vmesnik ISPConfig poteklo in ga želite obnoviti ali če želite omogočiti šifriranje SSL za vmesnik ISPConfig, izberite "da". Če ne potrebujete novega potrdila SSL, izberite privzeto (ne).

Ponovno konfigurirati Crontab? (da, ne) [da]:

Posodabljalnik ISPConfig bo nato posodobil datoteke ispconfig in znova zagnal storitve, če je bila konfiguracija spremenjena.

Varnostno kopiranje pred posodobitvami
(Ta postopek varnostnega kopiranja je zdaj integriran v program za posodabljanje ISPConfig in se bo izvedel samodejno, če želite med posodabljanjem ustvariti varnostno kopijo).

Preden posodobite programsko opremo, je vedno dobro varnostno kopirati vse ustrezne podatke. Tako lahko v primeru napake obnovite prejšnjo različico programske opreme. Kako ustvariti varnostno kopijo programske opreme in nastavitev ispconfig:

Ustvarite varnostno kopijo mape:

`mkdir /home/backup`

`chmod 700 /home/backup`

`cd /home/backup`

Varnostno kopirajte bazo podatkov

`mysqldump -u root -p dbispconfig > dbispconfig.sql`

Varnostno kopirajte programsko opremo ISPConfig

`tar pcfz ispconfig_software.tar.gz /usr/local/ispconfig`

Varnostno kopirajte konfiguracijske datoteke v /etc

`tar pcfz etc.tar.gz /etc`

Ta varnostna kopija ne vključuje e-pošte in podatkov spletnega mesta.