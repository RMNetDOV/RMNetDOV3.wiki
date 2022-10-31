Vtičniki rmnetdov3_roundcube integrirajo vaše nastavitve poštnega računa  RM-Net - DOV CP v Roundcube. V tej vadnici vas bom popeljal skozi postopek njihove namestitve.

Predpogoji
Roundcube je treba namestiti z uporabo apt. Če ne, boste morda morali spremeniti poti datotek, uporabljene v tej vadnici.
Prepričajte se, da sta vaša namestitev  RM-Net - DOV CP in Roundcube posodobljena
Dodajanje oddaljenega uporabnika
Vtičniki  RM-Net - DOV CP 3 uporabljajo API za povezavo z vašim sistemom. Zato moramo na nadzorni plošči ustvariti oddaljenega uporabnika.

Prijavite se v svojo ploščo, pojdite na Sistem -> Oddaljeni uporabniki in kliknite »Dodaj novega oddaljenega uporabnika«. V obrazcu podajte svojemu novemu uporabniku ime in geslo. Uporabil bom rc-example z geslom examplepass . Ne uporabljajte istih poverilnic, ampak ustvarite svoje. Moja vzorčna plošča bo na [https://panel.example.com:8090](https://panel.example.com:3030/) z veljavnim potrdilom SSL

Omogočite naslednjo funkcijo za oddaljenega uporabnika:

Funkcije vtičnikov Roundcube
In omogočite oddaljeni dostop za naslova IPv4 in IPv6 vašega spletnega poštnega strežnika.