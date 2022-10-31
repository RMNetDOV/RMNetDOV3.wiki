Vtičniki rmnetdov3_roundcube integrirajo vaše nastavitve poštnega računa  RM-Net - DOV CP v Roundcube. V tej vadnici vas bom popeljal skozi postopek njihove namestitve.

### Predpogoji
* Roundcube je treba namestiti z uporabo apt. Če ne, boste morda morali spremeniti poti datotek, uporabljene v 
  tej vadnici.
* Prepričajte se, da sta vaša namestitev  RM-Net - DOV CP in Roundcube posodobljena

### Dodajanje oddaljenega uporabnika
Vtičniki  RM-Net - DOV CP 3 uporabljajo API za povezavo z vašim sistemom. Zato moramo na nadzorni plošči ustvariti oddaljenega uporabnika.

Prijavite se v svojo ploščo, pojdite na Sistem -> Oddaljeni uporabniki in kliknite »Dodaj novega oddaljenega uporabnika«. V obrazcu podajte svojemu novemu uporabniku ime in geslo. Uporabil bom _rc-example_ z geslom _examplepass_. Ne uporabljajte istih poverilnic, ampak ustvarite svoje. Moja vzorčna plošča bo na https(s)://panel.example.com:8090 z veljavnim potrdilom SSL

Omogočite naslednjo funkcijo za oddaljenega uporabnika:

* Funkcije vtičnikov Roundcube
In omogočite oddaljeni dostop za naslova IPv4 in IPv6 vašega spletnega poštnega strežnika.

### Prenesite vtičnike
Zaženite naslednje ukaze:
```
cd /tmp
wget https://github.com/RMNetDOV/RMNetDOV3_Roundcube_plugins/archive/refs/tags/v1.0.0.tar.gz
unzip RMNetDOV3_Roundcube_plugins-1.0.0.tar.gz
cd ./RMNetDOV3_Roundcube_plugins-1.0.0
cp -r ./rmnetdov3_* /usr/share/roundcube/plugins
ln -s /usr/share/roundcube/plugins/rmnetdov* /var/lib/roundcube/plugins/
```

Vtičniki so zdaj v pravi mapi s simbolno povezavo iz /var/lib/roundcube/plugins. Naslednji korak je, da jih konfiguriramo za uporabo našega oddaljenega uporabnika. Zaženite to, da kopirate primer konfiguracije in jo uredite:
```
cp /usr/share/roundcube/plugins/rmnetdov3_account/config/config.inc.php.dist /usr/share/roundcube/plugins/rmnetdov3_account/config/config.inc.php
nano /usr/share/roundcube/plugins/rmnetdov3_account/config/config.inc.php
```

Videli boste to konfiguracijsko datoteko:
```
$config['identity_limit'] = false;
$config['remote_soap_user'] = '{REMOTE USERNAME}';
$config['remote_soap_pass'] = '{REMOTE PASSWORD}';
$config['soap_url'] = 'https://{YOUR SERVER}:8090/remote/';
$config['soap_validate_cert'] = true;
```

To bom spremenil v:
```
$config['identity_limit'] = false;
$config['remote_soap_user'] = 'rc-example';
$config['remote_soap_pass'] = 'examplepass';
$config['soap_url'] = 'https://panel.example.com:8090/remote/';
$config['soap_validate_cert'] = true;
```

Ne pozabite zamenjati rdeče podčrtanega besedila s svojimi poverilnicami in naslovom plošče. Spremenite soap_validate_cert v false, če uporabljate https, vendar nimate nameščenega zaupanja vrednega potrdila SSL.

### Omogočanje vtičnikov
Če želite omogočiti vtičnike, odprite konfiguracijo roundcube:
```
nano /etc/roundcube/config.inc.php
```

In poiščite te vrstice:
```
// List of active plugins (in plugins/ directory)
$config['plugins'] = array();
```

Če želite omogočiti vtičnike, dodajte to med oklepaje:
```
"jqueryui", "rmnetdov3_account", "rmnetdov3_autoreply", "rmnetdov3_pass", "rmnetdov3_spam", "rmnetdov3_fetchmail", "rmnetdov3_filter", "rmnetdov3_forward", "rmnetdov3_wblist"
```

Vrstica bo potem videti takole:
```
// List of active plugins (in plugins/ directory)
$config['plugins'] = array("jqueryui", "rmnetdov3_account", "rmnetdov3_autoreply", "rmnetdov3_pass", "rmnetdov3_spam", "rmnetdov3_fetchmail", "rmnetdov3_filter", "rmnetdov3_forward", "rmnetdov3_wblist");
```

Nekaj ​​opomb k temu:

* Vtičnik jqueryui je treba postaviti pred druge vtičnike.
* Če ne želite uporabljati vtičnika, na primer vtičnika fetchmail, izpustite rmnetdov3_fetchmail.
* Če uporabljate več kot en poštni strežnik, dodajte rmnetdov3_autoselect na seznam in pustite $config['default_host']prazno. rmnetdov3_autoselect bo samodejno izbral pravi strežnik za uporabnika, ki se prijavi. Lahko uredite lastno konfiguracijsko datoteko, da omogočite povezave tls/ssl med Roundcube in zunanjim poštnim strežnikom v rmnetdov3_autoselect/config/config.inc.php.dist

Ko shranite konfiguracijsko datoteko, se bo v nastavitvah spletne pošte prikazal nov zavihek »Račun«:

![](https://www.howtoforge.com/images/install_ispconfig_3_roundcube_plugins_on_debian_10/big/screenshot_at_sep_16_11-27-17.png)

Končali smo!